# Skill: Accessibility

## Minimum Standard

All UI work must meet WCAG 2.1 Level AA. This is not optional — it is a baseline, not a stretch goal.

---

## Semantic HTML

Use the right element for the job. Semantic HTML gives assistive technologies the context they need for free.

```html
<!-- ✅ Good -->
<button type="button">Submit</button>
<nav aria-label="Main navigation">...</nav>
<main>...</main>
<article>...</article>

<!-- ❌ Bad — div soup -->
<div class="button" onclick="submit()">Submit</div>
<div class="nav">...</div>
```

Use landmark elements: `<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`, `<section>`, `<article>`.

---

## Images and Icons

Every meaningful image needs an `alt` attribute describing its content:
```html
<img src="avatar.png" alt="Profile photo of Jane Smith" />
```

Decorative images get an empty alt so screen readers skip them:
```html
<img src="decorative-wave.svg" alt="" role="presentation" />
```

Icon-only buttons need a label:
```html
<button aria-label="Close dialog">✕</button>
```

---

## Keyboard Navigation

Every interactive element must be reachable and operable via keyboard alone:

- Tab order must follow visual reading order
- All interactive elements must have a visible focus indicator — do not set `outline: none` without providing an alternative
- Modals and dialogs must trap focus while open and return focus when closed
- Dropdown menus must be closeable with `Escape`

---

## Colour and Contrast

Minimum contrast ratios (WCAG AA):
- Normal text (< 18pt): **4.5:1**
- Large text (≥ 18pt or bold ≥ 14pt): **3:1**
- UI components and icons: **3:1**

Never convey information using colour alone:
```html
<!-- ❌ Bad — only colour distinguishes error -->
<span style="color: red">Invalid email</span>

<!-- ✅ Good — icon + colour + text -->
<span class="error"><span aria-hidden="true">⚠</span> Invalid email format</span>
```

---

## Forms

Every form input must have a visible, associated label:
```html
<!-- ✅ Good -->
<label for="email">Email address</label>
<input id="email" type="email" name="email" />

<!-- ❌ Bad — placeholder is not a label -->
<input type="email" placeholder="Email address" />
```

Group related fields with `<fieldset>` and `<legend>`.

Mark required fields in the label, not just with a red asterisk:
```html
<label for="name">Full name <span aria-hidden="true">*</span><span class="sr-only">(required)</span></label>
```

Error messages must be associated with the field:
```html
<input aria-describedby="email-error" aria-invalid="true" />
<span id="email-error" role="alert">Please enter a valid email address</span>
```

---

## Testing Accessibility

Before opening a PR:
1. Tab through the entire feature using only keyboard — verify all interactions work
2. Check colour contrast for any new colours introduced
3. Run an automated check if available (axe, Lighthouse, or similar)

Note accessibility decisions in the PR description.
