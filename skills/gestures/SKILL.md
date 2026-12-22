---
name: gestures
description: "Build drag, swipe, and sheet interactions that track the finger 1:1 and stay interruptible. Use when building or fixing anything the user drags, swipes, flings, holds, or dismisses with a gesture — drawers, sheets, swipe-to-dismiss toasts and cards, drag-to-reorder, pull-to-refresh, hold-to-confirm — or when a gesture feels laggy, disconnected from the finger, jumps on release, or can't be caught mid-animation. Triggers on — gesture, drag, swipe, fling, sheet, snap points, Base UI Drawer, Vaul, Motion drag props, rubber-band, pull to refresh, hold to delete, touch-action, \"doesn't follow my finger\", \"jumps when I let go\", \"can't grab it mid-animation\". | 한국어: 손가락을 1:1로 따라가고 중간에 끊어도 잡을 수 있는 드래그·스와이프·시트 상호작용을 만듭니다. 사용자가 드래그·스와이프·플링·길게 누르기·제스처로 닫는 것을 만들거나 고칠 때 — 드로어, 시트, 스와이프로 닫는 토스트와 카드, 드래그로 순서 바꾸기, 당겨서 새로고침, 길게 눌러 확인 — 또는 제스처가 느리거나, 손가락과 분리돼 있거나, 놓을 때 튀거나, 애니메이션 중간에 잡히지 않을 때 사용합니다. 트리거: gesture, drag, swipe, fling, sheet, snap points, Base UI Drawer, Vaul, Motion drag props, rubber-band, pull to refresh, hold to delete, touch-action, \"손가락을 안 따라와요\", \"놓으면 튀어요\", \"애니메이션 중간에 못 잡아요\"."
---

# 제스처 기반 UI (Gesture-Driven UI)

물리적으로 느껴지는 제스처를 만드는 법. 제스처는 직접 조작(direct manipulation)입니다: 손가락이 내려가 있는 동안 UI는 손가락이고, 손가락이 떨어지는 순간 물리가 이어받습니다. 아래 모든 규칙은 이 나뉨에서 나옵니다.

## 첫 결정: 직접 만들 것인가, 이미 있는 해법을 쓸 것인가?

드로어 제스처를 *제대로* 하려면 관성 기반 드래그, 드래그 진행률에 맞춘 오버레이 불투명도, 속도를 반영한 닫기, 포커스 트래핑, Escape로 닫기가 필요합니다. 그건 오후 한나절이 아니라 몇 주 동안의 엣지 케이스입니다. **바텀 시트/드로어는 기본적으로 [Base UI의 Drawer](https://base-ui.com/react/components/drawer)**(`@base-ui/react/drawer`)를 쓰세요: 스와이프로 닫기, 스냅 포인트, 포커스 트래핑까지 있고, 직접 굴리기에는 어렵습니다. 프로젝트가 이미 Vaul 같은 다른 드로어 라이브러리를 쓰고 있다면 그대로 두세요. 제스처를 직접 만드는 건 어떤 라이브러리도 그 상호작용을 덮지 못할 때만입니다(커스텀 스와이프 카드, 맞춤형 드래그 상호작용). 헷갈리면 `../pick-ui-library/SKILL.md`를 읽으세요.

## 모든 제스처의 두 단계

어떤 제스처를 만들든 이 나뉨을 따라가세요. 단계를 섞는 것이 제스처가 잘못 느껴지는 1번 원인입니다.

```
포인터가 지금 내려가 있는가?
├── 예 → TRACK 단계: 위치가 포인터에 1:1로 대응합니다.
│         이징 없음. 지속시간 없음. 스프링 없음. 요소가 곧 손가락입니다.
└── 아니오 → RELEASE 단계: 물리가 모션을 마무리합니다.
              놓는 속도를 초기값으로 받은 스프링, 또는 컴포넌트가 CSS 전용일 때
              (Base UI Drawer, 길게 눌러 확인) CSS 트랜지션. 키프레임은 절대 금지.
```

### TRACK 단계 규칙

- **1:1은 정말 1:1입니다.** 위치는 `useMotionValue`(또는 직접 `transform` 쓰기)로 구동하고, 스프링이나 트랜지션은 절대 쓰지 마세요 — 추적 중 스프링을 쓰면 요소가 손가락 뒤를 따라가며 시럽 속에서 무언가를 끄는 것처럼 분리된 느낌이 납니다.
- **드래그하는 요소에 `transform`을 직접 쓰세요.** 부모의 CSS 변수를 갱신해 자식을 움직이지 마세요: CSS 변수는 상속되므로 바뀔 때마다 모든 자손의 스타일이 다시 계산됩니다. 이 바로 그 버그 때문에 Vaul의 드래그가 목록 항목이 ~20개를 넘으면 버벅였고, 요소에 `transform`을 직접 설정해 고쳤습니다.
- **이동 이벤트마다 React 상태를 쓰지 마세요.** pointermove마다 리렌더하면 프레임이 떨어집니다. 모션 값과 직접 스타일 쓰기는 렌더 사이클을 건너뜁니다.
- **가장자리에서는 고무줄처럼.** 경계를 넘겨 드래그하면 요소는 이동 거리의 일부만큼만 움직여야 합니다(Motion: `dragElastic` ≈ 0.2) — 딱 멈추지 마세요. 딱 멈추면 벽에 부딪힌 느낌이고, 저항은 "더 없어요"를 물리적으로 전달합니다.

### RELEASE 단계 규칙

- **커스텀 드래그는 제스처의 속도를 초기값으로 받은 스프링으로 끝냅니다.** 요소는 손가락이 움직이던 속도로 손가락을 떠나야 합니다. 여기서 고정 지속시간 이징을 쓰면 모든 플링이 똑같이 착지해 가짜처럼 보입니다.
- **거리 또는 속도로 닫으세요.** 거리 임계값(이동 거리의 ~40–50%)을 넘으면 닫히지만, 짧은 거리 위로 빠르게 튕겨도 닫혀야 합니다. Motion에서는 `onDragEnd`의 `info.offset`과 `info.velocity`에서 둘 다 읽으세요. 거리만 보는 임계값은 튕김을 무시하게 만듭니다.
- **바운스는 드래그 끝에서만.** 드래그는 힘을 가합니다 — 벽에 공을 던지는 것처럼 — 그래서 놓을 때 살짝 바운스하면 물리적으로 느껴집니다. 같은 요소를 버튼 누름으로 닫을 때는 **바운스 0**입니다: 힘이 가해지지 않았으니까요. 바운스는 0.1–0.3으로 두고, 바운스는 요소 크기에 반비례한다는 걸 기억하세요(작은 요소는 같은 느낌을 내려면 바운스가 더 커야 함).
- **되돌아오기(snap-back)는 빠르게.** 임계값을 넘지 못한 제스처는 스프링으로 빨리 되돌아오세요 — 느린 되돌아오기는 UI가 슬로 모션으로 사용자에게 맞서는 느낌입니다.

## 중단 가능성은 양보할 수 없습니다

사용자는 시트가 닫히는 도중에 잡아서 다시 끌어올릴 수 있어야 합니다. 스프링은 이걸 허용합니다: 비행 중간에 목표를 바꿔도 현재 속도를 유지하므로 방향 전환이 매끄럽습니다. CSS `@keyframes`는 0에서 다시 시작하고 잡을 수 없습니다 — 그래서 Sonner의 초기 CSS 등장 애니메이션은 두 번째 토스트가 도착할 때 토스트가 튀었습니다. **제스처가 닿을 수 있는 것에는 키프레임 애니메이션을 절대 쓰지 마세요.** CSS 트랜지션과 스프링만입니다.

## 연결된 값

드래그하는 요소는 혼자 있지 않습니다 — 오버레이는 흐려지고, 뒤 페이지는 스케일됩니다. 이것들은 드래그 진행률에서 파생시키고 따로 애니메이션하지 마세요:

```jsx
const y = useMotionValue(0);
const overlayOpacity = useTransform(y, [0, drawerHeight], [1, 0]);
```

진실의 원천이 하나면 오버레이는 드로어가 닫힌 만큼 항상 정확히 흐려집니다 — 제스처 중간에도, 사용자가 방향을 되돌릴 때도. 따로 도는 애니메이션 둘은 제스처가 끊기는 순간 어긋나기 시작합니다.

## Motion drag props

```jsx
const y = useMotionValue(0);

<motion.div
  drag="y"
  style={{ y }}
  dragConstraints={{ top: 0 }}
  dragElastic={0.2}
  dragMomentum={false}
  onDragEnd={(e, info) => {
    if (info.offset.y > threshold || info.velocity.y > 500) dismiss();
    else animate(y, 0, { type: 'spring', duration: 0.5, bounce: 0.2, velocity: info.velocity.y });
  }}
/>
```

`dragMomentum`은 기본으로 켜져 있습니다 — 던진 카드에는 맞고 단순한 위치 이동에는 틀립니다; 손가락이 멈추는 곳에서 요소가 멈춰야 하면 끄세요. 위 예시는 `onDragEnd`가 놓는 순간을 자체 스프링에 넘기므로 꺼 둡니다. `dragConstraints`는 ref 또는 경계 객체를 받습니다.

## 스프링 없이 시트: iOS 시트 곡선

Base UI의 Drawer는 스타일이 없으니 모션은 직접 씁니다. Vaul이 iOS 시트를 순수 CSS로 흉내 내는 곡선을 쓰세요: **500ms** 동안 `cubic-bezier(0.32, 0.72, 0, 1)`. 이 곡선은 시작이 매우 가파릅니다 — 그래서 500ms 지속시간에도 경쾌하게 느껴지면서 스프링처럼 부드럽게 앉습니다. 세 가지 규칙:

- **작게 떠 있는 드로어**(화면 가장자리에 닿지 않음)는 ~200ms로 덮어써야 합니다 — 500ms iOS 타이밍은 전체 폭으로 가장자리에 붙은 시트에서만 제대로 읽힙니다:
  ```css
  .DrawerPopup    { transition: transform 0.2s cubic-bezier(0.165, 0.84, 0.44, 1); }
  .DrawerBackdrop { transition: opacity  0.2s cubic-bezier(0.165, 0.84, 0.44, 1); }
  ```
- **컴포넌트가 하나의 실체처럼 느껴져야 합니다.** 드로어가 200ms에 열리면 높이 변화와 콘텐츠 크로스페이드도 같은 타이밍 계열이어야 합니다 — 느린 하위 애니메이션 하나가 전체를 고장 난 느낌으로 만듭니다.
- **손가락이 내려가 있는 동안은 트랜지션 없음.** 드래그 중 팝업에는 `data-swiping`이 붙으니 거기서 트랜지션을 끄세요(`.DrawerPopup[data-swiping] { transition: none; }`), 아니면 드로어가 손가락 뒤를 따라갑니다.

상호작용 자식에는 `data-base-ui-swipe-ignore`를 붙여 드로어 안 버튼을 눌러도 드래그가 시작되지 않게 하세요. 칩의 가로 줄처럼 한 축으로 스크롤되는 위젯에는 `x`로 설정해 세로 드래그는 여전히 드로어를 움직이게 하세요. Vaul에서는 속성이 `data-vaul-no-drag`입니다.

## 공간적 일관성

**요소는 들어온 방향으로 닫힙니다.** Sonner의 토스트는 아래에서 올라오므로 아래로 스와이프하면 닫힙니다 — 등장과 퇴장이 한 축을 공유하고, 그래서 제스처가 안내 없이도 발견되고 직관적으로 느껴집니다. 요소가 한 번도 움직인 적 없는 축으로 닫히는 제스처는 배워야 하지만, 등장을 역으로 되돌리는 것은 *느껴집니다*.

## 길게 누르기 제스처는 비대칭입니다

길게 눌러 삭제 같은 누르고 유지하는 상호작용은 누르는 동안 **`linear`**를 씁니다 — 애니메이션이 시간이 지나는 것을 시각화하고, 시간은 선형으로 지나가니까요; 다른 곡선은 얼마나 남았는지에 대해 거짓말을 합니다. 완료 전에 놓으면 `ease-out`으로 빠르게 되돌아옵니다. 의도하는 단계는 느리고 정직하며, 취소는 즉각적입니다. 여기서 대칭 타이밍은 버그입니다.

## 터치 체크리스트

출시하는 모든 제스처에 대해 이걸 돌려 보세요:

- **실제 폰에서 테스트** — 로컬 IP로 개발 서버에 접속하세요. 트랙패드 시뮬레이션은 터치에 대해 거짓말을 하고, 60Hz 데스크톱 모니터는 120Hz 폰에서 보이는 불투명도 트랜지션 거칠기를 숨깁니다.
- **히트 타깃 ≥ 44×44px.** 작은 시각적 타깃은 레이아웃을 키우는 대신 보이지 않는 `::before` 히트박스로 넓히세요.
- **드래그 축에 `touch-action`**(세로 드래그면 `touch-action: pan-x` 등)을 붙여 브라우저가 네이티브 스크롤로 제스처에 맞서지 않게 하세요.
- **호버 효과는 `@media (hover: hover) and (pointer: fine)` 뒤로 게이트**하세요 — 터치에서는 탭할 때 유령 호버가 발생합니다.

## Reduced motion

추적은 직접 조작입니다 — 사용자가 모션을 만들고 있으니 — 그대로 둡니다. 줄어드는 것은: 관성 플링, 바운스, 제스처 주변의 장식 모션입니다. `prefers-reduced-motion`에서는 놓을 때 바운스 많은 스프링 대신 짧은 불투명도/위치 변화로 자리 잡으세요.

## 그래도 이상하게 느껴질 때

"이상한" 스프링은 보통 `damping`을 키우면 고쳐집니다. 제스처가 끊기면 성능 문제입니다 — 먼저 위의 TRACK 단계 규칙을 확인하고, 그다음 `animation-performance` 스킬을 쓰세요. 이름 붙이기 어려운 느낌을 진단하려면 제스처를 녹화하고 프레임 단위로 훑어 보세요.

---

이 스킬의 전후 비교 예시와 문서: https://aiforui.dev/skills/gestures
