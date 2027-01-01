# Fix patterns

Copy-pasteable starting points. Adapt to the project's stack, components, and
class names; prefer fixing the shared component over patching instances.

## Accessible name for icon buttons (4.1.2)

```html
<!-- before -->
<button class="icon-btn"><svg aria-hidden="true">…</svg></button>
<!-- after -->
<button class="icon-btn" aria-label="Close dialog">
  <svg aria-hidden="true" focusable="false">…</svg>
</button>
```

## Form labels and errors (1.3.1, 3.3.1, 3.3.2, 4.1.3)

```html
<label for="email">Email address</label>
<input id="email" name="email" type="email" autocomplete="email"
       aria-describedby="email-error" aria-invalid="true">
<p id="email-error" role="alert">Enter a valid email address.</p>
```

Placeholder is not a label. Error text must say what is wrong and how to fix
it, and must not rely on color alone.

## Images (1.1.1)

```html
<img src="team.jpg" alt="Support team in the Poznań office">  <!-- informative -->
<img src="divider.svg" alt="">                                 <!-- decorative -->
<button><img src="cart.svg" alt=""> Cart</button>              <!-- named by text -->
```

Write alt from purpose in context. Unknown purpose: `alt="TODO: …"` and flag
it; never invent a description of an image you have not seen.

## Contrast (1.4.3, 1.4.11)

Compute, don't eyeball. Body text needs 4.5:1, large text (≥24px, or ≥18.66px
bold) and UI components/focus indicators need 3:1. Propose the smallest change
to the existing palette that passes, and mark brand-color changes as a design
decision. Reference points on white: `#767676` = 4.54:1 (passes AA body),
`#777777` = 4.48:1 (fails).

## Keyboard and focus (2.1.1, 2.4.3, 2.4.7)

```css
:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
```

Never `outline: none` without a visible replacement. Clickable `div`/`span`
becomes a real `<button>` or `<a>`; `role="button"` + `tabindex="0"` + key
handlers is the fallback, not the fix. Dialogs: focus moves in on open, is
trapped while open, returns to the trigger on close, `Esc` closes.

## Structure (1.3.1, 2.4.1, 2.4.6, 3.1.1)

```html
<html lang="en">
<body>
  <a class="skip-link" href="#main">Skip to main content</a>
  <header>…</header>
  <nav aria-label="Primary">…</nav>
  <main id="main">…</main>
  <footer>…</footer>
```

One `h1`, headings in order, no skipped levels for styling (style with CSS).

## Link purpose (2.4.4)

```html
<!-- before --> <a href="/pricing">Read more</a>
<!-- after  --> <a href="/pricing">Read more about pricing</a>
<!-- or, when design forbids visible text -->
<a href="/pricing" aria-label="Read more about pricing">Read more</a>
```

## Target size and reflow (2.5.8, 1.4.10)

Interactive targets at least 24×24 CSS px (WCAG 2.2 AA), spacing counts.
Layout must work at 320px width without horizontal scrolling; test with zoom,
not only with a narrow window.

## Motion and timing (2.2.1, 2.3.3)

Auto-playing carousels/video need pause/stop controls. Respect
`prefers-reduced-motion` for non-essential animation. Session timeouts warn
before expiry and allow extension where the criterion requires it.
