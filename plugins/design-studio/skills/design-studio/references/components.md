# Components: forms, validation, toasts and states

Contents: [Make your own](#make-your-own) · [The set](#the-set) · [States](#states) · [Forms and validation](#forms-and-validation) · [Toasts and messages](#toasts-and-messages) · [Dialogs](#dialogs) · [Loading, empty, error](#loading-empty-error) · [Checking them](#checking-them)

## Make your own

A site can have its own colours and type and still feel borrowed, because the moment something
happens (a form error, a saved message, a confirm box) a stock component appears: the library's
default toast, the browser's grey validation bubble, a `window.alert`. These small moments are where
people actually touch the product, so they must look and sound like it.

**Every feedback component is designed for this project.** Use a library for behaviour if you like
(Radix, React Aria, Base UI, Ark, native HTML elements): focus handling, keyboard support and
positioning are hard and already solved. The look, the motion and the words are yours, built from
the semantic tokens. A component left in its library's default styling is a defect, the same as a
default font.

Never ship: `alert()`, `confirm()`, `prompt()`, the browser's native validation bubbles, an unstyled
`<select>` beside styled inputs, or a toast library with its default theme.

## The set

Build these once, in Phase 5 and early Phase 6, before the pages that need them. List them in
`DESIGN.md` with where each lives.

| Component | Must have |
|---|---|
| Button | Primary, secondary, quiet, danger; a loading state that keeps its width |
| Text input, textarea | Label, hint, error, success, prefix or suffix, character count where there is a limit |
| Select, combobox | Styled to match inputs; native `<select>` on touch is fine if styled |
| Checkbox, radio, switch | Drawn in the site's shape language, not browser defaults |
| Toast | One component, four kinds (done, info, warning, failed), optional action |
| Dialog | Confirm and form variants, on native `<dialog>` or a library |
| Tooltip, popover | Same surface, radius and shadow as the dialog, smaller |
| Skeleton | Matches the real layout |
| Empty state | Line of text, an action, optionally a small illustration |
| Error state and 404 | In the site's voice, with a way out |

How each looks should come from the personality (`personality.md`): a field manual logs a line, a
toy pops, a ledger stamps.

## States

Every interactive component is designed in all of these before it is used. A component with only a
default and a hover is unfinished.

`default · hover · focus-visible · active (pressed) · disabled · loading · error · success · selected`

- **Focus** is visible on every theme and never removed. Design it as part of the look: the ring
  can take the accent, or the framing device from the mood board.
- **Disabled** still reads as text (contrast at least 3:1) and says why nearby if it is not obvious.
- **Loading** keeps the control's size and label width; replace the label with a spinner or
  progress mark, never shift the layout.
- **Pressed** gives feedback within 100ms.

## Forms and validation

A form is a conversation. Most forms fail it by shouting too early or saying nothing useful.

**Layout**

- One column. A visible label above every field; a placeholder is never the label.
- Ask only for what is needed now. Mark the optional fields, not the required ones, when most are
  required.
- Say the rules before the mistake: password requirements, formats and limits are shown as a hint
  under the field from the start.
- Right keyboard and autofill: correct `type`, `inputmode` and `autocomplete` on every field. Allow
  paste everywhere, including passwords and codes.

**When to validate**

1. Nothing while the person is still typing in a field for the first time.
2. Check a field when they leave it (blur), if they typed something.
3. Once a field has shown an error, re-check it on every keystroke so the error clears the moment
   it is fixed.
4. Check everything on submit.

Checks that are slow or on the server (is this name taken) run after a short pause in typing, show a
small "checking" state, and never block the other fields.

**How to show an error**

- Under the field, in words, beside an icon: what is wrong and how to fix it. "Enter a date after
  today", not "Invalid input".
- Colour is never the only signal.
- Tie the message to the field with `aria-describedby` and set `aria-invalid`, so it is read aloud.
- On submit with errors: keep everything they typed, move focus to the first field with an error,
  and for long forms show a short summary at the top that links to each one.
- Errors from the server are placed on the field they belong to. Only errors with no field go to a
  message at the top of the form.

**Submitting**

- Leave the submit button enabled. A disabled button with no explanation is a dead end; let them
  press it and show what is missing.
- While sending: the button shows its loading state and cannot be pressed twice.
- On success: say what happened and what comes next, in place, where they are looking. Use the same
  verb as the button ("Send" then "Sent").
- Use `novalidate` on the form and your own messages, but keep the real HTML attributes
  (`required`, `type="email"`, `minlength`), which give the right keyboards and help assistive
  technology.
- Validate again on the server, always. The form's checks are for the person, not for safety.

## Toasts and messages

A toast is for something that happened and needs no decision: saved, copied, sent, undone.

- **One toast component,** built from tokens: the surface, radius, shadow and type of the site. Its
  entrance uses the site's motion values, not the library's bounce.
- **Words:** past tense of the action that caused it, in the site's voice. "Copied", "Changes
  saved", "Invite sent to Dami".
- **Undo beats confirm.** For anything reversible, do it at once and offer "Undo" in the toast
  instead of asking first.
- **Place:** one position for the whole product, away from the main action and the on-screen
  keyboard. Bottom centre on phones, a bottom or top corner on desktop.
- **Time:** about 4 to 6 seconds, longer with an action; pause while hovered or focused. Failures
  that need action stay until dismissed.
- **Stacking:** at most three visible; newer ones push older ones out.
- **Read aloud:** the toast region is `role="status"` (polite). Failures use `role="alert"`.
  The dismiss button is reachable by keyboard.

**Not a toast:**

| Situation | Use instead |
|---|---|
| A form field is wrong | The message under the field |
| The whole page failed to load | An error state in the page |
| Something they must decide | A dialog |
| Something they must read to continue | An inline message at the place it applies |
| A status that stays true (offline, trial ending) | A banner that remains until it changes |

## Dialogs

Use a dialog only when the person must decide before anything else can happen. The title is the
question, the buttons are the answers as verbs ("Delete project", "Keep it"), never "Yes" and "No"
or "OK". The safe choice takes focus first for destructive actions. Escape and a click outside close
it, focus returns to what opened it, and the page behind does not scroll.

## Loading, empty, error

Every place that shows data has four designed states: loading, empty, error and filled.

- **Loading:** a skeleton in the shape of the real content, shown only after about 200ms so fast
  loads do not flicker.
- **Empty:** says what belongs here and offers the action that fills it. "Nothing yet" and "nothing
  matches this filter" are different messages with different actions.
- **Error:** what went wrong, a retry, and a way out. Never a blank area.

These are good places for a small illustration from the system in `visuals.md`.

## Checking them

Before Phase 7 is done, trigger each one for real and screenshot it in every theme: a field error,
a submit with several errors, a successful submit, each kind of toast, a dialog, an empty list, a
failed load, the 404. A feedback component nobody has looked at is where the stock styling hides.
