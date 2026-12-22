# ✨ AI가 만든 UI를 프로처럼 다듬는 애니메이션·디자인 스킬 (Emil Kowalski 한국어판)

한국어 · [English](README.en.md)

> **원본 출처 (Original Repository)**: [emilkowalski/skills](https://github.com/emilkowalski/skills) (License: MIT) — 본 저장소는 인기 AI 스킬을 한국어 환경에서 바로 쓰기 쉽게 번역·현지화한 버전입니다.

## 3초 훅 (빠른 요약)

- **무엇인가요?** Vercel·Linear 출신 디자인 엔지니어 **Emil Kowalski**(Sonner·Vaul 제작자)가 자기 `~/.claude` 스킬을 공개한 모음집입니다. AI 코딩 에이전트가 어색하게 만드는 **애니메이션 이징·지속시간·스프링·제스처·팝오버 원점·`clip-path`·성능·접근성**을 프로 수준 기준으로 짚어 주고 고쳐 줍니다. 보통 AI가 "그럴듯하지만 뭔가 어설픈" UI를 만드는 이유를 규칙으로 잡아냅니다.
- **3초 사용법:** UI를 만들거나 고친 뒤 `/animate`(애니메이션 생성)·`/review-animations`(엄격 리뷰)·`/learn-taste`(이번 세션의 디자인 교정을 DESIGN.md 규칙으로 저장)를 부르면 됩니다. 어떤 스킬을 써야 할지 모르면 `/ask-emil`에게 상황을 설명하세요.
- **3초 설치**

  ```bash
  # 어떤 에이전트에서든 (skills CLI)
  npx skills@latest add pyojeonglim/ui-motion-polish-ko
  ```

  ```bash
  # Claude Code 플러그인으로 설치
  /plugin marketplace add emilkowalski/skills
  /plugin install emil@emilkowalski
  ```

- **한국어판 안내:** `README.md`와 핵심 스킬 5개(`emil-design-eng`, `animate`, `review-animations`, `learn-taste`, `ask-emil`)의 `SKILL.md`를 한국어로 번역했습니다. 원문은 각각 `README.en.md`, `SKILL.en.md`에 그대로 보존했습니다. 나머지 스킬 문서·`RECIPES.md`·`STANDARDS.md`·`CATALOG.md`·`plugin.json`은 원본 그대로(영문)입니다. 스킬 이름·명령어·코드 예제·CSS 값은 원본과 동일합니다.

---

# 디자이너와 엔지니어를 위한 스킬 (Skills For Designers and Engineers)

[![skills.sh](https://skills.sh/b/emilkowalski/skills)](https://skills.sh/emilkowalski/skills)

디자이너와 엔지니어가 **더 나은 사용자 인터페이스**를 만들도록 돕는 스킬입니다.

애니메이션이나 디자인에서 "지금 고른 선택이 맞는 걸까?"를 판단하기는 어렵습니다. 이 스킬들은 그 올바른 결정에 더 빨리 도달하도록 돕습니다.

스킬은 제가 Vercel과 Linear 같은 회사에서 일하며 쌓은 경험을 바탕으로 만든 것입니다.

여기 있는 모든 스킬은 **도메인 전문성의 부산물**입니다. AI는 그 전문성을 대체하지 않습니다. 오히려 전문성을 몇 배로 증폭시켜 다른 사람들보다 훨씬 나아지게 해 줍니다.

그러니 코딩, 디자인, 또는 어떤 분야든 전문성을 길러 보세요. 정말 가치 있는 일입니다.

새 스킬 소식은 여기서 받아볼 수 있습니다:

[뉴스레터 구독하기](https://aiforui.dev/newsletter)

## 설치

```bash
npx skills@latest add emilkowalski/skills
```

또는 Claude Code에서 플러그인으로 설치합니다:

```
/plugin marketplace add emilkowalski/skills
/plugin install emil@emilkowalski
```

플러그인 스킬은 네임스페이스가 붙으므로 `/emil:animate`, `/emil:review-animations`처럼 부릅니다. 요청이 스킬과 맞으면 Claude가 알아서 집어 들기도 합니다.

[aiforui.dev/skills](https://aiforui.dev/skills)의 각 스킬 페이지에서는 언제 쓰는지, 결과 예시는 어떤지, 어떤 프롬프트를 넣어 보면 되는지 볼 수 있습니다.

## 왜 써야 하나요?

**에이전트는 취향(taste)이 좋지 않습니다.**

에이전트가 애니메이션에 엉뚱한 재료를 고르는 것을 수도 없이 봤습니다. 들어오는(enter) 애니메이션에 `ease-out`을 써야 하는데 `ease-in`을 쓴다든지([이유는 여기](https://emilkowal.ski/ui/7-practical-animation-tips#4.-choose-the-right-easing)), UI에 반투명 그림자 대신 불투명한 테두리를 쓴다든지요.

이런 작은 것들이 쌓여 인터페이스를 훌륭하게 만들기도, 흐지부지하게 만들기도 합니다.

[Agents with Taste](https://emilkowal.ski/ui/agents-with-taste)에서 설명하듯, 이 스킬들은 에이전트가 저지를 수 있는 사소한 실수들을 모두 나열하고 고치는 법을 알려 줍니다.

이것이 좋은 인터페이스로 가는 지름길입니다. AI가 뽑아낸 흔해 빠진 결과물(slop) 속에서 눈에 띄는 지름길이기도 합니다.

## 스킬 안내

### 한국어로 번역된 핵심 스킬 (이 저장소)

- **[emil-design-eng](skills/emil-design-eng/SKILL.md)** — 대표 스킬. 애니메이션 전반에 더해 디자인 조언까지 담았습니다. 좁은 스킬이 맞지 않을 때의 기본기입니다.
- **[animate](skills/animate/SKILL.md)** — 올바른 곡선·지속시간·속성 등을 고르며 애니메이션을 처음부터 만듭니다(코드까지 작성).
- **[review-animations](skills/review-animations/SKILL.md)** — 엄격한 기준으로 애니메이션을 리뷰합니다. 기본값은 "지적", 통과는 손에 넣어야 하는 것.
- **[learn-taste](skills/learn-taste/SKILL.md)** — 세션에서 오간 디자인 교정을 이유와 함께 규칙으로 만들어 `DESIGN.md`·프로젝트 스킬·린트 검사로 남깁니다.
- **[ask-emil](skills/ask-emil/SKILL.md)** — 어떤 스킬을 언제 써야 할지 모르겠으면 상황을 설명하고 맞는 스킬(또는 순서)을 안내받습니다.

### 원본 영문으로 제공되는 스킬

- **[animate-expo](https://aiforui.dev/skills/animate-expo)** — React Native·Expo용 같은 기준의 스킬: 제스처, 시트, 햅틱, 화면 전환, 모션을 JS 스레드 밖에 두기.
- **[improve-animations](https://aiforui.dev/skills/improve-animations)** — 코드베이스 전체의 애니메이션을 감사하고, 어떤 에이전트(또는 더 싼 모델)든 실행할 수 있는 우선순위별 자체 완결형 계획을 뽑아 줍니다.
- **[find-animation-opportunities](https://aiforui.dev/skills/find-animation-opportunities)** — 모션이 진짜 도움이 될 곳을 UI에서 찾아 주고, 애니메이션하지 말아야 할 곳도 알려 줍니다.
- **[remove-animations](https://aiforui.dev/skills/remove-animations)** — 반대 방향: 앱에 필요 없는 애니메이션(키보드 단축키 모션, 섹션마다 페이드인, 툴팁 그룹마다 딜레이 등)을 걷어냅니다.
- **[choreograph](https://aiforui.dev/skills/choreograph)** — 함께 움직이는 여러 요소를 조율합니다: 무엇이 먼저이고 무엇이 따라오는지, 병렬 실행은 무엇인지, 가만히 있어야 할 것은 무엇인지.
- **[animation-performance](https://aiforui.dev/skills/animation-performance)** — 프레임이 떨어지는 애니메이션을 고칩니다. 대부분의 에이전트가 놓치는 미묘한 문제까지 다룹니다.
- **[animation-vocabulary](https://aiforui.dev/skills/animation-vocabulary)** — 정확한 용어를 알려 주어 AI에게 원하는 애니메이션을 더 잘 설명하게 합니다.
- **[apple-design](https://aiforui.dev/skills/apple-design)** — Apple WWDC 디자인 강연에서 뽑아 웹용으로 다듬은, Apple식 인터페이스 디자인과 유연한 물리 모션 원칙.
- **[gestures](https://aiforui.dev/skills/gestures)** — 손가락을 1:1로 따라가고, 놓는 속도를 이어받고, 애니메이션 도중에도 잡을 수 있는 드래그·스와이프·시트 상호작용.
- **[pick-ui-library](https://aiforui.dev/skills/pick-ui-library)** — 에이전트가 토스트를 직접 만들거나 버려진 패키지를 깔지 않고, 제가 쓰고 신뢰하는 라이브러리 목록에서 맞는 걸 고르게 합니다.
- **[ui-research](https://aiforui.dev/skills/ui-research)** — 만들기 전에 최고의 제품들이 그 UI 문제를 어떻게 푸는지 조사하고, 정확한 수치와 함께 추천 하나를 줍니다. 핸드오프를 요청하면 다른 에이전트에 붙여 넣을 프롬프트도 만듭니다.
- **[prototype](https://aiforui.dev/skills/prototype)** — 설명한 UI 조각의 여러 다른 버전을 만들어 스위처로 넘겨 보게 합니다.
- **[mobile-native](https://aiforui.dev/skills/mobile-native)** — 웹 앱이 폰에서 네이티브처럼 느껴지게: 끈적한 호버 상태, 탭 하이라이트 플래시, 100vh 버그, 입력 시 확대, 굼뜬 탭, 세이프 에어리어 등.
- **[break-ui](https://aiforui.dev/skills/break-ui)** — 최악의 데이터(긴 이름, 특이한 이메일, 한 글자 이름, 거대한 숫자, 빈 목록, 긴 라벨)로 UI를 망가뜨려 봅니다.
- **[fix-layout-shift](https://aiforui.dev/skills/fix-layout-shift)** — 느린 연결에서 모바일·데스크톱 폭으로 모든 페이지를 열어 레이아웃 시프트(로드 시와 상호작용 후 모두)를 기록하고, 증상이 아닌 원인을 고친 뒤 개선 전후 영상을 남깁니다.
- **[interrupt-ui](https://aiforui.dev/skills/interrupt-ui)** — 앱의 모든 애니메이션을 중간에 끊어 보고, 튀거나, 다시 시작하거나, 클릭을 무시하는 것들을 고칩니다.
- **[ask-sonner](https://aiforui.dev/skills/ask-sonner)** — 제 토스트 라이브러리 [Sonner](https://sonner.emilkowal.ski) 사용법: 설정, 스타일, 레시피, 흔한 문제 해결.
- **[write-swift](https://aiforui.dev/skills/write-swift)** — 모던 Swift 작성법(값 타입 모델링, Swift 6 동시성, API 설계, 성능, Swift Testing, 매크로 등).

---

원본 저장소의 소개 카드 이미지:

<a href="https://aiforui.dev/">
<img width="360" height="202" alt="Skills for Designers and Engineers" src="https://github.com/user-attachments/assets/84fca9a6-0b2b-4927-8f48-f3ce194a5c47" />
</a>

## 라이선스·출처

- 원본: [emilkowalski/skills](https://github.com/emilkowalski/skills) — MIT License, Copyright (c) 2026 Emil Kowalski
- `LICENSE` 파일은 원본 그대로 보존했습니다.
- 각 스킬 문서 끝의 `https://aiforui.dev/skills/...` 링크는 원작자(Emil Kowalski)의 공식 문서입니다.
