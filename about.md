---
layout: page
title: About
permalink: /about/
---

# About

안녕하세요, **Glenn Yu** 입니다.

모바일 앱과 광고 SDK 사이를 오가며 일하고 있습니다.
Android 가 본진이지만, 필요하면 React Native 브릿지도 짜고
백엔드도 만지고 AI 도구도 손봅니다. 새로 배운 것들과
실무에서 부딪힌 문제들을 이곳에 정리합니다.

## What I do

- **Mobile** — Android (Kotlin · Compose), iOS (Swift), React Native, Flutter Bridge
- **Adtech** — SSP / Mediation / SDK Bridge — 광고 송출 파이프라인
- **Backend** — Spring Boot, PHP — 광고 서버·정산
- **AI / Tooling** — Claude Code, Codex, 자동화 스크립트

## 일하는 방식

- **반복되는 일은 도구로 만듭니다.** 여러 앱의 [릴리스를 CLI 하나로 묶고, 자동화를 어디서 멈출지]({{ '/posts/fleet-release-automation/' | relative_url }})를 코드로 정합니다.
- **빌드가 됐다고 끝내지 않습니다.** [R8 릴리스 빌드는 CI에서 따로 검증]({{ '/posts/r8-release-ci-verification/' | relative_url }})합니다.
- **AI 에이전트는 이어받을 수 있게 씁니다.** 도구 하나의 대화 기억에 기대지 않고 [Git 기반으로 작업을 인계]({{ '/posts/multi-agent-cli-neutral-handoff/' | relative_url }})합니다.
- **숫자는 정의부터 맞춥니다.** Android와 iOS를 비교하기 전에 [집계 기준]({{ '/posts/ga4-mobile-app-failure-rate/' | relative_url }})을 먼저 봅니다.

## Stack

- **Languages** — Kotlin, Swift, Java, TypeScript, PHP, Bash
- **Android** — Jetpack Compose, Coroutines, Room, Hilt, Gradle
- **Cross-platform** — React Native, Flutter
- **Web/BE** — Spring Boot, PHP, Node.js
- **Infra** — GitHub Actions, Docker

## Projects

아래 8개 모바일 앱은 GWANGY의 **HAMDAE Character/App Family**입니다. 같은 오리지널 캐릭터가 앱의 기능에 맞는 역할과 소품으로 확장됩니다. 앱 소개는 [gwangy.com](https://gwangy.com)에도 있습니다.

{% include app-grid.html %}

## Links

- 🌐 **Personal site** — [gwangy.com](https://gwangy.com)
- 📒 **Naver blog** — [blog.naver.com/kcskiller](https://blog.naver.com/kcskiller)
- 💻 **GitHub** — [@{{ site.author.github }}](https://github.com/{{ site.author.github }})
- ✉️ **Email** — [{{ site.author.email }}](mailto:{{ site.author.email }})

> 💡 `Cmd+K` (Mac) / `Ctrl+K` (Win) 누르면 빠른 탐색이 열립니다.
