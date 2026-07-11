# Frontend: distinctive by construction, not by decoration

"AI-generated look" is not a style — it's the absence of decisions. Generic output happens
when defaults are accepted everywhere at once. The fix is structural: make three deliberate
decisions before the first component, then let every detail follow from them.

## The banned-defaults list (what makes UIs read as AI-generated)

Never ship any of these without an explicit reason:

- Purple/blue gradient hero with centered headline + two pill buttons
- Three identical feature cards in a row, each with an emoji or generic line-icon
- Inter/system font for everything, all-default weights
- Unthemed shadcn/Tailwind defaults (default radius, default slate, default shadows)
- Emoji as icons; sparkles ✨ anywhere near the word "AI"
- Lorem ipsum or placeholder-shaped copy ("Empowering your workflow")
- Every section centered; every element the same border-radius; drop shadows on everything
- Dark mode as an afterthought (inverted colors instead of designed tokens)

## Three decisions before the first component

**1. Pick a personality and commit.** One of (or a deliberate hybrid):
- *Editorial* — big serif display type, generous whitespace, rules/hairlines, restrained color
- *Soft-depth* — layered surfaces, large radii, diffuse shadows, muted palette
- *Technical/terminal* — mono accents, dense data, sharp corners, high contrast, visible grid
- *Brutalist* — raw borders, stark type, unapologetic color blocks, hard shadows
- *Luxe* — dark base, one metallic/saturated accent, thin type, slow deliberate motion

The personality decides every later tie-break. Match it to the product's actual audience.

**2. Build tokens first.** All values live in CSS custom properties (or the framework's
token layer) — never inline one-off values:
- **Color:** one dominant hue + a full neutral ramp (10–12 steps) + ONE accent. Define in
  OKLCH so light/dark variants keep perceptual consistency. Dark mode = its own token set
  (surfaces get lighter as they elevate; never pure #000; desaturate accents slightly).
- **Type:** a display face + a text face (or one family, two optical sizes). A real scale
  (1.2–1.333 ratio), tight letter-spacing on large sizes (-0.02em), `font-feature-settings`
  where the face supports it. Body text 16px+, line-height 1.5–1.7, measure 60–75ch.
- **Space:** 4/8px base grid. Section rhythm from the scale, not eyeballed.
- **Radius & shadow:** one small + one large radius, used consistently; shadows from one
  light direction, colored by the surface hue (not pure black alpha).

**3. Define the motion system.** Motion is a system, not per-element improvisation:
- Durations: 120–150ms (micro: hovers, toggles) · 200–300ms (local: dropdowns, accordions)
  · 350–500ms (structural: page/modal transitions). Nothing UI-blocking over 500ms.
- Easing: `cubic-bezier(0.2, 0, 0, 1)` for enter, `cubic-bezier(0.4, 0, 1, 1)` for exit;
  springs (or `linear()` approximations) for playful personalities only.
- Animate `transform` and `opacity` only (compositor-friendly, 60fps). Never `top/left/
  width/height` in hot paths; measure-then-transform (FLIP) for layout-looking moves.
- Entrances: stagger lists 30–50ms/item, small translate (8–16px) + fade, once — not on
  every scroll re-entry.
- **Always** wrap in `@media (prefers-reduced-motion: reduce)` → reduce to opacity-only or
  none. This is non-negotiable and also what separates pro work from template work.

## The details that read as "designed"

Interaction states — every interactive element gets all of these, from the tokens:
- Hover (background/border shift, 120ms), focus-visible (visible ring, offset, accent
  color — never `outline: none` without replacement), active (subtle `scale(0.98)` or
  brightness shift), disabled (reduced opacity + `cursor: not-allowed`).

Toggles and switches:
- Theme toggle: class/attribute strategy (`data-theme` on root), persisted to
  localStorage, read before first paint (inline script) so there's no flash; the control
  itself animates (thumb slides with transform; icon cross-fades or rotates).
- Switches move the thumb with `transform: translateX`, background cross-fades; the whole
  row is the hit target, ≥44px.

States nobody designs but everyone sees:
- Loading: skeletons shaped like real content (not spinners) for content areas; button-level
  spinners for actions; disable-and-label ("Saving…") on submit.
- Empty: illustration or typographic treatment + one clear action. Never a blank region.
- Error: human sentence + retry affordance. Never a raw error string from the API.
- Overflow: long names, 0 items, 10,000 items, offline — decide truncation/wrapping now.

Finishing pass (run before calling any UI done):
- [ ] Real favicon + `<title>` per page + OG/social meta
- [ ] Custom `::selection` color and scrollbar styling where the personality warrants
- [ ] Contrast ≥ 4.5:1 body / 3:1 large text — in BOTH themes
- [ ] Full keyboard walk-through: tab order sane, focus visible, Escape closes overlays
- [ ] Mobile: no horizontal scroll, hit targets ≥ 44px, type ≥ 16px (prevents iOS zoom)
- [ ] Images: explicit dimensions (no layout shift), lazy-loaded below the fold
- [ ] Interactions feel instant: optimistic UI or <100ms feedback on every click

## Judging your own output

Screenshot (or render) the result and ask: "Would this appear in a template gallery?"
If yes, identify which banned-default snuck through and replace it with a decision.
One distinctive, consistently-applied idea beats five decorative ones.
