---
layout: post
title: "[Android] mailto:x 하나에 앱이 죽는다 — 딥링크의 비계층 URI와 getQueryParameter"
date: 2026-12-24 22:30:00 +0900
categories: [Android]
tags: [Android, DeepLink, Uri, Intent, Security, Kotlin]
excerpt: "scheme과 host를 검사해도 앱이 죽을 수 있다. 비계층 URI에서 getQueryParameter가 던지는 예외와, Kotlin의 인자 평가 순서가 겹친 사례를 정리한다."
---

개인 Android 앱의 보안 점검 중에, 딥링크 해석 코드가 특정 형태의 URI를 받으면 앱을 종료시킬 수 있다는 것을 코드에서 발견했습니다. URI는 `mailto:x`처럼 아주 짧은 것이면 충분합니다.

## 문제의 코드

앱은 `myapp://city?id=<cityId>` 형태의 딥링크로 특정 도시 화면을 엽니다. 해석 로직은 Android에 의존하지 않는 `decide` 함수로 분리해 두었습니다.

```kotlin
fun decide(
    scheme: String?,
    host: String?,
    idQuery: String?,
    extraCityId: String?,
): DeepLinkAction {
    val nonEmptyExtra = extraCityId?.takeIf { it.isNotEmpty() }
    if (nonEmptyExtra != null) return DeepLinkAction.SelectCity(nonEmptyExtra)

    if (scheme != SCHEME || host != HOST_CITY) return DeepLinkAction.Ignore
    val cityId = idQuery?.takeIf { it.isNotEmpty() } ?: return DeepLinkAction.Ignore
    return DeepLinkAction.SelectCity(cityId)
}

fun parseIntent(intent: Intent?): DeepLinkAction =
    decide(
        scheme = intent?.data?.scheme,
        host = intent?.data?.host,
        idQuery = intent?.data?.getQueryParameter("id"),
        extraCityId = intent?.getStringExtra(EXTRA_CITY_ID),
    )
```

`decide`가 scheme과 host를 확인하니 엉뚱한 URI는 `Ignore`가 될 것처럼 보입니다. 하지만 `decide`에 **들어가기 전에** 터집니다.

## 원인

URI는 크게 두 가지로 나뉩니다.

| 종류 | 예 | `isHierarchical` |
|---|---|---|
| 계층형 | `myapp://city?id=seoul` | `true` |
| 비계층(opaque) | `mailto:x` | `false` |

비계층 URI에 `getQueryParameter`를 호출하면 `UnsupportedOperationException`이 발생합니다. 그리고 Kotlin은 함수를 호출하기 전에 **인자를 모두 평가**합니다. `idQuery`를 만드는 시점에 예외가 나므로, 함수 안의 scheme 검사는 실행될 기회가 없습니다.

## 누가 이런 Intent를 보낼 수 있나

매니페스트의 intent-filter는 `scheme="myapp"`, `host="city"`로 좁혀져 있어서, `mailto:x`는 이 필터의 `data` 조건에 맞지 않습니다. 그렇다고 이런 Intent가 절대 들어오지 않는다고 볼 수는 없습니다.

- [Intent filter 가이드](https://developer.android.com/guide/components/intents-filters)는 명시적 Intent는 필터와 무관하게 대상에게 전달된다고 설명합니다.
- 같은 문서에는 targetSdk 33 이상인 앱의 `exported` 컴포넌트가, 외부 앱의 Intent 중 필터의 **action과 category**에 맞는 것만 받는다는 설명도 있습니다. 여기에 `data`는 언급되지 않습니다.
- Android 16의 [Safer Intents](https://developer.android.com/about/versions/16/behavior-changes-16)는 명시적 Intent에도 필터 일치를 요구하지만, `intentMatchingFlags`를 선언한 앱에만 적용되는 선택 기능입니다. 이 앱은 선언하지 않았습니다.

이 앱은 minSdk가 24라서 구버전 기기도 지원합니다. OS 버전마다 걸러 주는 범위가 다르므로, intent-filter를 입력 검증으로 믿지 않고 코드에서 막아야 합니다.

## 수정

계층형일 때만 query를 읽습니다.

```kotlin
idQuery = intent?.data?.takeIf { it.isHierarchical }?.getQueryParameter("id"),
```

extra를 읽는 쪽도 함께 감쌌습니다. 손상된 Parcelable이 섞인 Bundle은 `getStringExtra`에서 `BadParcelableException`이 날 수 있어, 방어 차원에서 넣었습니다.

```kotlin
extraCityId = runCatching { intent?.getStringExtra(EXTRA_CITY_ID) }.getOrNull(),
```

## 테스트

기존처럼 `decide`에 문자열을 넣는 테스트로는 이 문제를 잡을 수 없습니다. 예외가 `decide` 바깥, 실제 `Uri`를 읽는 곳에서 나기 때문입니다. Robolectric으로 진짜 `Uri`를 넣는 테스트를 추가했습니다.

```kotlin
@Test
fun `opaque mailto uri is ignored without throwing`() {
    val uri = Uri.parse("mailto:x")
    assertTrue(!uri.isHierarchical)
    assertEquals(DeepLinkRouter.DeepLinkAction.Ignore, DeepLinkRouter.parseUri(uri))
    assertEquals(
        DeepLinkRouter.DeepLinkAction.Ignore,
        DeepLinkRouter.parseIntent(Intent(Intent.ACTION_VIEW, uri)),
    )
}
```

수정 전 코드에 이 테스트를 돌리면 다음 예외로 실패하고, 수정 후에는 통과합니다.

```
java.lang.UnsupportedOperationException: This isn't a hierarchical URI.
```

## 덤: 검사한 값과 여는 값을 같게

같은 점검에서, 서버가 준 뉴스 링크는 `https`만 열도록 제한했습니다. 처음에는 `java.net.URI`로 검사하고 `Uri.parse`로 열었는데, 두 파서는 같은 문자열을 다르게 해석할 수 있습니다. 검사를 통과한 것과 실제로 여는 것이 달라질 수 있는 구조입니다. 그래서 `Uri` 하나를 만들어 검사하고, 그 객체를 그대로 열도록 바꿨습니다.

```kotlin
fun openableUri(url: String): Uri? {
    val uri = runCatching { Uri.parse(url.trim()).normalizeScheme() }.getOrNull() ?: return null
    val ok = uri.isHierarchical && uri.scheme == "https" && !uri.host.isNullOrBlank()
    return uri.takeIf { ok }
}
```

## 정리

- `Uri.getQueryParameter`를 부르기 전에 `isHierarchical`을 확인한다.
- 입력을 꺼내는 코드는 검증 함수 **바깥**에서 먼저 실행된다. 그 부분도 테스트한다.
- intent-filter는 입력 검증이 아니다. `exported` 컴포넌트로 들어온 값은 코드에서 확인한다.
- 검사한 객체를 그대로 사용한다.
