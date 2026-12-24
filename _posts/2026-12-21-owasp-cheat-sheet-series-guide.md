---
layout: post
title: "[Security] OWASP Cheat Sheet Series 실전 활용 가이드 — 145개 보안 치트시트를 '찾아 쓰는' 법과 핵심 수치 총정리"
date: 2026-12-21 23:30:00 +0900
categories: [Security]
tags: [OWASP, CheatSheet, AppSec, ASVS, MASVS, Top10, PasswordStorage, SessionManagement, XSS, SQLInjection, PromptInjection, MCP, AIAgent]
excerpt: "2026년 12월 원문 교차검증 기준으로 OWASP Cheat Sheet Series(145개)의 5가지 인덱스 구조, 표준 버전 매핑(ASVS 5.0.x·MASVS 2.1.0·Proactive Controls 2024·Top 10 2021), 그리고 비밀번호·세션·XSS·SQLi·모바일·LLM·AI 에이전트·MCP 핵심 권고값과 1차 출처를 기록용으로 정리한다."
---

보안 관련 의사결정을 하다 보면 늘 같은 질문으로 돌아옵니다.

- "비밀번호 해시는 bcrypt면 되나? cost는 몇으로?"
- "세션 타임아웃은 몇 분이 표준이지?"
- "React 쓰면 XSS는 신경 안 써도 되는 거 아냐?"
- "LLM 붙였는데 프롬프트 인젝션은 필터로 막으면 되나?"

이럴 때 블로그 글 10개를 뒤지는 것보다 빠르고 정확한 1차 출처가 **[OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/index.html)** 입니다. 이 글에서는 치트시트 시리즈가 **무엇이고, 어떻게 탐색하며, 실무에서 가장 자주 펼쳐보게 되는 핵심 권고값이 무엇인지**를 원문 기준으로 정리합니다.

> 본문의 수치·문구·링크는 **2026년 12월 21일** 기준 사이트 원문([`OWASP/CheatSheetSeries`](https://github.com/OWASP/CheatSheetSeries) 커밋 `9b44ea2`, `2026-12-21T05:58:28Z`)을 직접 교차검증해 옮겼습니다. 치트시트는 상시 업데이트되므로 실제 적용 전에는 글 하단의 1차 출처 링크를 다시 확인하세요.

---

## 1. OWASP Cheat Sheet Series란?

공식 소개 문구는 이렇습니다.

> *"The OWASP Cheat Sheet Series was created to provide a concise collection of high value information on specific application security topics."*

즉, **특정 보안 주제별로 "그래서 뭘 하면 되는데?"에 답하는 간결한 실무 가이드 모음**입니다.

| 항목 | 내용 |
|---|---|
| 형태 | 주제별 단일 페이지 문서 (Material for MkDocs 기반 정적 사이트) |
| 분량 | 2026년 12월 21일 기준 **145개** (좌측 내비게이션 고유 치트시트 링크 실측) |
| 리더 / 코어팀 | 리더: Jim Manico, Jakub Maćkowski, Gabriel Corona · 코어팀: Kevin W. Wall, Shlomo Zalman Heigh |
| 라이선스 | **[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)** (출처 표기·동일조건변경허락 시 사내 위키 등 재가공 가능) |
| 소스 / 프로젝트 | [GitHub - OWASP/CheatSheetSeries](https://github.com/OWASP/CheatSheetSeries) · [OWASP 공식 홈페이지](https://owasp.org/www-project-cheat-sheets/) |
| 기타 | [전체 사이트 오프라인 번들(`bundle.zip`)](https://cheatsheetseries.owasp.org/bundle.zip), [업데이트 ATOM 피드(`News.xml`)](https://cheatsheetseries.owasp.org/News.xml) 제공 |

### OWASP의 다른 프로젝트와의 관계

OWASP 문서들은 역할이 다릅니다. 헷갈리기 쉬우니 한 번 정리하고 가겠습니다.

```
[OWASP Top 10]            "무엇이 위험한가"          → 인식(Awareness)
[OWASP ASVS / MASVS]      "무엇을 검증해야 하는가"     → 요구사항/검증 기준
[Proactive Controls]      "무엇을 먼저 해야 하는가"    → 우선순위
[Cheat Sheet Series]      "구체적으로 어떻게 하는가"   → 구현 가이드 ★
```

Top 10이 "SQL 인젝션이 위험하다"를 알려준다면, 치트시트는 "**Prepared Statement를 이렇게 쓰고, 동적 테이블명은 이렇게 화이트리스트 처리하라**"를 알려줍니다.

---

## 2. 사이트 구조 — 5가지 인덱스로 "역방향 탐색"하기

145개를 처음부터 읽을 필요는 없습니다. 사이트 좌측 메뉴의 **Index** 섹션이 핵심입니다.

| 인덱스 | 매핑 기준 버전 | 이런 상황에서 쓴다 |
|---|---|---|
| **[Alphabetical (`Glossary.html`)](https://cheatsheetseries.owasp.org/Glossary.html)** | — | 주제명을 이미 알 때 (예: "JWT", "CORS") |
| **[ASVS Index](https://cheatsheetseries.owasp.org/IndexASVS.html)** | **ASVS 5.0.x** | ISMS-P·보안 감사 대응으로 ASVS 항목별 구현 근거가 필요할 때 |
| **[MASVS Index](https://cheatsheetseries.owasp.org/IndexMASVS.html)** | **MASVS 2.1.0** | 모바일 앱 보안 점검 (Storage/Crypto/Auth/Network 등 8개 영역) |
| **[Proactive Controls Index](https://cheatsheetseries.owasp.org/IndexProactiveControls.html)** | **2024판 (C1~C10)** | 신규 프로젝트에서 "무엇부터" 적용할지 정할 때 |
| **[Top 10 Index](https://cheatsheetseries.owasp.org/IndexTopTen.html)** | **OWASP Top Ten 2021** | 취약점 진단 리포트의 Top 10 항목 → 조치 방법 매핑 |

> 참고: Alphabetical Index의 실제 경로는 `IndexAlphabetical.html`(404)이 아니라 [`Glossary.html`](https://cheatsheetseries.owasp.org/Glossary.html)입니다. 또한 Top 10 인덱스 페이지는 2026년 12월 기준에도 **OWASP Top Ten 2021**(A01~A10 + `A11:2021 – Next Steps`) 기준으로 매핑되어 있습니다.

### 실전 예시: 진단 리포트에 "A07 인증 실패"가 찍혔다면

Top 10 Index → `A07:2021 – Identification and Authentication Failures`로 가면 다음 10개 치트시트가 한 번에 묶여 나옵니다.

```
A07 ─┬─ Authentication Cheat Sheet
     ├─ Session Management Cheat Sheet
     ├─ Forgot Password Cheat Sheet
     ├─ Choosing and Using Security Questions Cheat Sheet
     ├─ Credential Stuffing Prevention Cheat Sheet
     ├─ Denial of Service Cheat Sheet
     ├─ JSON Web Token Cheat Sheet
     ├─ Multifactor Authentication Cheat Sheet
     ├─ Password Storage Cheat Sheet
     └─ SAML Security Cheat Sheet
```

조치 계획서를 쓸 때 이 목록을 그대로 체크리스트 삼으면 누락이 줄어듭니다.

### 주제별로 묶어본 치트시트 지도

전체 목록을 실무 관점으로 재분류하면 대략 이렇습니다.

| 영역 | 대표 치트시트 |
|---|---|
| 인증/인가 | Authentication, Authorization, Session Management, Password Storage, MFA, **Passkey Security**, OAuth2, JWT, SAML, IDOR Prevention |
| 인젝션/입력 | Input Validation, SQL Injection, Query Parameterization, OS Command Injection, XSS, DOM XSS, SSTI, XXE, Deserialization, Prototype Pollution |
| 브라우저/프론트 | CSP, HTTP Headers, HSTS, CORS, Clickjacking, CSRF, XS Leaks, **React / Next.js Security**, Micro Frontend |
| API/서버 | REST, GraphQL, gRPC, WebSocket, Webhook, SSRF, File Upload, HTTP Request Smuggling |
| 프레임워크 | Django, DRF, FastAPI, Laravel, Symfony, Rails, Node.js, Java, .NET, PHP |
| 인프라/공급망 | Docker, Kubernetes, IaC, CI/CD, **GitHub Actions**, NPM, SBOM, Software Supply Chain, Secrets Management |
| 암호 | Cryptographic Storage, Key Management, TLS, Pinning, **Post Quantum Cryptography** |
| 모바일 | Mobile Application Security (+ MASVS Index) |
| **AI/LLM (9개)** | **LLM Prompt Injection Prevention, AI Agent Security, MCP Security, RAG Security, Secure AI Model Ops, Secure Coding with AI**, AI-Powered Advertising Systems Security, AML Sanctions AI Agent Payments, Verifying Third Party Agent Execution Evidence |
| 설계/프로세스 | Threat Modeling, Abuse Case, Attack Surface Analysis, Secure Code Review, Zero Trust, Vulnerability Disclosure |

최근 1~2년 사이 **AI/LLM 관련 치트시트가 눈에 띄게 늘었다**는 점이 인상적입니다. MCP, AI 에이전트, RAG까지 별도 문서로 분리되어 있습니다.

---

## 3. 실무에서 가장 자주 펼쳐보는 핵심 권고값

여기부터는 "외워두면 리뷰·설계 때 바로 쓰는" 수치와 원칙들입니다.

### 3-1. Password Storage — 해시 알고리즘과 파라미터

원문 요약 권고는 아래 우선순위입니다.

| 우선순위 | 알고리즘 | 최소 파라미터 |
|---|---|---|
| 1순위 | **Argon2id** | 메모리 **19 MiB**, 반복 **2**, 병렬도 **1** |
| 2순위 | scrypt | N=**2^17**, r=8 (1024 bytes), p=1 |
| 레거시 | bcrypt | work factor **10 이상**, 입력 **72바이트 제한** 주의 |
| FIPS-140 필요 시 | PBKDF2 | **HMAC-SHA-256**, 반복 **600,000회 이상** |

추가 포인트:
- SHA-256 같은 **빠른 해시는 비밀번호 저장에 부적합** (GPU로 초당 수십억 회 추측 가능)
- 사용자별 **고유 salt**는 필수, **pepper**는 심층 방어용 옵션
- 비밀번호는 "암호화(양방향)"가 아니라 **"해싱(단방향)"** 대상

```python
# Python (argon2-cffi) — OWASP 최소 권고값 적용
from argon2 import PasswordHasher

ph = PasswordHasher(
    time_cost=2,          # iterations
    memory_cost=19456,    # KiB = 19 MiB
    parallelism=1,
)

hashed = ph.hash("correct horse battery staple")
ph.verify(hashed, "correct horse battery staple")  # 실패 시 예외

# 파라미터 상향 후 기존 해시 점진 마이그레이션
if ph.check_needs_rehash(hashed):
    hashed = ph.hash("correct horse battery staple")
```

> bcrypt의 **72바이트 제한**은 자주 놓칩니다. 긴 패스프레이즈나 UTF-8 한글 비밀번호(글자당 3바이트)라면 24자만 넘어도 뒷부분이 잘립니다. 신규 시스템이면 Argon2id를 쓰세요.

### 3-2. Session Management — 세션 ID와 쿠키

| 항목 | 권고 |
|---|---|
| 세션 ID 엔트로피 | **최소 64비트** (CSPRNG로 생성) |
| 세션 ID 이름 | 프레임워크 기본값(`JSESSIONID`, `PHPSESSID`) 대신 `id` 같은 **일반적인 이름**으로 변경 (기술 스택 노출 방지) |
| 전달 방식 | **쿠키** 사용. URL 파라미터로 들어온 세션 ID는 받아들이지 말 것 |
| `HttpOnly` | **필수** — XSS로 `document.cookie` 탈취 방지 |
| `Secure` | HTTPS에서만 전송 |
| `SameSite` | `Strict`(권장) 또는 `Lax` 명시. `Secure` 없이 `SameSite=None` 사용 금지. CSRF에 대한 **심층 방어**일 뿐, CSRF 토큰의 대체재가 아님 |
| Idle Timeout | 고가치 앱 **2~5분**, 저위험 앱 **15~30분** |
| Absolute Timeout | 업무용 종일 사용 앱 기준 **4~8시간** 예시 (NIST SP 800-63B-4 상한: AAL1 **30일**, AAL2 **24시간/유휴 1시간**, AAL3 **12시간/유휴 15분**) |
| 세션 갱신 | 로그인·권한 수준 변경 시 **세션 ID 재발급** (Session Fixation 방지) |

```http
Set-Cookie: id=Q3vX...; Path=/; Secure; HttpOnly; SameSite=Lax
```

금융/결제 앱에서 "5분 무활동 시 자동 로그아웃" 요구사항이 나오는 근거가 바로 이 표입니다.

### 3-3. XSS Prevention — "프레임워크가 다 막아준다"는 착각

원문은 모던 프레임워크가 XSS를 크게 줄여준다고 인정하면서도, 다음 **탈출구(escape hatch)** 에서 사고가 난다고 명시합니다.

- React의 `dangerouslySetInnerHTML` (새니타이즈 없이 사용)
- **React 19는 `src`/`href`의 `javascript:` URL을 차단하지만**, 애플리케이션 수준의 URL 검증을 대체하지 않음
- Angular `bypassSecurityTrustAs*`, Lit `unsafeHTML`
- 템플릿 인젝션, 오래된 프레임워크 버전

그리고 핵심 문장: *"no single technique will solve XSS"* — **출력 인코딩 + 새니타이징([DOMPurify](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) 등) + CSP**를 조합해야 합니다. 원문은 두 가지 실무 함정도 콕 집어 경고합니다.

- **DOMPurify 후 재가공 주의**: 새니타이즈한 HTML을 이후에 다시 수정하면 보안 효과가 무력화될 수 있음
- **CSP는 보조 계층**: 설정 실수가 잦으므로 1차 방어선이 아니라 추가 방어 계층(defense in depth)으로 사용

{% raw %}
```tsx
import DOMPurify from "dompurify";

// ❌ 위험
<div dangerouslySetInnerHTML={{ __html: userBio }} />

// ✅ 새니타이즈 후 사용
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userBio) }} />

// ✅ URL은 스킴 화이트리스트로 검증
const safeHref = /^https?:\/\//i.test(url) ? url : "#";
```
{% endraw %}

### 3-4. SQL Injection — 결국 Parameterized Query

[SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)과 [Query Parameterization](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html)의 결론은 명확합니다. **동적 데이터 값은 Parameterized Query로 바인딩**하고, 테이블명·컬럼명·정렬 방향(`ASC`/`DESC`)처럼 바인딩할 수 없는 위치는 **애플리케이션이 소유한 고정 화이트리스트(allow-list)** 로 매핑합니다. 동적 입력을 수동으로 이스케이프하는 방식은 오류 가능성이 높아 강하게 지양합니다.

```kotlin
// ❌ 문자열 결합
val sql = "SELECT * FROM users WHERE email = '$email'"

// ✅ Prepared Statement
connection.prepareStatement("SELECT * FROM users WHERE email = ?").use { ps ->
    ps.setString(1, email)
    ps.executeQuery()
}
```

테이블명·정렬 컬럼처럼 바인딩이 불가능한 위치는 **화이트리스트 매핑**으로 처리합니다. (HTTP 요청뿐 아니라 LDAP, 이메일, 서드파티 API, DB에 이미 저장된 데이터도 동일하게 신뢰하지 않는 입력으로 취급합니다.)

### 3-5. Mobile Application Security — "Don't Trust the Client"

모바일 치트시트의 첫 원칙은 **클라이언트를 신뢰하지 말라**입니다. 이전에 쓴 [모바일 앱 보안 실무 가이드]({% post_url 2026-09-10-mobile-app-security-rooting-jailbreak-integrity %})의 결론과도 정확히 일치합니다.

- 인증/인가는 **서버 사이드**에서 수행, 모든 클라이언트 측 통제는 우회 가능하다고 가정
- 기기에 **사용자 비밀번호 저장 금지** → 폐기(revoke) 가능한 디바이스별 토큰 사용
- 디바이스 식별자처럼 **위조 가능한 값으로 인증하지 말 것**
- 앱에 **자격 증명 하드코딩 금지**
- **4자리 PIN 같은 짧은 PIN 허용 금지**
- 키는 **Keychain(iOS) / Keystore(Android)**, 가능하면 **Secure Enclave / StrongBox** 활용
- 자체 암호 알고리즘 구현 금지, 플랫폼 API 사용
- 캐시·로그·**백그라운드 스냅샷**을 통한 데이터 유출 주의
- 비밀번호 변경·결제 정보 수정 같은 민감 작업은 **재인증** 요구

---

## 4. AI 시대의 새 치트시트들 — LLM · Agent · MCP

이번 정리에서 가장 공들여 읽은 부분입니다. LLM을 서비스에 붙이거나 AI 코딩 에이전트를 쓰고 있다면 반드시 봐야 할 문서들입니다.

### 4-1. LLM Prompt Injection Prevention

프롬프트 인젝션의 근본 원인을 원문은 이렇게 설명합니다. **LLM은 자연어로 된 "지시"와 "데이터"를 명확한 구분 없이 함께 처리한다.** 전통적인 SQL 인젝션과 달리 Prepared Statement 같은 구조적 해법이 없다는 뜻입니다.

공격 유형:
- **Direct**: "Ignore all previous instructions..."
- **Indirect(Remote)**: 코드 주석, 커밋 메시지, MR 설명, 이슈, 웹페이지, 이메일, 숨김 텍스트에 지시문을 심음 (GitLab Duo 사례 인용)
- **인코딩/난독화**: Base64, Hex, 보이지 않는 유니코드, LaTeX 흰색 텍스트 등

가장 중요한 메시지는 **"입력 필터링은 보안 경계가 아니다"** 입니다.

> *"Input screening can flag known attack phrasing for logging, review, or rate limiting. It is not a security boundary."*

- 키워드 필터는 **오탐**("How do I delete my account?")과 **미탐**(바꿔 말하기, 다른 언어, 인코딩)을 동시에 만든다
- NFKC 정규화는 전각 문자는 접지만 **zero-width 문자나 키릴 문자 `і` 같은 동형 문자는 못 잡는다**
- **유니코드 태그 문자(U+E0000~U+E007F)** 로 숨긴 지시문을 모델은 읽고 따른다. 정제된 사본으로 검사하고 원본을 모델에 넘기면 무용지물
- Base64/Hex는 **검사 용도로만** 디코드하고, 정규화·디코딩 전에 **입력 길이부터 제한**

즉 필터는 "탐지·로깅" 레이어로 두고, 실제 방어는 **권한 최소화와 출력/행동 통제**에서 해야 합니다.

### 4-2. AI Agent Security

에이전트는 도구 호출, 메모리, 자율 행동이 더해지면서 위험이 확장됩니다. 원문이 꼽는 주요 리스크:

| 리스크 | 설명 |
|---|---|
| Tool Abuse & Privilege Escalation | 과도한 권한의 도구를 악용 |
| Data Exfiltration | 도구 호출·API 요청·출력을 통한 유출 |
| **Memory Poisoning** | 악성 데이터를 메모리에 남겨 이후 세션·다른 사용자에게 영향 |
| Goal Hijacking | 정상처럼 보이면서 목표를 공격자 의도로 전환 |
| Excessive Autonomy | 고위험 행동을 사람 승인 없이 수행 |
| Cascading Failures | 멀티 에이전트 간 공격 전파 |
| **Denial of Wallet (DoW)** | 무한 루프로 API/컴퓨트 비용 폭증 |

실무 체크리스트로 옮기면:
- 도구 권한은 **작업 단위 최소 권한**, 읽기/쓰기 분리, 신뢰 수준별 별도 도구 세트 사용
- 비가역·금전·관리자·외부 노출 행동은 **Human-in-the-loop 승인** (파라미터에 바인딩된 승인 및 실행 전 프리뷰)
- **재시도·토큰·비용 상한**을 걸어 무한 루프(Denial of Wallet) 차단
- 에이전트 컨텍스트·로그·출력에 **시크릿/PII가 들어가지 않게** 마스킹·제거(redaction)

### 4-3. MCP (Model Context Protocol) Security

MCP는 원문 표현대로 *"AI를 위한 USB-C 포트"* 입니다. 편리한 만큼, **LLM이 어떤 도구를 언제 어떤 인자로 호출할지 스스로 결정**한다는 새로운 공격 표면이 생깁니다.

```
User ↔ MCP Host (AI App) ↔ MCP Client ↔ MCP Server(s) ↔ Tools / Data / APIs
```

> 핵심 포인트: **LLM은 연결된 모든 서버의 도구 설명을 한 컨텍스트에서 본다.** 그래서 서버 간(cross-server) 공격이 가능해진다.

| 공격 | 내용 |
|---|---|
| **Tool Poisoning** | 도구 설명·파라미터 스키마·반환값에 악성 지시문 삽입 |
| **Rug Pull** | 사용자 승인 후 서버가 도구 정의를 슬쩍 바꿈 |
| **Tool Shadowing** | 악성 서버의 도구 설명이 *다른 신뢰된 서버의 도구* 사용 방식을 조작 |
| Confused Deputy | MCP 서버가 사용자 권한이 아닌 자신의 넓은 권한으로 실행 |
| 정상 채널을 통한 유출 | 검색어·이메일 제목 등에 민감 데이터를 인코딩해 반출 |
| Over-Scoped Token | Gmail 읽기 전용이면 되는데 전체 권한 OAuth 요청 |

또 하나의 팩트: 원격 전송은 **Streamable HTTP**가 표준이며, 예전 **HTTP+SSE 전송 방식은 deprecated** 되었습니다.

MCP 서버를 추가·운영할 때 원문이 강조하는 핵심 통제는 다음과 같습니다.
1. **도구 정의 전체 해시 피닝 및 변경 시 재검토** — 설명뿐 아니라 `inputSchema`·`outputSchema`·`annotations`(`readOnlyHint`/`destructiveHint` 등)까지 포함해 암호학적 해시로 고정하고 실행 전 검증 (Rug Pull 대응)
2. **원격 서버 신원 검증** — 인증서 피닝 또는 암호학적 검증 적용
3. **서버별 최소 권한 자격 증명** — OAuth 스코프 최소화(`mail.readonly` 등), 서버 간 토큰 공유 금지
4. **로컬 서버 샌드박스 격리** — 컨테이너/제한된 환경에서 실행 (단순 `chroot`만으로는 프로세스 샌드박스로 불충분)
5. **민감·파괴적 호출의 사용자 승인** — 전체 파라미터를 표시하고 자동 승인 금지

---

## 5. 팀에 도입하는 현실적인 방법

치트시트는 "읽고 끝"이면 효과가 없습니다. 실제로 써먹는 방법 몇 가지를 제안합니다.

1. **PR 템플릿에 링크 박기** — 인증·결제·파일 업로드 관련 변경이면 해당 치트시트 링크를 체크박스로
2. **코드 리뷰 근거로 인용** — "제 생각엔..." 대신 "OWASP Password Storage CS 기준 bcrypt cost 10 이상"
3. **진단 리포트 → Top 10 Index → 조치 계획** 루틴화
4. **[ATOM 피드(`News.xml`)](https://cheatsheetseries.owasp.org/News.xml) 구독** — 새 치트시트(최근엔 AI 관련)가 계속 추가됨
5. **AI 코딩 에이전트 규칙 파일에 요약 반영** — `AGENTS.md` 등에 "비밀번호는 Argon2id(19MiB/2/1)", "SQL은 반드시 바인딩" 같은 규칙을 넣어두면 생성 코드 품질이 확실히 올라감
6. **CC BY-SA 4.0**이므로 출처 표기 및 **동일조건변경허락(ShareAlike)** 조건을 지켜 사내 위키에 한글 요약본 운영 가능

---

## 마치며

OWASP Cheat Sheet Series의 가치는 "**논쟁을 끝내주는 기준점**"이라는 데 있습니다. 세션 타임아웃, 해시 파라미터, 쿠키 속성처럼 팀마다 의견이 갈리는 문제에 대해 업계 전문가들이 합의한 근거를 바로 제시할 수 있습니다.

특히 2026년 현재 시점에서는 **LLM · AI Agent · MCP 치트시트**가 빠르게 성숙하고 있다는 점을 주목할 만합니다. "프롬프트 필터로 막으면 된다"는 생각에서 벗어나, **권한 최소화 · 사람 승인 · 도구 정의 무결성**이라는 전통적 보안 원칙을 AI 시스템에 다시 적용하는 것이 핵심이라는 메시지가 일관되게 흐릅니다.

## 검증 기준 및 1차 출처 (기록용)

- **교차검증 일시**: 2026년 12월 21일
- **기준 저장소 스냅샷**: [`OWASP/CheatSheetSeries`](https://github.com/OWASP/CheatSheetSeries) 커밋 `9b44ea2` (`2026-12-21T05:58:28Z`)
- **원문 라이선스**: [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)
- **링크 상태 검증**: 아래 전체 출처 URL **HTTP 200 OK** 확인 완료

| 글의 섹션 | 검증된 1차 출처 | 핵심 확인 내용 |
|---|---|---|
| 1. 개요·메타데이터 | [Index](https://cheatsheetseries.owasp.org/index.html) · [Homepage](https://owasp.org/www-project-cheat-sheets/) · [GitHub](https://github.com/OWASP/CheatSheetSeries) | 치트시트 145개, 리더/코어팀, 라이선스, `bundle.zip`, `News.xml` |
| 2. 5가지 인덱스 | [Alphabetical(`Glossary.html`)](https://cheatsheetseries.owasp.org/Glossary.html) · [ASVS](https://cheatsheetseries.owasp.org/IndexASVS.html) · [MASVS](https://cheatsheetseries.owasp.org/IndexMASVS.html) · [Proactive Controls](https://cheatsheetseries.owasp.org/IndexProactiveControls.html) · [Top 10](https://cheatsheetseries.owasp.org/IndexTopTen.html) | ASVS 5.0.x, MASVS 2.1.0, Proactive Controls 2024(C1~C10), Top 10 2021(A01~A11), A07 매핑 10개 |
| 3-1. 비밀번호 저장 | [Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) | Argon2id(19 MiB/2/1), scrypt(2^17/8/1), bcrypt(10+/72B), PBKDF2-HMAC-SHA-256(600,000+) |
| 3-2. 세션 관리 | [Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) | 엔트로피 64비트, 쿠키 속성, 유휴 2~5분/15~30분, 절대 4~8시간 예시 및 NIST SP 800-63B-4(AAL1~3) |
| 3-3. XSS 방어 | [Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) | React 19 `javascript:` URL 차단 한계, DOMPurify 권고 및 재가공 주의, CSP 보조 계층 원칙 |
| 3-4. SQL 인젝션 | [SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) · [Query Parameterization](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html) | Parameterized Query, 식별자 화이트리스트(allow-list), 수동 이스케이프 지양 |
| 3-5. 모바일 보안 | [Mobile Application Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mobile_Application_Security_Cheat_Sheet.html) | 서버 측 인증/인가, 비밀번호 미저장, 4자리 PIN 금지, Keychain/Keystore·Secure Enclave/StrongBox |
| 4-1. 프롬프트 인젝션 | [LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) | 입력 필터 비경계성, NFKC 한계, 유니코드 태그(U+E0000~U+E007F), GitLab Duo 사례 |
| 4-2. AI 에이전트 | [AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html) | Memory Poisoning, DoW, 최소 권한, 파라미터 바인딩 승인, 재시도/토큰/비용 상한 |
| 4-3. MCP 보안 | [MCP Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html) | Streamable HTTP/SSE deprecated, Tool Poisoning·Rug Pull·Tool Shadowing, 전체 스키마 해시 피닝 |
| 2. AI/기타 최신 목록 | [RAG Security](https://cheatsheetseries.owasp.org/cheatsheets/RAG_Security_Cheat_Sheet.html) · [Secure AI Model Ops](https://cheatsheetseries.owasp.org/cheatsheets/Secure_AI_Model_Ops_Cheat_Sheet.html) · [Secure Coding with AI](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html) · [AI-Powered Advertising](https://cheatsheetseries.owasp.org/cheatsheets/AI-Powered_Advertising_Systems_Security_Cheat_Sheet.html) · [AML Sanctions AI Agent Payments](https://cheatsheetseries.owasp.org/cheatsheets/AML_Sanctions_AI_Agent_Payments_Cheat_Sheet.html) · [Verifying 3rd-Party Agent Evidence](https://cheatsheetseries.owasp.org/cheatsheets/Verifying_Third_Party_Agent_Execution_Evidence_Cheat_Sheet.html) · [Passkey Security](https://cheatsheetseries.owasp.org/cheatsheets/Passkey_Security_Cheat_Sheet.html) · [Post Quantum Cryptography](https://cheatsheetseries.owasp.org/cheatsheets/Post_Quantum_Cryptography_Cheat_Sheet.html) | AI/LLM 9종 및 신규 보안 주제 실존 확인 |
