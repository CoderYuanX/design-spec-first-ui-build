# Product-Grade Liveness Layer

Use this reference when the design source is **static or thin** (a screenshot, a flat mockup, a still HTML export, or a single default-state frame) but the result must feel like a **shipped product**, not a faithful-but-dead template. It supplies the concrete kit the main skill's section 3b refers to.

A faithful reproduction of a static frame reproduces exactly one thing: the resting, happy-path, default-state, motionless frame. Real product screens are the other 90% the frame could not show — states, edge cases, motion, real business content, scroll behavior, depth, and a consistent token system. This reference is the checklist and defaults for filling that gap **honestly**, without pretending the additions came from the source.

This reference does **not** override fidelity. When the source *does* specify a value — a color, a layout, a motion curve, a specific state — reproduce that exactly (main skill sections 3–3b). This kit applies only where the source is **silent**, which for a static frame is almost everything except the visible resting layout.

## The Core Distinction

| Source specifies it | Source is static / silent about it |
|---|---|
| Reproduce exactly. Source wins. | **Underspecified, not "none."** A static frame can't carry states, motion, scroll, or edge cases — its silence is a gap to fill, not an instruction to ship flat. |
| Values are measured facts. | Values are **proposed additions**: labeled `PROPOSED — not in source`, conventional, confirmable. |

The failure this fixes: treating a static frame as if it *specified* "one default state, no motion, happy path only," then shipping exactly that — a screenshot that renders, not a product that runs.

## Disposition: Propose And Apply A Baseline, Don't Stall

The completeness below is **not** optional polish deferred to the end. It is authored into the spec up front, then split by risk.

- **Author a Liveness section** in the spec listing proposed additions as clearly labeled (`PROPOSED — not in source`), with concrete values.
- **Split by risk, gate only the risky half:**
  - **Conventional baseline** — states, micro-interactions, easing, depth, skeleton loading, adaptation, token system. Platform-standard, low-risk. **Apply it as the default and report what you applied.** Do not block coding on it.
  - **Structural / business decisions** — what "add to cart" *does*, where a tap navigates, whether a gallery swipes, which business modules exist (coupons, countdown, live, ranking), real data source/shape. These change component structure and data flow. **Never invent them silently;** ask a focused question or ship the resting UI with a labeled assumption and flag it.
- **Honor a build-it-directly instruction.** If the user said "照着截图做" / "直接实现" / "just build it," apply the conventional baseline and report it — do **not** stall waiting to approve standard states and micro-interactions. Still surface the structural/business questions.
- **`prefers-reduced-motion` and dark-mode fallbacks are mandatory**, not optional.

## The 12 Dimensions (apply as baseline where source is silent)

For each, the baseline is what you apply by default; the *structural* note marks what you must not invent.

### 1. State design — the single biggest gap
A static frame is one state. Real screens need the full set. Enumerate and build every applicable state, don't just wire the default:
`default · loading (skeleton) · loaded · empty · error/network-fail · refreshing · pressed/active · selected · disabled · expanded/collapsed · sold-out/unavailable · pull-to-refresh · load-more/paging`.
Without these a page "is a screenshot." Baseline: build loading, empty, error, pressed, selected, disabled at minimum. Structural: what triggers each and what the empty/error copy + recovery action is.

### 2. Micro-interactions
`button press → scale 0.94–0.97 spring-back · card press → lift/shadow · Tab switch → sliding indicator, not jump · list entrance → staggered fade + translate-y · modal → fade + scale-in with backdrop · toast/snackbar feedback · pull-to-refresh animation · number/price count-up`.
Baseline: apply all of these. See Easing tokens below. Never `linear` for UI motion.

### 3. Real content density
Big-app screens are dense with **business information**, not "title / description / button". Populate plausible, domain-real: `price · original-price/discount · sales count · rating · reviews · coupon · badge/角标 · tag/标签 · stock/库存 · shipping/物流 · shop info · member perks · recommendation reason · countdown`.
Baseline: use realistic domain content and representative imagery with correct aspect ratios — **never Lorem ipsum, never gray boxes, never repeated identical filler.** Structural: the real data source, exact fields, and which business modules are actually in scope.

### 4. Scroll design
Much of the "alive" feeling is scroll behavior: `sticky/吸顶 header · horizontal-scroll category or card rails · waterfall/masonry feed · lazy-load / infinite paging · reveal-on-scroll (曝光) entrance · fixed bottom nav · floating action button that reacts to scroll direction · parallax hero`.
Baseline: sticky header, reveal-on-scroll, lazy-load, fixed bottom nav where the layout implies them. Structural: pagination source, whether rails exist.

### 5. Depth & layering
Flat = background + card + text. Product screens have layers: `background · content · floating (badges, FAB, sticky bars) · overlay/modal · scrim/mask · toast`. Cards are not white blocks — they have `layered shadows (not one flat drop-shadow) · consistent radius · padding · image mask/gradient overlay · floating tags · emphasized price · status corner-badge`.
Baseline: apply layered shadows, radius system, frosted/blur backdrop for floating surfaces, gradient masks over imagery where implied.

### 6. Business atmosphere
Taobao/JD feel like "something is happening": `限时秒杀 flash-sale · 新人/优惠券 coupon layer · 直播中 live badge · 热卖榜 ranking · 猜你喜欢 recommendation feed · activity entry · countdown · 库存紧张 low-stock · 物流状态`.
**Structural — never invent which of these apply.** Propose a labeled shortlist that fits the product type and ask, or implement only those visible in the source. Applying atmosphere modules the user didn't ask for is scope invention, not liveness.

### 7. Detail polish
The tells of a big-app build: `refined type hierarchy (not all one size) · intentional non-uniform spacing rhythm · one consistent icon set · soft layered shadows · one radius scale · color that shifts by state · pressed/hover/active/selected on every control · skeleton loading`.
Baseline: apply all — this is what separates "clean but fake" from "shipped."

### 8. Edge cases
A static frame shows only the happy path. Handle: `slow network · no data · insufficient permission · API failure · weak-network retry · partial/optimistic load · timeout`.
Baseline: skeleton for slow load, error state with retry, empty state. Structural: real failure semantics, permission rules, retry policy.

### 9. Adaptation
`multiple screen sizes · font-scale / dynamic type · safe-area insets (notch/home indicator) · landscape/portrait · dark mode / light mode`.
Baseline: responsive layout, safe-area padding, **dark mode**. Dark mode and reduced-motion are mandatory fallbacks. Structural: whether landscape is supported.

### 10. Performance experience
`skeleton screens · lazy-loading images · caching · partial re-render (not full-page) · 60fps animation (transform/opacity only, avoid layout thrash) · virtualized long lists`.
Baseline: skeletons, lazy images, transform/opacity-only animation, list virtualization for long feeds.

### 11. Design-token system
Don't hand-write each page. Define one system and reference it everywhere: `color · typography scale · spacing scale · radius scale · shadow/elevation scale · motion (easing + duration) tokens · component specs (button, card, tab, modal, badge)`. This is what makes multiple screens look like one product instead of many templates. (Ties into the main skill's tokenization pass, 3a-bis.)

### 12. Motion library & easing (the how)
Choose deliberately per stack (next section), and use named easing/duration tokens (below).

## Choosing The Animation/Motion Approach Per Stack

Name the target stack, enumerate its realistic options, pick one with a one-line trade-off. Do not reflexively default to one library. Reuse any library already in the project first. Prefer framework-native unless a library buys shared-element transitions or timeline orchestration the framework lacks.

| Target stack | Candidate approaches | Typical pick & why |
|---|---|---|
| React / Next.js | Framer Motion (`motion`), React Spring, GSAP, CSS + Web Animations API, Auto-Animate | **Framer Motion** for product UI — variants, `layout`/`layoutId` shared-element, `AnimatePresence` exit, springs. GSAP for complex timelines. |
| Vue / Nuxt | `<Transition>`/`<TransitionGroup>`, VueUse Motion, GSAP, Auto-Animate | VueUse Motion / native `<Transition>`; GSAP for timelines. |
| Svelte | built-in `transition:`/`animate:`/`motion` stores, GSAP | Built-ins first — springs, `flip`, crossfade in-framework. |
| Angular | `@angular/animations`, GSAP | Framework animations for route/state; GSAP for complex. |
| Plain web / HTML / any framework | CSS transitions + `@keyframes`, Web Animations API, GSAP, Motion One, Lottie/dotLottie | CSS + WAAPI for micro-interactions (zero dep); GSAP/Motion One to orchestrate; Lottie for vector loops. |
| iOS — SwiftUI | `withAnimation`, `matchedGeometryEffect`, `.transition`, `PhaseAnimator` | Native spring + `matchedGeometryEffect` for shared-element. See `mobile-native-fidelity.md`. |
| iOS — UIKit | `UIViewPropertyAnimator`, Core Animation | Property animator for interruptible. |
| Android — Compose | `animate*AsState`, `AnimatedVisibility`, `updateTransition`, shared-element | Compose transitions. See `mobile-native-fidelity.md`. |
| Android — Views | `MotionLayout`, `ViewPropertyAnimator` | MotionLayout for choreographed. |
| Flutter | implicit `Animated*`, `AnimationController`+`Tween`, `Hero`, `flutter_animate` | Implicit widgets for state; `Hero` shared-element; `flutter_animate` chained. |
| React Native | Reanimated 3, Moti, Layout Animations, shared-element | Reanimated/Moti — UI-thread springs, layout transitions. |
| Desktop — Qt/QML | `Behavior on`, `PropertyAnimation`, states | See `qml-desktop-fidelity.md`. |
| Desktop — WPF/Avalonia | Storyboards, `Transitions`, composition | Framework storyboards. |

If the target stack is not listed, still enumerate 2–3 idiomatic options and justify the pick.

## Easing & Duration Tokens

Never `linear` for UI motion (only for continuous loops — spinners, shimmer).

```
--ease-standard:    cubic-bezier(0.2, 0, 0, 1)        /* most enter/move — decelerate */
--ease-emphasized:  cubic-bezier(0.3, 0, 0, 1)        /* hero / larger transitions */
--ease-exit:        cubic-bezier(0.4, 0, 1, 1)        /* leaving screen — accelerate */
--spring-bouncy:    cubic-bezier(0.34, 1.56, 0.64, 1) /* overshoot: badges, add-to-cart, tap-back */
--dur-fast: 120ms   /* taps, toggles */
--dur-base: 240ms   /* most transitions */
--dur-slow: 360ms   /* hero / shared-element / route */
```

Prefer real spring physics (Framer `type:"spring"`, SwiftUI/Reanimated springs) for interactive/interruptible motion; the bézier tokens are the CSS/WAAPI fallback. Enter decelerates, exit accelerates, physical things use spring/overshoot; bigger/farther elements get longer durations.

## Restraint

The goal is **克制、高级** (restrained, refined), not flashy. Motion should feel inevitable, not decorative: short durations, few simultaneous animations, consistent tokens, no gratuitous bounce on everything. A page where everything moves is as wrong as one where nothing does. When in doubt, animate fewer things more precisely.

## Record It In The Spec

Extend the template's Motion + Interaction sections with a Liveness block:

```
## Liveness (PROPOSED — additions, not measured from source)
Stack & animation approach: <stack> → <library>, because <one line>
States built (baseline): default, loading/skeleton, empty, error+retry, pressed, selected, disabled, <others>
Micro-interactions (baseline): <tap-back, stagger entrance, tab slide, modal, toast>
Scroll behavior (baseline): <sticky header, reveal-on-scroll, lazy-load, bottom nav>
Depth/detail (baseline): <layered shadows, radius scale, frosted bars, gradient masks>
Real content (baseline): <domain-real fields used; NO Lorem/gray boxes>
Adaptation (baseline): responsive + safe-area + dark mode
Performance (baseline): skeletons, lazy images, transform/opacity-only, virtualization
Token system: color / type / spacing / radius / shadow / motion tokens defined
Structural — NEED CONFIRMATION: <add-to-cart target, nav destinations, which business modules (coupon/countdown/live/ranking), real data source, gallery swipe, landscape>
Reduced-motion + dark-mode fallbacks: <how>
Source-specified motion/state (reproduced, NOT proposed): <any, else "none">
```

Implement the baseline in the motion/interaction layer of the main skill's layered build (section 5, layer 5) plus the state/token passes; gate only the structural items.

## Product-Grade Self-Check (run before claiming a build is not "static")

If more than a few are "no", the build still reads as an AI static page:

1. Loading state? 2. Empty state? 3. Network-error state? 4. Button press feedback? 5. Card press feedback? 6. Tab-switch animation? 7. Scroll: sticky / lazy-load / reveal? 8. Content looks real (not placeholder)? 9. Badges / status tags present? 10. Modal has scrim + transition? 11. Dark / light mode? 12. Multi-screen adaptation + safe area? 13. Skeleton screens? 14. Refresh / retry / paging? 15. Consistent token system across components?

## Ready-Made Product-Grade Prompt (paste into the build request)

```
构建一个真实可交互的产品级页面，不要静态展示页。在忠实还原设计源的基础上补齐：
1. 状态：默认 / 加载(骨架屏) / 空 / 错误+重试 / 按下 / 选中 / 禁用 / 展开;
2. 微交互：按钮 pressed 缩放回弹、卡片点击下沉、Tab 滑动、弹窗淡入缩放、列表 stagger 进入、Toast;
3. 滚动：吸顶导航、懒加载、曝光渐入、固定底部导航;
4. 真实业务数据(价格/销量/优惠券/角标/标签/状态)，不要占位符;
5. 深度：层叠阴影、统一圆角、毛玻璃浮层、图片渐变遮罩;
6. 统一设计 token：颜色/字体/间距/圆角/阴影/动效;
7. 动效克制、高级，不要花哨;
8. 适配移动端、安全区、暗色模式;prefers-reduced-motion 兜底;
9. 性能：骨架屏、懒加载、只用 transform/opacity 动画、长列表虚拟化。
业务模块(优惠券/倒计时/直播/榜单等)和真实数据结构需要我确认，不要臆造。
```

## Anti-Patterns (this reference)

- Treating a static frame as if it specified "one default state, no motion, happy path only," then shipping exactly that.
- Building only the default state — no loading, empty, error, pressed, selected, disabled.
- Gating standard states/micro-interactions behind a blocking question, then stalling when the user said to build it directly.
- Reinventing a thin ad-hoc set of animations/states each time instead of applying this kit.
- Lorem ipsum, gray placeholder boxes, repeated identical filler, or "title / description / button" density.
- Flat single-shadow surfaces, one font size, uniform spacing, no pressed/hover/selected states.
- Shipping `linear` easing, or animating everything at once instead of restrained precise motion.
- Skipping dark mode, safe-area, or `prefers-reduced-motion` fallbacks.
- **Inventing business modules (coupons, countdown, live, ranking) or real data the user never specified** — those are structural, confirm first.
- Inventing structural interactions (what add-to-cart does, where a tap navigates) from a single frame.
- Overriding motion or a state the source *did* specify with these generic defaults.
