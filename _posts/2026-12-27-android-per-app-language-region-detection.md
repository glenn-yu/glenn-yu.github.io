---
layout: post
title: "[Android] 앱 언어만 바꿨는데 사용자의 나라가 바뀌었다 — 앱별 언어와 지역 판정"
date: 2026-12-27 22:00:00 +0900
categories: [Android]
tags: [Android, Locale, PerAppLanguage, LocaleManager, Consent, Privacy, Kotlin]
excerpt: "Resources.getSystem()으로 읽은 국가에 앱별 언어의 국가가 섞였다. 시스템 언어를 따로 읽도록 고치면서, 국가가 없는 언어를 읽기 실패로 처리하는 실수까지 겪은 기록."
---

에뮬레이터의 시스템 언어는 프랑스어(`fr-FR`), **앱 하나의 언어만 `ko-KR`**인 상태였습니다. 광고 동의 창이 뜨지 않았습니다.

개인적으로 운영하는 이 앱은 기기 안의 정보만으로 "동의를 먼저 받아야 하는 지역인가"를 판정합니다. 통신망 국가, SIM 국가, 시간대, 그리고 **시스템 언어의 국가**입니다. 시험 기기는 SIM이 `us`, 시간대가 `Asia/Seoul`이라 유럽을 가리키는 신호는 시스템 언어뿐이었습니다. 그래서 앱 언어의 국가가 섞여 읽힌 것은 아닌지 의심했습니다.

---

## 1. 믿고 있던 주석

문제의 코드는 이랬습니다.

```kotlin
// Resources.getSystem() ignores per-app language settings, unlike Locale.getDefault().
localeCountry = Resources.getSystem().configuration.locales[0].country
```

`Resources.getSystem()`은 앱 리소스가 아닌 **시스템 리소스**만 보여 주는 객체입니다. 그러니 앱별 언어와 무관하리라고 생각하기 쉽습니다. 하지만 [공식 문서](https://developer.android.com/reference/android/content/res/Resources#getSystem())에는 앱별 언어에 영향받지 않는다는 말이 없습니다. 주석은 확인한 사실이 아니라 기대였습니다.

## 2. 실험

처음 관찰은 조건마다 데이터 초기화 여부가 달라 원인이라고 말할 수 없었습니다. 그래서 조건을 고정했습니다. API 36 에뮬레이터에서 시스템 언어를 `en-US`로 고정하고, 별도의 시험 패키지로 매번 데이터를 초기화한 뒤 앱별 언어를 바꿔 가며 두 API를 동시에 읽었습니다. 표의 값은 첫 번째 로캘의 국가입니다.

| 앱별 언어 (설정 순서) | 기본 | ko-KR | ko-FR | fr-FR | fr-US | ko-FR | ko-KR | 기본 |
|---|---|---|---|---|---|---|---|---|
| `Resources.getSystem()` | US | KR | **FR** | **FR** | US | **FR** | KR | US |
| `LocaleManager.systemLocales` | US | US | US | US | US | US | US | US |

`Resources.getSystem()`은 앱별 언어를 그대로 따라갔습니다. [`LocaleManager.getSystemLocales()`](https://developer.android.com/reference/android/app/LocaleManager)는 문서에 "ignoring app-specific overrides"라고 적혀 있고, 실제로도 흔들리지 않았습니다.

방향은 양쪽 모두입니다.

- 시스템은 프랑스, 앱 언어는 `ko-KR` → **받아야 할 동의를 건너뜁니다.**
- 시스템은 한국, 앱 언어는 `fr-FR` → 필요 없는 동의 창이 뜹니다.

다만 통신망·SIM·시간대 중 하나라도 유럽이면 그것만으로 동의가 필요하다고 판정하므로, 달라지는 것은 **시스템 언어만 유럽을 가리키거나, 앱 언어만 유럽을 가리키는** 경우입니다. 실제 사용자에게서 얼마나 일어났는지는 측정하지 않았습니다.

iOS도 같은 관점으로 시뮬레이터에서 확인했습니다. 지역·앱 언어·시간대를 실행 인자로 지정한 8개 조건을 앱 8개의 판독 코드로 돌렸고(총 64회), 이 조건에서는 `Locale.current.region`에 혼입이 재현되지 않아 그대로 두었습니다. 실제 기기에서 설정을 바꾸는 시험은 하지 않았습니다.

---

## 3. 첫 번째 수정

Android 13(API 33) 이상에서는 `LocaleManager`로 읽습니다.

```kotlin
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
    val country = runCatching {
        context.getSystemService(LocaleManager::class.java)?.systemLocales?.get(0)?.country
    }.getOrNull()
    return withSystemCountry(signals, country)
}
```

그리고 읽지 못했을 때는 보수적으로 처리했습니다. 할당된 국가 코드가 아니면, 유럽을 가리키는 다른 신호가 없는 한 **모든 신호를 버려** "알 수 없음"으로 만들었습니다. 알 수 없으면 동의가 필요한 쪽입니다.

```kotlin
// 첫 번째 버전
if (isAssignedCountry(country)) return signals.copy(localeCountry = country)
val known = classifyOrNull(signals)
return if (known == CONSENT_REQUIRED) signals else RegionSignals()
```

안전해 보였고 테스트도 통과했습니다. 그런데 그 테스트는 `null`, `""`, `" "`, `"ZZ"`, `"419"`를 한데 묶어 "읽을 수 없음"으로 기대하고 있었습니다. **테스트가 오해를 정답으로 고정한 셈입니다.**

## 4. 국가가 없는 것은 실패가 아니다

교차 검토에서 반례가 나왔습니다. **언어 태그에 국가가 꼭 있는 것은 아닙니다.**

[`Locale.getCountry()`](https://developer.android.com/reference/java/util/Locale#getCountry())는 두 글자 ISO 코드 말고도 **빈 문자열**이나 **UN M.49 세 자리 코드**를 돌려줄 수 있습니다.

| 시스템 언어 | `getCountry()` | 의미 |
|---|---|---|
| `ko` | `""` | 지역 지정 없음 |
| `es-419` | `"419"` | 라틴아메리카·카리브 |
| `en-001` | `"001"` | 세계 |

전부 **정상적으로 읽은 값**입니다. 그런데 첫 번째 수정은 이것을 읽기 실패로 취급했습니다. 통신망 `mx`, SIM `mx`, 멕시코시티 시간대에 시스템 언어가 `es-419`인 기기는 원래 "동의 불필요"였는데, 멀쩡한 세 신호가 함께 버려져 "동의 필요"가 됐습니다.

처음 검토에서는 `ko`와 `es-419`를 잡았고, 그 뒤에 `en-001`도 같은 문제라는 것을 확인했습니다. 여기서 상태를 둘이 아니라 셋으로 나눠야 했습니다.

| 상태 | 예 | 처리 |
|---|---|---|
| 국가 있음 | `FR`, `KR` | 그 국가를 신호로 사용 |
| 국가 없음 (정상) | `""`, `419`, `001` | 언어 국가만 빼고 **나머지 신호로 판정** |
| 읽기 실패·국가로 쓸 수 없는 값 | `null`, `ZZ`, `150` | 유럽 신호가 없으면 **알 수 없음** |

`150`은 일부러 "국가 없음"에 넣지 않았습니다. [M.49](https://unstats.un.org/unsd/methodology/m49/)에서 `150`은 **유럽**입니다. 국가는 아니지만, 이 값을 보고 동의를 면제해서는 안 됩니다.

## 5. 마지막 구멍: 나머지 신호를 믿어도 되나

"국가 없음"일 때 통신망과 SIM만으로 판정하게 되자, 그 값들의 품질이 중요해졌습니다. 판정기는 두 글자 알파벳이면 국가로 받아들였기 때문에, `ZZ`처럼 할당되지 않은 코드도 "유럽이 아닌 통신 국가"가 될 수 있었습니다. 그래서 이 경로에서는 **할당된 코드만** 통과시켰습니다.

```kotlin
internal fun withSystemCountry(signals: RegionSignals, country: String?): RegionSignals {
    if (isAssignedCountry(country)) return signals.copy(localeCountry = country)

    // ko, es-419, en-001: 국가가 없을 뿐, 읽기 실패가 아니다
    if (country == "" || country == "419" || country == "001") {
        return signals.copy(
            network = assignedCountry(signals.network),
            sim = assignedCountry(signals.sim),
            localeCountry = null,
        )
    }

    // 읽기 실패: 확인된 제한 지역은 유지하고, 나머지는 '알 수 없음'
    val known = classifyOrNull(signals)
    return if (known == CONSENT_REQUIRED) signals else RegionSignals()
}
```

Android 12 이하는 이번에 바꾸지 않고 기존 방식을 유지했습니다. 그 버전들에서의 앱별 언어 동작은 이번 실험 범위 밖입니다.

## 6. 테스트

`Context`에서 값을 읽는 부분과 읽은 값을 해석하는 부분을 나눠 두면, 국가 코드의 경우의 수는 JVM 테스트로 충분히 덮을 수 있습니다.

```kotlin
@Test
fun languageOnlyAndNonCountryRegionsKeepIndependentSignals() {
    val mexico = RegionSignals(network = "mx", sim = "mx", timeZoneId = "America/Mexico_City")
    val korea = RegionSignals(network = "kr", sim = "kr", timeZoneId = "Asia/Seoul")

    for ((region, code) in listOf(mexico to "419", korea to "", korea to "001")) {
        val known = DeviceRegionSignals.withSystemCountry(region, code)
        assertNull(known.localeCountry)
        assertEquals(CONSENT_OPTIONAL, classify(known))
    }
}
```

반대로 **앱별 언어가 섞이는 문제는 JVM 테스트로 잡을 수 없습니다.** 플랫폼 API가 무엇을 돌려주느냐의 문제라, 위의 표처럼 에뮬레이터에서 직접 읽어 봐야 했습니다.

## 정리

- `Resources.getSystem()`의 로캘을 "시스템 설정"이라고 가정하지 않습니다. Android 13 이상에서 시스템 언어가 필요하면 `LocaleManager.systemLocales`를 씁니다.
- 로캘의 국가는 비어 있거나 `419`, `001` 같은 숫자일 수 있습니다.
- **"값이 없다"와 "읽지 못했다"를 구분합니다.** 합치면 보수적으로 만든 코드가 멀쩡한 정보까지 버립니다.
- 언어 설정은 사용자의 위치가 아닙니다. 지역 판정에는 여러 신호를 함께 봅니다.
- 코드 주석의 "이 API는 영향받지 않는다"는 문서나 실험으로 확인하기 전까지는 가설입니다.

💡 **한 줄 정리:** 앱별 언어를 지원한다면, 로캘에서 나라를 읽는 코드를 전부 다시 확인하세요.
