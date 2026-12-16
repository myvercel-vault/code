##### Codex AI Sila baca dan buatkan perubahan di repo duitjom/payment.ipay88.com

## 1. Bahagian Code Verification (OTP)

---
**title** : `"OTP input"`
**description** : "`A Base UI OTP field built on` 

`Input's parts: one square box per character of a one-time code, with the whole code submitted under one `name`. Use for verification codes, recovery codes, and short PINs. Not for passwords, card numbers, or phone numbers (use `Input`)."`

[Mintlify_url](https://www.mintlify.design/components/otp-input/)
---

> Index of all pages for agents: [llms.txt](https://www.mintlify.design/llms.txt)

# OTP input

A Base UI OTP field built on Input's parts: one square box per character of a one-time code, with the whole code submitted under one `name`. Use for verification codes, recovery codes, and short PINs. Not for passwords, card numbers, or phone numbers (use `Input`).


# Verification code

*One box per character, split by a separator. Paste and autofill fill every slot at once.*

```sh
import { OTPInput } from "@mintlify/mentha/otp-input";
import { Tooltip } from "@mintlify/mentha/tooltip";

const LabeledExample = () => (
  <OTPInput.Root length={6} name="code">
    <OTPInput.Header>
      <OTPInput.Label>Verification code</OTPInput.Label>
      <Tooltip.Info>Codes expire after 10 minutes</Tooltip.Info>
    </OTPInput.Header>
    <OTPInput.Group size="base">
      <OTPInput.Slot />
      <OTPInput.Slot />
      <OTPInput.Slot />
      <OTPInput.Separator />
      <OTPInput.Slot />
      <OTPInput.Slot />
      <OTPInput.Slot />
    </OTPInput.Group>
    <OTPInput.Description>
      Enter the 6-digit code we emailed you.
    </OTPInput.Description>
  </OTPInput.Root>
);

export default LabeledExample;
```

# Verify and show an error

Verify when the last slot fills. While checking, the field is read-only. Try 123456.

```tsx
"use client";

import { Button } from "@mintlify/mentha/button";
import { OTPInput } from "@mintlify/mentha/otp-input";
import { useEffect, useRef, useState } from "react";

const CODE = "123456";
const VERIFY_DELAY = 800;

type Status = "idle" | "verifying" | "accepted" | "rejected";

const VerifyExample = () => {
  const [value, setValue] = useState("");
  const [status, setStatus] = useState<Status>("idle");
  const root = useRef<HTMLFieldSetElement>(null);
  const timer = useRef<ReturnType<typeof setTimeout>>(null);

  useEffect(
    () => () => {
      if (timer.current !== null) {
        clearTimeout(timer.current);
      }
    },
    []
  );

  const verify = (code: string) => {
    setStatus("verifying");
    timer.current = setTimeout(() => {
      if (code === CODE) {
        setStatus("accepted");
        return;
      }
      setStatus("rejected");
      setValue("");
      root.current?.querySelector("input")?.focus();
    }, VERIFY_DELAY);
  };

  return (
    <form
      className="flex w-fit flex-col gap-3"
      onSubmit={(event) => {
        event.preventDefault();
        verify(value);
      }}
    >
      <OTPInput.Root
        invalid={status === "rejected"}
        length={6}
        name="code"
        onValueChange={(next) => {
          setValue(next);
          if (status === "rejected") {
            setStatus("idle");
          }
        }}
        onValueComplete={verify}
        readOnly={status === "verifying" || status === "accepted"}
        ref={root}
        value={value}
      >
        <OTPInput.Header>
          <OTPInput.Label>Verification code</OTPInput.Label>
        </OTPInput.Header>
        <OTPInput.Group size="base">
          <OTPInput.Slot />
          <OTPInput.Slot />
          <OTPInput.Slot />
          <OTPInput.Separator />
          <OTPInput.Slot />
          <OTPInput.Slot />
          <OTPInput.Slot />
        </OTPInput.Group>
        <OTPInput.Description>
          {status === "accepted"
            ? "Code accepted."
            : "Enter the code we emailed you."}
        </OTPInput.Description>
        {status === "rejected" ? (
          <OTPInput.Error match>That code is wrong. Try again.</OTPInput.Error>
        ) : null}
      </OTPInput.Root>
      <Button
        disabled={value.length < 6}
        loading={status === "verifying"}
        size="base"
        type="submit"
        variant="primary"
      >
        Verify
      </Button>
    </form>
  );
};

export default VerifyExample;
```

### Recovery code

*Letters and digits, uppercased as you type, in the small size.*

```sh
"use client";

import { OTPInput } from "@mintlify/mentha/otp-input";

const RecoveryExample = () => (
  <OTPInput.Root
    length={8}
    name="recovery-code"
    normalizeValue={(value) => value.toUpperCase()}
    validationType="alphanumeric"
  >
    <OTPInput.Header>
      <OTPInput.Label>Recovery code</OTPInput.Label>
    </OTPInput.Header>
    <OTPInput.Group size="small">
      <OTPInput.Slot />
      <OTPInput.Slot />
      <OTPInput.Slot />
      <OTPInput.Slot />
      <OTPInput.Separator />
      <OTPInput.Slot />
      <OTPInput.Slot />
      <OTPInput.Slot />
      <OTPInput.Slot />
    </OTPInput.Group>
    <OTPInput.Description>
      Use a code from your saved recovery file.
    </OTPInput.Description>
  </OTPInput.Root>
);

export default RecoveryExample;
```

# Masked PIN

`mask` hides the characters. Use it only for a PIN the user chose.`

```tsx
import { OTPInput } from "@mintlify/mentha/otp-input";

const PinExample = () => (
  <OTPInput.Root length={4} mask name="pin">
    <OTPInput.Header>
      <OTPInput.Label>Preview PIN</OTPInput.Label>
    </OTPInput.Header>
    <OTPInput.Group size="base">
      <OTPInput.Slot />
      <OTPInput.Slot />
      <OTPInput.Slot />
      <OTPInput.Slot />
    </OTPInput.Group>
    <OTPInput.Description>
      Visitors enter it to open password-protected previews.
    </OTPInput.Description>
  </OTPInput.Root>
);

export default PinExample;
```

# Lint contract

- `Each part checks its className with `mentha/no-restyle`. A part with no accepted classes takes no className.`

| Part | className accepts | Guidance |
| --- | --- | --- |
| `OTPInput.Root` | `placement`, `width` | OTPInput.Root owns the field's layout; className is for width and placement (w-fit, col-span-*, self-center). |
| `OTPInput.Description` | nothing | OTPInput.Description owns its type, color and icon; it takes no className. |
| `OTPInput.Error` | nothing | OTPInput.Error owns its type, color and icon; it takes no className. |
| `OTPInput.Header` | `justify-between` | OTPInput.Header is the label row; className is only for justify-between when a trailing link sits next to the label. |
| `OTPInput.Label` | `sr-only` | OTPInput.Label owns its type and color; className is only for sr-only when the label must be visually hidden. |
| `OTPInput.Optional` | nothing | OTPInput.Optional owns its type and color; it takes no className. |
| `OTPInput.Group` | nothing | OTPInput.Group lays the slots out left to right with a 6px gap on phones and 8px from sm up, in every direction; pass size and surface, and put width or placement on OTPInput.Root. |
| `OTPInput.Separator` | nothing | OTPInput.Separator is a decorative dash between slot groups; it takes no className. |
| `OTPInput.Slot` | nothing | OTPInput.Slot is a fixed square that takes its size from OTPInput.Group and its rings from the field state; it takes no className. |

# Import

```bash
import { OTPInput } from "@mintlify/mentha/otp-input";
import type {
  OTPInputRootProps,
  OTPInputSlotProps,
} from "@mintlify/mentha/otp-input";
import { Tooltip } from "@mintlify/mentha/tooltip";
```

 *CSS: an app on `@mintlify/mentha/tailwind.css` needs nothing more; without Tailwind, import `core.css` and `otp-input.css` (see `setup.md`*

# Anatomy

```tsx
<OTPInput.Root length={6} name="code">
  <OTPInput.Header>
    <OTPInput.Label>Verification code</OTPInput.Label>
    <Tooltip.Info>Codes expire after 10 minutes</Tooltip.Info>
  </OTPInput.Header>
  <OTPInput.Group size="base">
    <OTPInput.Slot />
    <OTPInput.Slot />
    <OTPInput.Slot />
    <OTPInput.Separator />
    <OTPInput.Slot />
    <OTPInput.Slot />
    <OTPInput.Slot />
  </OTPInput.Group>
  <OTPInput.Description>
    Enter the 6-digit code we emailed you.
  </OTPInput.Description>
</OTPInput.Root>
```

`Root > [Header > Label > [Optional], [Tooltip.Info]] + Group > (Slot × length + [Separator]) + [Description] + [Error]`. `Header`, `Label`, `Optional`, `Description`, and `Error` behave like the Input parts but are built for OTPInput, so their hooks use the `otp-input-` block.

# Props

| Part  | Prop                                          | Values (default)                                                 | Note                                                                                                     |
| ----- | --------------------------------------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Root  | `length`                                      | number **required**                                              | Must equal the number of `Slot`s.                                                                        |
| Root  | `name`                                        | string                                                           | The hidden input that carries the whole code.                                                            |
| Root  | `value`, `defaultValue`, `onValueChange`      | string                                                           | The whole code, not one slot.                                                                            |
| Root  | `onValueComplete`                             | `(value, eventDetails) => void`                                  | Fires once when the last slot fills, by typing, paste, or autofill.                                      |
| Root  | `autoSubmit`                                  | boolean (`false`)                                                | Submits the owning form on completion.                                                                   |
| Root  | `validationType`                              | `"numeric" \| "alpha" \| "alphanumeric" \| "none"` (`"numeric"`) | Rejected characters are dropped; `inputMode` follows it.                                                 |
| Root  | `normalizeValue`                              | `(value) => string`                                              | For example, uppercase a recovery code.                                                                  |
| Root  | `mask`                                        | boolean (`false`)                                                | Dots instead of characters. Only for a PIN the user chose; a code from email or SMS has to be read back. |
| Root  | `disabled`, `readOnly`, `required`, `invalid` | boolean                                                          | As on `Input.Root`.                                                                                      |
| Root  | `validate`, `validationMode`                  | Base UI                                                          | As on `Input.Root`.                                                                                      |
| Group | `size`                                        | `"base" \| "small"` **required**                                 | Boxes are 32px or 28px.                                                                                  |
| Group | `surface`                                     | `1 \| 2` (`1`)                                                   |                                                                                                          |
| Slot  | `aria-label`                                  | string (`"Character N of M"`)                                    | Ignored on the first slot, which takes the field label. Pass it to translate.                            |

# Accessibility

Only one slot is in the tab order; clicking any slot focuses the first empty one. Beyond the usual arrows and Backspace, <kbd>⌘Backspace</kbd> clears the whole code, and <kbd>Home</kbd>/<kbd>End</kbd>/<kbd>↑</kbd>/<kbd>↓</kbd> jump to the first slot or the first empty one.

# className

Width and placement go on `Root`. `Group` always lays slots out left to right, even on RTL pages, because codes read that way.

# Styling hooks

Hooks follow `otp-input-<part>` (`otp-input` on Root), plus `-description-icon`, `-description-text`, `-error-icon`, `-error-text`. The separator's icon has no hook; use `[data-component-item="otp-input-separator"] > svg`. Root and every Slot carry `data-disabled`, `data-readonly`, `data-complete`, `data-invalid`, `data-focused`, and `data-filled`. On a Slot, `data-filled` is per slot but `data-focused` is on every slot while any has focus, so style the focused slot with `:focus-visible`. Group and Separator have no field state; style them through Root.

# Gotchas

* Render exactly `length` slots; Base UI warns otherwise.
* Paste or autofill into any slot fills the rest and drops spaces and dashes. Keep paste working: users paste codes from email and password managers.
* The first slot gets `autoComplete="one-time-code"`, the others password-manager ignore attributes. Do not override `autoComplete`, `maxLength`, `tabIndex`, or the slots' focus and key handlers.
* After a wrong code, clear `value` and focus the first slot yourself (`root.querySelector("input")?.focus()` on a `ref` to Root, an `HTMLFieldSetElement`); Base UI 1.9 keeps focus on the old slot.
* Render `<OTPInput.Error match>` only while `invalid` is set: a bare `match` always shows.
* There is no loading state. While verifying, set `readOnly` (not `disabled`, so focus stays) and put `loading` on the submit `Button`.
* Slots shrink to 24px wide when the row runs out of room, so eight slots and a separator fit a 320px screen.
* Form reset does not clear the slots; reset `value` yourself.
* iPhone Safari zooms into the 14px slots on focus; `IosInputZoomScript` from `@mintlify/mentha/input` is opt-in (see `setup.md`).

# Patterns

Verify on completion, with the loading state on the submit button:

```tsx
"use client";

<form className="flex w-fit flex-col gap-3" onSubmit={submit}>
  <OTPInput.Root
    invalid={status === "rejected"}
    length={6}
    onValueChange={setValue}
    onValueComplete={verify}
    readOnly={status === "verifying"}
    value={value}
  >
    …
    {status === "rejected" && (
      <OTPInput.Error match>
        That code is wrong. Check the latest email and try again.
      </OTPInput.Error>
    )}
  </OTPInput.Root>
  <Button
    loading={status === "verifying"}
    size="base"
    type="submit"
    variant="primary"
  >
    Verify
  </Button>
</form>;
```

Previous: [Number input](https://www.mintlify.design/components/number-input.md)
Next: [Pagination](https://www.mintlify.design/components/pagination.md)

# 2. POPOVER

---
*title: "Popover"
description: "Anchored, non-modal panel for mixed content (fields, switches, buttons) that points at the control that opened it. Use for a small panel of controls that keep their own semantics. Not for a list of commands (use `Menu`), a centered decision (use `Dialog` or `AlertDialog`), a full-height panel (use `Drawer`), or hover-only text (use `Tooltip`)."
url: https://www.mintlify.design/components/popover*
---

> Index of all pages for agents: [llms.txt](https://www.mintlify.design/llms.txt)

# Popover

*Anchored, non-modal panel for mixed content (fields, switches, buttons) that points at the control that opened it. Use for a small panel of controls that keep their own semantics. Not for a list of commands (use `Menu`), a centered decision (use `Dialog` or `AlertDialog`), a full-height panel (use `Drawer`), or hover-only text (use `Tooltip`).*

## Examples

### Form

A small form anchored to its trigger. Fields take `surface={2}` inside the popup.

```bash
import { Button } from "@mintlify/mentha/button";
import { Input } from "@mintlify/mentha/input";
import { Popover } from "@mintlify/mentha/popover";

const RenameExample = () => (
  <Popover.Root>
    <Popover.Trigger
      render={
        <Button size="base" variant="secondary">
          Rename page
        </Button>
      }
    />
    <Popover.Portal>
      <Popover.Positioner align="start">
        <Popover.Popup className="w-80">
          <Popover.Header>
            <Popover.Title>Rename page</Popover.Title>
            <Popover.Description>
              The slug updates with the title.
            </Popover.Description>
          </Popover.Header>
          <Input.Root name="title">
            <Input.Header>
              <Input.Label>Title</Input.Label>
            </Input.Header>
            <Input.Group size="base" surface={2}>
              <Input.Control defaultValue="Getting started" />
            </Input.Group>
          </Input.Root>
          <Popover.Footer>
            <Popover.Close
              render={
                <Button size="small" variant="secondary">
                  Cancel
                </Button>
              }
            />
            <Popover.Close
              render={
                <Button size="small" variant="primary">
                  Save
                </Button>
              }
            />
          </Popover.Footer>
        </Popover.Popup>
      </Popover.Positioner>
    </Popover.Portal>
  </Popover.Root>
);

export default RenameExample;
```

### Settings

A popup of switches that apply right away, so it needs no footer.

```tsx
import { Button } from "@mintlify/mentha/button";
import { Popover } from "@mintlify/mentha/popover";
import { Switch } from "@mintlify/mentha/switch";

const SettingsExample = () => (
  <Popover.Root>
    <Popover.Trigger
      render={
        <Button size="base" variant="secondary">
          Page settings
        </Button>
      }
    />
    <Popover.Portal>
      <Popover.Positioner align="start">
        <Popover.Popup className="w-72">
          <Popover.Header>
            <Popover.Title>Page settings</Popover.Title>
          </Popover.Header>
          <Switch.Field side="end">
            <Switch.Root defaultChecked size="small">
              <Switch.Thumb />
            </Switch.Root>
            <Switch.Content>
              <Switch.Header>
                <Switch.Label>Show in navigation</Switch.Label>
              </Switch.Header>
            </Switch.Content>
          </Switch.Field>
          <Switch.Field side="end">
            <Switch.Root size="small">
              <Switch.Thumb />
            </Switch.Root>
            <Switch.Content>
              <Switch.Header>
                <Switch.Label>Hide from search</Switch.Label>
              </Switch.Header>
            </Switch.Content>
          </Switch.Field>
        </Popover.Popup>
      </Popover.Positioner>
    </Popover.Portal>
  </Popover.Root>
);

export default SettingsExample;
```

# Without a title

`A popup without a `Popover.Title` needs an `aria-label`. This one opens toward the inline end of an icon button.`

```sh
import { Button } from "@mintlify/mentha/button";
import { Popover } from "@mintlify/mentha/popover";

type IconProps = { children: React.ReactNode; className?: string };

const Icon = ({ children, className }: IconProps) => (
  <svg
    aria-hidden="true"
    className={className}
    fill="none"
    height="16"
    stroke="currentColor"
    strokeLinecap="round"
    strokeLinejoin="round"
    strokeWidth="1.5"
    viewBox="0 0 16 16"
    width="16"
  >
    {children}
  </svg>
);

const Info = () => (
  <Icon>
    <path
      clipRule="evenodd"
      d="M8 1.33C4.32 1.33 1.33 4.32 1.33 8C1.33 11.68 4.32 14.67 8 14.67C11.68 14.67 14.67 11.68 14.67 8C14.67 4.32 11.68 1.33 8 1.33ZM6.67 7.33C6.67 7.06 6.89 6.83 7.17 6.83H8C8.28 6.83 8.5 7.06 8.5 7.33L8.5 10.83C8.5 11.11 8.28 11.33 8 11.33C7.72 11.33 7.5 11.11 7.5 10.83L7.5 7.83H7.17C6.89 7.83 6.67 7.61 6.67 7.33ZM8 4.83C7.72 4.83 7.5 5.06 7.5 5.33C7.5 5.61 7.72 5.83 8 5.83C8.28 5.83 8.5 5.61 8.5 5.33C8.5 5.06 8.28 4.83 8 4.83Z"
      fill="currentColor"
      fillRule="evenodd"
      stroke="none"
    />
  </Icon>
);

const StatusExample = () => (
  <Popover.Root>
    <Popover.Trigger
      render={
        <Button
          aria-label="Site status"
          iconLeft={<Info />}
          shape="square"
          size="base"
          variant="secondary"
        />
      }
    />
    <Popover.Portal>
      <Popover.Positioner side="inline-end">
        <Popover.Popup aria-label="Site status" className="w-64">
          <Popover.Description>
            Last deployed 4 minutes ago from main.
          </Popover.Description>
        </Popover.Popup>
      </Popover.Positioner>
    </Popover.Portal>
  </Popover.Root>
);

export default StatusExample;
```

# Lint contract

'Each part checks its className with `mentha/no-restyle`. A part with no accepted classes takes no className.'

| Part | className accepts | Guidance |
| --- | --- | --- |
| `Popover.Root` | nothing | Popover.Root renders nothing of its own; it takes no className. |
| `Popover.Backdrop` | `z-*` | Popover.Backdrop owns its color and fade; className is only z-* when your app stacks above z-50. |
| `Popover.Close` | nothing | Popover.Close has no visual DOM: render a Button (`render={<Button size=… variant=…>}`) and style that. |
| `Popover.Description` | `text-pretty`, `text-balance` | Popover.Description owns its type and color; className is only for text flow (text-pretty, text-balance). |
| `Popover.Footer` | `items-*`, `justify-*`, `flex-row`, `flex-col`, `flex-wrap`, `gap-*` | Popover.Header and Footer own their gap; className is for the layout inside (justify-between, items-center, flex-row). |
| `Popover.Header` | `items-*`, `justify-*`, `flex-row`, `gap-*` | Popover.Header and Footer own their gap; className is for the layout inside (justify-between, items-center, flex-row). |
| `Popover.Popup` | `w-*`, `min-w-*`, `max-w-*` | Popover.Popup owns its surface, padding, radius, shadow, max-height and motion; className is only for width (w-72, w-80, min-w-*, max-w-*). A flush picker without padding is a design-system gap. |
| `Popover.Portal` | nothing | Popover.Portal renders nothing of its own; it takes no className. |
| `Popover.Positioner` | `z-*` | Popover.Positioner is z-50; className is only z-* when your app stacks something above 50. |
| `Popover.Title` | `sr-only`, `text-pretty`, `text-balance` | Popover.Title owns its type and color; className is only sr-only (name without a visible title) or text flow (text-pretty, text-balance). |
| `Popover.Trigger` | `placement` | Popover.Trigger is an unstyled slot: className is for placement (ms-auto); the look goes on the rendered Button. |
| `Popover.Viewport` | nothing | Popover.Viewport is the unstyled content-transition wrapper; it takes no className. |

## Import

```tsx
import { Button } from "@mintlify/mentha/button";
import { Input } from "@mintlify/mentha/input";
import { Popover } from "@mintlify/mentha/popover";
```

### CSS: an app on `@mintlify/mentha/tailwind.css` needs nothing more; without Tailwind, import `core.css` and `popover.css` (see `setup.md`).

# Anatomy

```tsx
<Popover.Root>
  <Popover.Trigger
    render={
      <Button size="base" variant="secondary">
        Rename page
      </Button>
    }
  />
  <Popover.Portal>
    <Popover.Positioner align="start">
      <Popover.Popup className="w-80">
        <Popover.Header>
          <Popover.Title>Rename page</Popover.Title>
          <Popover.Description>
            The slug updates with the title.
          </Popover.Description>
        </Popover.Header>
        <Input.Root name="title">
          <Input.Header>
            <Input.Label>Title</Input.Label>
          </Input.Header>
          <Input.Group size="base" surface={2}>
            <Input.Control defaultValue="Getting started" />
          </Input.Group>
        </Input.Root>
        <Popover.Footer>
          <Popover.Close
            render={
              <Button size="small" variant="secondary">
                Cancel
              </Button>
            }
          />
          <Popover.Close
            render={
              <Button size="small" variant="primary">
                Save
              </Button>
            }
          />
        </Popover.Footer>
      </Popover.Popup>
    </Popover.Positioner>
  </Popover.Portal>
</Popover.Root>
```

##### `Root > Trigger + Portal > [Backdrop] + Positioner > Popup > [Header > Title, Description] + content + [Footer > Close]`. `Viewport` (Base UI content transitions) is optional and unstyled. There is no `Arrow` part.

# Props

| Part           | Prop                         | Values (default)                                                                        | Note                                                                                                                                                                         |
| -------------- | ---------------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Root           | `open`, `defaultOpen`        | `boolean` (`false`)                                                                     |                                                                                                                                                                              |
| Root           | `onOpenChange`               | `(open, eventDetails) => void`                                                          |                                                                                                                                                                              |
| Root           | `modal`                      | `boolean \| "trap-focus"` (`false`)                                                     | `true` blocks outside interaction; add `<Popover.Backdrop />` first inside `Portal`. `"trap-focus"` traps focus without blocking outside pointer events.                     |
| Trigger, Close | `render`                     | `ReactElement \| function` **required**                                                 | Required in practice, not by type: a `<Button size="…" variant="…" />`.                                                                                                      |
| Trigger        | `nativeButton`               | `boolean` (`true`)                                                                      | Set `false` only when `render` is not a `<button>`.                                                                                                                          |
| Trigger        | `openOnHover`                | `boolean` (`false`)                                                                     | Adds hover to click and tap. Only for a read-only preview such as a profile card; a popover with fields or actions opens on click only, and plain text belongs in a Tooltip. |
| Trigger        | `delay`, `closeDelay`        | `number` (`300`)                                                                        | In milliseconds, with `openOnHover` only. `closeDelay` defaults to `0`.                                                                                                      |
| Positioner     | `side`                       | `"top" \| "bottom" \| "left" \| "right" \| "inline-start" \| "inline-end"` (`"bottom"`) | Prefer `inline-*` for RTL.                                                                                                                                                   |
| Positioner     | `align`                      | `"start" \| "center" \| "end"` (`"center"`)                                             |                                                                                                                                                                              |
| Positioner     | `sideOffset`                 | `number` (`6`)                                                                          | Base UI: `0`.                                                                                                                                                                |
| Positioner     | `anchor`                     | `Element \| VirtualElement \| RefObject<Element \| null> \| function \| null`           | Anchors the popup somewhere other than the trigger.                                                                                                                          |
| Popup          | `aria-label`                 | `string`                                                                                | Required when there is no `Title`.                                                                                                                                           |
| Popup          | `initialFocus`, `finalFocus` | `boolean \| RefObject<HTMLElement \| null> \| function`                                 | Defaults: the first tabbable element (the popup itself on touch), then the trigger on close. Override `finalFocus` only when the trigger is gone.                            |

No `variant`, `size`, `color`, or `surface` props anywhere: the popup is always surface 1 with a single 12px inset.

## Accessibility

`Popup` is a non-modal `dialog`: give it a `Title` or an `aria-label`. Focus is not trapped.

## className

Popover sets no width, so the popup shrink-wraps its content until you give it `w-*`. `Popover.Close` and `Popover.Viewport` take no `className`; style `Popover.Close` through the rendered `Button`. Popover has no padding-free variant for flush pickers.

## Styling hooks

Hooks follow `popover-<part-kebab>`. Trigger and Close keep `button` when you pass `render`; target the trigger through `data-popup-open`. The viewport gets `data-activation-direction` and `data-transitioning`. These parts portal into `document.body`, so select them globally, not under the trigger.

## Gotchas

* Children add no inset of their own: the popup pads once (12px) and spaces blocks 12px apart (`gap-3`).
* Long content scrolls inside the popup (capped by `--available-height` and `--available-width`); do not set `overflow` or `max-h`.
* No mobile fallback: the popup stays anchored on every viewport, unlike Menu and Drawer.
* Inside a Dialog or Drawer, the popover opens above the overlay with no Backdrop, `z-*`, or `container`.
* Multiple or detached triggers use Base UI's `createHandle()` and `handle` props. Mentha's `Popover` does not re-export it: import it from `@base-ui/react/popover` and add that dependency yourself.

## Patterns

**Controlled** (file is `"use client"`): `<Popover.Root open={open} onOpenChange={setOpen}>…</Popover.Root>`.

**Modal with backdrop**

```tsx
<Popover.Root modal>
  <Popover.Trigger
    render={
      <Button size="base" variant="secondary">
        Confirm domain
      </Button>
    }
  />
  <Popover.Portal>
    <Popover.Backdrop />
    <Popover.Positioner align="start">
      <Popover.Popup className="w-72">…</Popover.Popup>
    </Popover.Positioner>
  </Popover.Portal>
</Popover.Root>
```

**Placement without a Title**

```tsx
<Popover.Positioner side="inline-end">
  <Popover.Popup aria-label="Site status">
    <Popover.Description>Serving from docs.acme.com.</Popover.Description>
  </Popover.Popup>
</Popover.Positioner>
```

### Previous: [Pagination](https://www.mintlify.design/components/pagination.md)
Next: [Prompt](https://www.mintlify.design/components/prompt.md)

# 3. Quote 

## Gantikan kepada "Testimonial-Customer Card"

---
title: "Quote"
description: "A quotation with an optional attribution, drawn as a rule, a card, or a plain block with a quote mark. Use for testimonials and quoted passages. Not for callouts or notes (use `Alert`)."
url: https://www.mintlify.design/components/quote
---

> Index of all pages for agents: [llms.txt](https://www.mintlify.design/llms.txt)

# Quote

A quotation with an optional attribution, drawn as a rule, a card, or a plain block with a quote mark.
Use for testimonials and quoted passages. Not for callouts or notes (use `Alert`).

## Examples

### Rule

The default look: a line on the start side and a plain text attribution.

```tsx
import { Quote } from "@mintlify/mentha/quote";

const RuleExample = () => (
  <Quote.Root className="w-full max-w-120">
    <Quote.Text>Write the docs you wish you had on day one.</Quote.Text>
    <Quote.Attribution>Maya Chen, Acme</Quote.Attribution>
  </Quote.Root>
);

export default RuleExample;
```

### Card with an avatar

A testimonial on a sunken card. A 24px avatar sits in the attribution line.

```tsx
import { Avatar } from "@mintlify/mentha/avatar";
import { Quote } from "@mintlify/mentha/quote";

const AVATAR =
  "https://images.unsplash.com/photo-1514888286974-6c03e2ca1dba?w=128&h=128&fit=crop&dpr=2&q=80";

const CardWithAvatarExample = () => (
  <Quote.Root className="w-full max-w-120" variant="card">
    <Quote.Text>Our docs are the first thing customers mention.</Quote.Text>
    <Quote.Attribution>
      <Avatar.Root aria-hidden="true" size={24}>
        <Avatar.Image src={AVATAR} />
        <Avatar.Fallback>Maya Chen</Avatar.Fallback>
      </Avatar.Root>
      Maya Chen
    </Quote.Attribution>
  </Quote.Root>
);

export default CardWithAvatarExample;
```

### Plain with a quote mark

No box, and a quote mark icon above the text. The card and plain looks add quotation marks in the page language.

```tsx
import { Quote } from "@mintlify/mentha/quote";

const QuoteMark = () => (
  <svg
    aria-hidden="true"
    fill="none"
    height="20"
    viewBox="0 0 20 20"
    width="20"
  >
    <path
      d="M14.59 15.83C16.64 15.83 18.33 14.21 18.33 12.17C18.33 10.13 16.64 8.51 14.59 8.51C13.81 8.51 13.08 8.74 12.48 9.15C12.65 8.7 12.86 8.31 13.12 7.95C13.85 6.95 14.93 6.19 16.27 5.32C16.56 5.13 16.64 4.74 16.45 4.45C16.26 4.16 15.88 4.08 15.59 4.27C14.26 5.13 12.99 6 12.11 7.22C11.21 8.46 10.74 10.02 10.85 12.19C10.86 14.22 12.55 15.83 14.59 15.83Z"
      fill="currentColor"
    />
    <path
      d="M5.43 15.83C7.48 15.83 9.17 14.21 9.17 12.17C9.17 10.13 7.48 8.51 5.43 8.51C4.64 8.51 3.91 8.74 3.31 9.15C3.48 8.7 3.7 8.31 3.96 7.95C4.69 6.95 5.76 6.19 7.1 5.32C7.39 5.13 7.47 4.74 7.29 4.45C7.1 4.16 6.71 4.08 6.42 4.27C5.09 5.13 3.83 6 2.94 7.22C2.04 8.46 1.57 10.02 1.68 12.19C1.69 14.22 3.38 15.83 5.43 15.83Z"
      fill="currentColor"
    />
  </svg>
);

const PlainWithMarkExample = () => (
  <Quote.Root className="w-full max-w-120" variant="plain">
    <Quote.Mark>
      <QuoteMark />
    </Quote.Mark>
    <Quote.Text>Ship the smallest thing that answers the question.</Quote.Text>
    <Quote.Attribution>Maya Chen, Acme</Quote.Attribution>
  </Quote.Root>
);

export default PlainWithMarkExample;
```

### Several paragraphs

Pass paragraphs as children for a longer passage, and the source URL in `cite`.

```tsx
import { Quote } from "@mintlify/mentha/quote";

const ParagraphsExample = () => (
  <Quote.Root className="w-full max-w-120" variant="card">
    <Quote.Text cite="https://mintlify.com/blog/docs-as-product">
      <p>Treat your docs as a product.</p>
      <p>Measure who reads them and where they stop.</p>
    </Quote.Text>
    <Quote.Attribution>
      <cite>Docs as a product</cite>, Mintlify blog
    </Quote.Attribution>
  </Quote.Root>
);

export default ParagraphsExample;
```

## Lint contract

Each part checks its className with `mentha/no-restyle`. A part with no accepted classes takes no className.

| Part | className accepts | Guidance |
| --- | --- | --- |
| `Quote.Root` | `*` | Quote.Root is your layout box: width, margins, placement. |
| `Quote.Attribution` | nothing | Quote.Attribution sets the attribution color, size and the gap to an avatar; pass the avatar and text as children. |
| `Quote.Mark` | nothing | Quote.Mark sizes and colors the quote icon you pass as its child; it takes no className. |
| `Quote.Text` | nothing | Quote.Text sets the quote color and type; pass the words, or paragraphs, as children. |

## Import

```tsx
import { Quote } from "@mintlify/mentha/quote";
import type { QuoteRootProps, QuoteVariant } from "@mintlify/mentha/quote";
```

RSC-safe: a Server Component with no client code. Styles come from your Mentha CSS entry (`setup.md`); only an app without Tailwind adds `@mintlify/mentha/quote.css`.

## Anatomy

```tsx
<Quote.Root variant="card">
  <Quote.Text>Our docs went from an afterthought to the thing customers bring up on sales calls.</Quote.Text>
  <Quote.Attribution>
    <Avatar.Root aria-hidden="true" size={24}>
      <Avatar.Image src={photo} />
      <Avatar.Fallback>Maya Chen</Avatar.Fallback>
    </Avatar.Root>
    Maya Chen
  </Quote.Attribution>
</Quote.Root>

<Quote.Root variant="plain">
  <Quote.Mark><QuoteMarkIcon /></Quote.Mark>
  <Quote.Text>Ship the smallest thing that answers the question.</Quote.Text>
  <Quote.Attribution>Maya Chen, Developer Relations, Acme</Quote.Attribution>
</Quote.Root>
```

`Root (figure) > [Mark] + Text (blockquote) + [Attribution (figcaption)]`.

## Props

| Part | Prop       | Values (default)                         | Note                                                                                                |
| ---- | ---------- | ---------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Root | `variant`  | `"rule" \| "card" \| "plain"` (`"rule"`) | `"rule"` draws a 2px line on the start side, `"card"` a sunken surface, and `"plain"` padding only. |
| Root | `lang`     | `string`                                 | A BCP 47 tag. Picks the quotation marks that `"card"` and `"plain"` add.                            |
| Text | `cite`     | `string`                                 | URL of the quotation source, set on the `<blockquote>`.                                             |
| Mark | `children` | `ReactNode`                              | An icon. Mentha sizes it to 20px and colors it `icon-main-weak`.                                    |

## Accessibility

`Mark` is `aria-hidden`; screen readers announce the quote from `Text`, a `<blockquote>`.

## className

`Root` takes any class except `bg-*`, `border-*`, `gap-*`, padding, `rounded-*`, or `text-*`. Unlike Frame and List, Quote does not reset prose styles itself: inside a Tailwind CSS Typography `.prose` container, pass `className="not-prose"` to `Root`; otherwise prose adds italics, a border, and its own quote marks. Inside `.folium`, pass nothing: Folium skips Quote's parts, and `Text` and `Attribution` take the surrounding size and leading, including `--folium-size`. Their colors stay. Elsewhere they are `text-15-regular`.

## Gotchas

* `card` and `plain` add quotation marks in CSS from the page language (`quotes: auto`), so don't type them into the text; `rule` adds none. Keep `Text` a direct child of `Root`, because the marks follow the variant through that parent.
* For several paragraphs, pass `<p>` children: the marks wrap the first and last, with 8px between paragraphs.
* `Attribution` is inline text. A direct `<img>`, `<svg>`, or `Avatar` child gets 10px after it, so `<cite>`, links and punctuation stay in the line. Use a 24px avatar to match the line height.
* Long URLs and words wrap anywhere instead of overflowing.

Previous: [Prompt](https://www.mintlify.design/components/prompt.md)
Next: [Radio](https://www.mintlify.design/components/radio.md)

# 3. Scroll Area

## Tukar & Tambahkan link seperti "(Apply Loan, Repayment,About us, Privacy & Policy, Testimonial, Address Company and More.)"

---
title: "Scroll area"
description: "A Base UI scroll area with the Mentha scrollbar: the native bar is hidden, and a thin rounded thumb fades in on hover or scroll. Use for a bounded box whose content scrolls (lists, panels, wide grids in a card). Not for `Dialog.Content` or `Drawer.Content` bodies (they already embed it), or for a plain native scroller that only needs the look (use the `scroll-area-scrollbar` utility class)."
url: https://www.mintlify.design/components/scroll-area
---

> Index of all pages for agents: [llms.txt](https://www.mintlify.design/llms.txt)

# Scroll area

A Base UI scroll area with the Mentha scrollbar: the native bar is hidden, and a thin rounded thumb fades in on hover or scroll. Use for a bounded box whose content scrolls (lists, panels, wide grids in a card). Not for `Dialog.Content` or `Drawer.Content` bodies (they already embed it), or for a plain native scroller that only needs the look (use the `scroll-area-scrollbar` utility class).

## Examples

### Horizontal

Content with `w-max` and `flex-row` keeps its width, so the strip scrolls sideways.

```tsx
import { ScrollArea } from "@mintlify/mentha/scroll-area";

const TAGS = [
  "Quickstart",
  "Authentication",
  "Webhooks",
  "Rate limits",
  "Pagination",
  "Errors",
  "Versioning",
  "SDKs",
  "Changelog",
];

const HorizontalExample = () => (
  <ScrollArea.Root className="w-full max-w-80 rounded-box-6 bg-surface-main-surface-1 after:shadow-weak">
    <ScrollArea.Viewport
      aria-label="Topics"
      className="focus-visible:rounded-box-6"
    >
      <ScrollArea.Content className="w-max flex-row gap-2 p-3">
        {TAGS.map((tag) => (
          <span
            className="shrink-0 rounded-box-6 bg-surface-main-surface-sunken-1 px-3 py-1.5 text-14-regular text-text-main-base"
            key={tag}
          >
            {tag}
          </span>
        ))}
      </ScrollArea.Content>
    </ScrollArea.Viewport>
    <ScrollArea.Scrollbar orientation="horizontal">
      <ScrollArea.Thumb />
    </ScrollArea.Scrollbar>
  </ScrollArea.Root>
);

export default HorizontalExample;
```

### Both axes

One `ScrollArea.Scrollbar` per axis, plus a `ScrollArea.Corner` where the two meet.

```tsx
import { ScrollArea } from "@mintlify/mentha/scroll-area";

const LOG = [
  "GET /v1/projects/acme-docs/deployments 200",
  "POST /v1/projects/acme-docs/deployments 202",
  "GET /v1/projects/acme-docs/deployments/1482 200",
  "GET /v1/projects/acme-docs/deployments/1482/logs 200",
  "PATCH /v1/projects/acme-docs/settings 200",
  "GET /v1/projects/acme-docs/analytics 200",
  "DELETE /v1/projects/acme-docs/previews/search 204",
  "GET /v1/projects/acme-docs/domains 200",
];

const BothAxesExample = () => (
  <ScrollArea.Root className="h-40 w-60 max-w-full rounded-box-6 bg-surface-main-surface-1 after:shadow-weak">
    <ScrollArea.Viewport
      aria-label="Request log"
      className="focus-visible:rounded-box-6"
    >
      <ScrollArea.Content className="w-max gap-1 p-3">
        {LOG.map((line) => (
          <code
            className="text-13-mono whitespace-pre text-text-main-base"
            key={line}
          >
            {line}
          </code>
        ))}
      </ScrollArea.Content>
    </ScrollArea.Viewport>
    <ScrollArea.Scrollbar>
      <ScrollArea.Thumb />
    </ScrollArea.Scrollbar>
    <ScrollArea.Scrollbar orientation="horizontal">
      <ScrollArea.Thumb />
    </ScrollArea.Scrollbar>
    <ScrollArea.Corner />
  </ScrollArea.Root>
);

export default BothAxesExample;
```

## Lint contract

Each part checks its className with `mentha/no-restyle`. A part with no accepted classes takes no className.

| Part | className accepts | Guidance |
| --- | --- | --- |
| `ScrollArea.Root` | `placement`, `width`, `height`, `rounded-*`, `border`, `border-*`, `bg-*`, `after:shadow-*`, `overflow-hidden`, `isolate` | ScrollArea.Root is the bounded box: className is for its size (h-*, max-h-*, min-h-0 flex-1), placement and box chrome (rounded-*, border, bg-surface-*, overflow-hidden). A shadow goes on after:shadow-*, the Root's overlay above the scrolled content, so content never covers its stroke. |
| `ScrollArea.Content` | `width`, `height`, `flex-row`, `flex-wrap`, `grid`, `grid-cols-*`, `items-*`, `justify-*`, `gap-*`, `p-*`, `px-*`, `py-*`, `ps-*`, `pe-*`, `pt-*`, `pb-*` | ScrollArea.Content is the scrolled box: className is for its padding, gap, size (w-max for horizontal content, plus min-w-full when it must fill the viewport) and inner layout (flex-row, grid, items-*, justify-*). |
| `ScrollArea.Corner` | nothing | ScrollArea.Corner is the Base UI <div> where the two scrollbars meet; it takes no className. |
| `ScrollArea.Scrollbar` | `translate-x-*`, `translate-y-*` | ScrollArea.Scrollbar owns its track size, insets, fade and cursor; className is only translate-x-* or translate-y-* to move the track off the content it would overlap. |
| `ScrollArea.Thumb` | nothing | ScrollArea.Thumb owns its thickness, radius and colors; it takes no className. |
| `ScrollArea.Viewport` | `focus-visible:rounded-*`, `overscroll-*`, `touch-*` | ScrollArea.Viewport owns its overflow, size and focus ring; className is only focus-visible:rounded-* to match the Root's radius, or overscroll-* to let scrolling chain to the page. |

## Import

```tsx
import { ScrollArea } from "@mintlify/mentha/scroll-area";
```

Mentha adds no function props, so a Server Component can render the compound; `onScroll` or a client `render` element needs a `"use client"` file. Styles come from your Mentha CSS entry (`setup.md`); only an app without Tailwind adds `@mintlify/mentha/scroll-area.css`.

## Anatomy

```tsx
<ScrollArea.Root className="h-40 max-w-lg rounded-box-6 border border-stroke-main-weak bg-surface-main-surface-1">
  <ScrollArea.Viewport className="focus-visible:rounded-box-6">
    <ScrollArea.Content className="gap-3 p-3">
      {paragraphs.map((paragraph) => (
        <p className="text-14-regular text-text-main-base" key={paragraph}>
          {paragraph}
        </p>
      ))}
    </ScrollArea.Content>
  </ScrollArea.Viewport>
  <ScrollArea.Scrollbar>
    <ScrollArea.Thumb />
  </ScrollArea.Scrollbar>
</ScrollArea.Root>
```

`Root > Viewport > Content` + `Scrollbar > Thumb` per axis + `[Corner]` (only when both scrollbars are present).

## Props

Mentha adds no props; every part passes through Base UI props.

| Part      | Prop                    | Values (default)                                     | Note                                                                             |
| --------- | ----------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------- |
| Root      | `overflowEdgeThreshold` | `number \| { xStart?, xEnd?, yStart?, yEnd? }` (`0`) | Pixels before the `data-overflow-*` edge attributes flip.                        |
| Root      | `render`                | `ReactElement \| function`                           | Swaps the outer `<div>`.                                                         |
| Viewport  | `aria-label`            | `string`                                             | Names the scroll region; ScrollArea adds none.                                   |
| Scrollbar | `orientation`           | `"vertical" \| "horizontal"` (`"vertical"`)          | One `Scrollbar` per axis.                                                        |
| Scrollbar | `keepMounted`           | `boolean` (`false`)                                  | Keeps the scrollbar in the DOM when the axis does not overflow.                  |
| Corner    | `...props`              | `ComponentProps<"div">`                              | Base UI's `<div>` where the two scrollbars meet. Unstyled; takes no `className`. |

There is no `variant`, `size`, `surface`, `disabled`, or controlled state.

## Accessibility

`Viewport` gets `tabindex="0"` only while it overflows, and keyboard scrolling is native. Name it with `aria-label` when the region needs a name.

## className

`Root` is your bounded box: size, placement, and box chrome (`rounded-*`, `border`, `bg-*`, `overflow-hidden`), but no padding or `gap-*`. Put a shadow on `after:shadow-*`, for example `after:shadow-weak`. The Root draws that layer above the scrolled content, so items scrolling past the edge never cover the stroke. A plain `shadow-*` would paint under them. `overflow-hidden` clips the outer ring of that layer, so pair it with a `border`. `Content` is the scrolled box: size (`w-max` for horizontal content, plus `min-w-full` when it must fill the viewport), padding, `gap-*`, and inner layout (`flex-row`, `grid`, `items-*`, `justify-*`). `Viewport` takes its size from `Root` and accepts only `focus-visible:rounded-*`, `overscroll-*`, and `touch-*`. `Thumb` and `Corner` (Base UI's `<div>` where the scrollbars meet) take no `className`. `Scrollbar` takes only `translate-x-*` (vertical bar) or `translate-y-*` (horizontal bar), to move the track off content it would overlap; its position, insets, and size stay with ScrollArea. Move it by the overlap you need to clear, such as a list's end padding, and use the same step for every list of that kind.

The vertical bar sits on the inline-end edge, so under `dir="rtl"` it is on the left, and a positive `translate-x` pushes it over the content. Pair the two: `<ScrollArea.Scrollbar className="translate-x-0.5 rtl:-translate-x-0.5">`.

Menu, Select, and Combobox lists hide their own scrollbar and must not sit in a ScrollArea, so they never need this. The translate is for your own scroll lists, such as a sidebar list or a custom tree in a card.

## Styling hooks

`data-component-item`: `scroll-area`, `scroll-area-viewport`, `scroll-area-content`, `scroll-area-scrollbar`, `scroll-area-thumb`, `scroll-area-corner`. Base UI state attributes, present only when true: `data-scrolling` and the edge attributes `data-has-overflow-{x,y}` and `data-overflow-{x,y}-{start,end}` on `Root`, `Viewport`, `Content`, and `Scrollbar` (`Thumb` has `data-scrolling` only); `data-hovering` on `Scrollbar`; `data-orientation` (`vertical` or `horizontal`) on `Scrollbar` and `Thumb`. A hovered thumb is `[data-component-item="scroll-area-scrollbar"][data-hovering] > [data-component-item="scroll-area-thumb"]`. Dialog, Drawer, and Command bodies embed a ScrollArea, so their scrollbars match these values too; scope with a child combinator or the owner's value.

## Gotchas

* `Root` has no intrinsic size, so nothing scrolls without a bound: `h-*` or `max-h-*` for vertical, a bounded width for horizontal, `min-h-0 flex-1` in a flex column.`

* `Content` is `flex flex-col` at the viewport width, so wide children wrap instead of scrolling. For horizontal scrolling give it `w-max` (plus `flex-row` for a row, `min-w-full` to fill the viewport).`

* `Scrollbars show only on hover or while scrolling, and Base UI unmounts one whose axis does not overflow unless it has `keepMounted`. Without `Scrollbar` there is no visible affordance.`

* `Each axis needs its own `Scrollbar > Thumb`; add `Corner` only when both are present.
`
* `Inside `Drawer`, set `data-base-ui-swipe-ignore=""` on `Viewport` so scrolling does not start a swipe-to-dismiss (`Drawer.Content` already does this for its body).`

* `For edge fades, read `data-overflow-{x,y}-{start,end}` on `Root` or the `--scroll-area-overflow-{x,y}-{start,end}` pixel variables on `Viewport`. The variables are registered with `inherits: false`, so use them in `Viewport`'s own styles (a `mask-image`), not on its children or pseudo-elements.`

## Patterns

##### Horizontal strip:

```sh
<ScrollArea.Root className="max-w-lg rounded-box-6 border border-stroke-main-weak bg-surface-main-surface-1">
  <ScrollArea.Viewport className="focus-visible:rounded-box-6">
    <ScrollArea.Content className="w-max flex-row gap-3 p-3">
      {cells.map((cell) => (
        <div
          className="size-20 shrink-0 rounded-box-6 bg-surface-special-gray"
          key={cell}
        />
      ))}
    </ScrollArea.Content>
  </ScrollArea.Viewport>
  <ScrollArea.Scrollbar orientation="horizontal">
    <ScrollArea.Thumb />
  </ScrollArea.Scrollbar>
</ScrollArea.Root>
```

Both axes:

```tsx
<ScrollArea.Root className="h-64 max-w-lg rounded-box-6 border border-stroke-main-weak bg-surface-main-surface-1">
  <ScrollArea.Viewport className="focus-visible:rounded-box-6">
    <ScrollArea.Content className="w-max p-3">
      <div className="grid grid-cols-[repeat(8,5rem)] gap-3">{cells}</div>
    </ScrollArea.Content>
  </ScrollArea.Viewport>
  <ScrollArea.Scrollbar>
    <ScrollArea.Thumb />
  </ScrollArea.Scrollbar>
  <ScrollArea.Scrollbar orientation="horizontal">
    <ScrollArea.Thumb />
  </ScrollArea.Scrollbar>
  <ScrollArea.Corner />
</ScrollArea.Root>
```

Filling a flex column (header and footer stay put):

```tsx
<div className="flex h-80 flex-col">
  <header className="shrink-0">…</header>
  <ScrollArea.Root className="min-h-0 w-full flex-1">
    <ScrollArea.Viewport>
      <ScrollArea.Content className="gap-1 px-5 py-1">
        {children}
      </ScrollArea.Content>
    </ScrollArea.Viewport>
    <ScrollArea.Scrollbar>
      <ScrollArea.Thumb />
    </ScrollArea.Scrollbar>
  </ScrollArea.Root>
  <footer className="shrink-0">…</footer>
</div>
```

Native scroller with the Mentha look (what Popover, Textarea, and Table use):

```tsx
<div className="scroll-area-scrollbar max-h-64 overflow-y-auto">…</div>
```

**Previous: [Radio](https://www.mintlify.design/components/radio.md)
Next: [Segmented control](https://www.mintlify.design/components/segmented-control.md)**

# Icon Display (Malam/Siang/Desktop)

```bash
import { SegmentedControl } from "@mintlify/mentha/segmented-control";

type IconProps = { children: React.ReactNode; className?: string };

const Icon = ({ children, className }: IconProps) => (
  <svg
    aria-hidden="true"
    className={className}
    fill="none"
    height="16"
    stroke="currentColor"
    strokeLinecap="round"
    strokeLinejoin="round"
    strokeWidth="1.5"
    viewBox="0 0 16 16"
    width="16"
  >
    {children}
  </svg>
);

const Monitor = () => (
  <Icon>
    <rect height="8.5" rx="1.5" width="12" x="2" y="2.75" />
    <path d="M5.5 13.25h5M8 11.25v2" />
  </Icon>
);

const Moon = () => (
  <Icon>
    <path d="M13.25 9.3A5.5 5.5 0 0 1 6.7 2.75 5.5 5.5 0 1 0 13.25 9.3Z" />
  </Icon>
);

const Sun = () => (
  <Icon>
    <circle cx="8" cy="8" r="2.75" />
    <path d="M8 1.75v1.25M8 13v1.25M1.75 8H3M13 8h1.25M3.6 3.6l.9.9M11.5 11.5l.9.9M12.4 3.6l-.9.9M4.5 11.5l-.9.9" />
  </Icon>
);

const IconOnlyExample = () => (
  <SegmentedControl.Root aria-label="Theme" defaultValue="system">
    <SegmentedControl.Item
      aria-label="Light"
      iconLeft={<Sun />}
      value="light"
    />
    <SegmentedControl.Item aria-label="Dark" iconLeft={<Moon />} value="dark" />
    <SegmentedControl.Item
      aria-label="System"
      iconLeft={<Monitor />}
      value="system"
    />
  </SegmentedControl.Root>
);

export default IconOnlyExample;

```
# DROPDOWN - Pilih Jantina

```bash

import { Select } from "@mintlify/mentha/select";

const JANTINA = [
  { label: "Lelaki", value: "fra1" },
  { label: "Perempuan", value: "iad1" },
  { label: "Lain-lain", value: "hnd1" },
];

<Select.Field name="region">
  <Select.Header>
    <Select.Label>Jantina</Select.Label>
  </Select.Header>
  <Select.Root items={JANTINA}>
    <Select.Trigger size="base">
      <Select.Value placeholder="Select a sex" />
      <Select.Icon />
    </Select.Trigger>
    <Select.Portal>
      <Select.Positioner alignItemWithTrigger>
        <Select.Popup>
          <Select.List>
            {SEX.map((sex) => (
              <Select.Item key={sex.value} value={sex.value}>
                <Select.ItemIndicator />
                <Select.ItemText>{sex.label}</Select.ItemText>
              </Select.Item>
            ))}
          </Select.List>
        </Select.Popup>
      </Select.Positioner>
    </Select.Portal>
  </Select.Root>
  <Select.Description>You can move a project later.</Select.Description>
</Select.Field>

```

# Gunakan ini untuk bahagian di halaman Permohonan Pinjaman sahaja(Muncul selepas pengguna tekan butang "Mohon")

## Jadikan ia sebagai "Banner, Card untuk Display tentang Kadar interest, Jumlah Pinjaman, dan lain-lain.


```bash

import { Skeleton } from "@mintlify/mentha/skeleton";

const CardExample = () => (
  <div
    aria-busy="true"
    className="flex w-80 flex-col gap-4 rounded-box-8 bg-surface-main-surface-1 p-4 shadow-weak forced-colors:border"
  >
    <Skeleton className="h-5 w-24" />
    <Skeleton className="h-40 w-full rounded-box-6" />
    <div className="flex flex-col gap-2">
      <Skeleton className="h-4 w-full" />
      <Skeleton className="h-4 w-2/3" />
    </div>
  </div>
);

export default CardExample;

```

# HeroSpinner 

## Muncul di semua halaman setiap kali pengguna berubah ke halaman seterusnya.
Gunakan Ayat / Text yang berlainan mengikut halaman dan situasi semasa pengguna.

```bash

import { Alert } from "@mintlify/mentha/alert";
import { Badge } from "@mintlify/mentha/badge";
import { Spinner } from "@mintlify/mentha/spinner";

const InComponentsExample = () => (
  <div className="flex w-full max-w-100 flex-col items-start gap-3">
    <Badge color="info" icon={<Spinner />} size="base">
      Sila tunggu…
    </Badge>
    <Alert.Root>
      <Alert.Content>
        <Alert.Title icon={<Spinner />}>Sedang memuatkan halaman baharu…</Alert.Title>
      </Alert.Content>
    </Alert.Root>
  </div>
);

export default InComponentsExample;

```

# Card - `3 Langkah mudah Mohon Pinjaman (di halaman utama semasa di Login Form dan Halaman Utama selepas pengguna tekan butang "Mohon Sekarang`

```sh

import { Steps } from "@mintlify/mentha/steps";

<Steps.Root variant="divided" background>
  <Steps.Item>
    <Steps.Marker />
    <Steps.Content>
      <Steps.Title>Daftar akaun DuitJom</Steps.Title>
      <Steps.Description>Lengkapkan akaun DuitJom.</Steps.Description>
    </Steps.Content>
  </Steps.Item>
  <Steps.Item>
    <Steps.Marker />
    <Steps.Content>
      <Steps.Title>Buat Permohonan</Steps.Title>
      <Steps.Description>Lengkapkan permohonan baharu dan muat-naik dokumen yang diminta.</Steps.Description>
    </Steps.Content>
  </Steps.Item>
  <Steps.Item>
    <Steps.Marker />
    <Steps.Content>
      <Steps.Title>Terima Dana 10 minit</Steps.Title>
      <Steps.Description>Dana terus masuk ke akaun bank anda sebaik sahaja pendaftaran berjaya.</Steps.Description>
    </Steps.Content>
  </Steps.Item>
</Steps.Root>

```

# Table - Paparan Log Masuk terakhir pengguna dan Jumlah Bayaran(jika ada),

```sh
import { Table } from "@mintlify/mentha/table";
import type { TableColumn } from "@mintlify/mentha/table";

type Member = {
  id: number;
  name: string;
  email: string;
  last login: string;
};

const COLUMNS: TableColumn<Member>[] = [
  { id: "name", minSize: 120 },
  { id: "email", minSize: 160 },
  { defaultSize: 100, id: "last login" },
];

const ROWS: Member[] = [
  { email: "ana@example.com", id: 1, name: "Customer_Name", last login: "date & time" },
  { email: "ben@example.com", id: 2, name: "customer_name", last login: "date & time" },
  { email: "cleo@example.com", id: 3, name: "customer_name", last login: "date & time" },
];

<Table.Root
  aria-label="Members"
  columns={COLUMNS}
  rows={ROWS}
  sortMode="single"
/>
```

# Tabs di bahagian user panel dan berfungsi semua apabila tekan.

```sh
import { Tabs } from "@mintlify/mentha/tabs";

<Tabs.Root defaultValue="overview" variant="segmented">
  <Tabs.List aria-label="Workspace sections">
    <Tabs.Tab value="overview">Notification</Tabs.Tab>
    <Tabs.Tab value="projects">Pembayaran</Tabs.Tab>
    <Tabs.Tab value="settings">Tetapan</Tabs.Tab>
    <Tabs.Indicator />
  </Tabs.List>
  <Tabs.Panel value="overview">Traffic and recent edits.</Tabs.Panel>
  <Tabs.Panel value="projects">Milestones and deadlines.</Tabs.Panel>
  <Tabs.Panel value="settings">Members and billing.</Tabs.Panel>
</Tabs.Root>
```
# Text-Area & Butang "Hantar" -(email kepada support@duitjom.com.

```bash

import { Textarea } from "@mintlify/mentha/textarea";

<Textarea.Root invalid name="feedback">
  <Textarea.Header>
    <Textarea.Label>Perlukan bantuan? Hubungi kami.</Textarea.Label>
  </Textarea.Header>
  <Textarea.Group>
    <Textarea.Control autosize placeholder="Sila hubungi pasukan sokongan kami?" />
  </Textarea.Group>
  <Textarea.Description>Our team reads every note.</Textarea.Description>
  <Textarea.Error match>Jika masalah berterusan, E-mel kami - support@duitjom.com.</Textarea.Error>
</Textarea.Root>

```

# Video - Tambahkan animasi video di halaman utama dan halaman utama bagi halaman "Mohon Sekarang"

```bash

import { Video } from "@mintlify/mentha/video";

const PlayIcon = () => (
  <svg
    aria-hidden="true"
    fill="none"
    height="16"
    viewBox="0 0 16 16"
    width="16"
  >
    <path
      d="M5.1 1.52C4.33 1.05 3.33 1.61 3.33 2.52V13.48C3.33 14.39 4.33 14.95 5.1 14.48L14.15 9C14.9 8.54 14.9 7.46 14.15 7L5.1 1.52Z"
      fill="currentColor"
    />
  </svg>
);

const PlayLargeIcon = () => (
  <svg
    aria-hidden="true"
    fill="none"
    height="20"
    viewBox="0 0 20 20"
    width="20"
  >
    <path
      d="M6.38 1.9C5.41 1.31 4.17 2.01 4.17 3.15V16.85C4.17 17.99 5.41 18.69 6.38 18.1L17.69 11.25C18.63 10.68 18.63 9.32 17.69 8.75L6.38 1.9Z"
      fill="currentColor"
    />
  </svg>
);

const PauseIcon = () => (
  <svg
    aria-hidden="true"
    fill="none"
    height="16"
    viewBox="0 0 16 16"
    width="16"
  >
    <rect
      fill="currentColor"
      height="12"
      rx="1.25"
      width="3.5"
      x="3.25"
      y="2"
    />
    <rect
      fill="currentColor"
      height="12"
      rx="1.25"
      width="3.5"
      x="9.25"
      y="2"
    />
  </svg>
);

const VolumeIcon = () => (
  <svg
    aria-hidden="true"
    fill="none"
    height="16"
    viewBox="0 0 16 16"
    width="16"
  >
    <path
      d="M1.83 5.17H3.8C3.93 5.17 4.06 5.13 4.16 5.06L8.17 2.5V13.5L4.16 10.94C4.06 10.87 3.93 10.83 3.8 10.83H1.83C1.47 10.83 1.17 10.53 1.17 10.17V5.83C1.17 5.47 1.47 5.17 1.83 5.17Z"
      stroke="currentColor"
      strokeLinecap="round"
      strokeLinejoin="round"
      strokeWidth="1.5"
    />
    <path
      d="M12.83 3.17C14.07 4.4 14.83 6.11 14.83 8C14.83 9.89 14.07 11.6 12.83 12.83"
      stroke="currentColor"
      strokeLinecap="round"
      strokeLinejoin="round"
      strokeWidth="1.5"
    />
    <path
      d="M10.59 5.41C11.26 6.07 11.67 6.99 11.67 8C11.67 9.01 11.26 9.93 10.59 10.59"
      stroke="currentColor"
      strokeLinecap="round"
      strokeLinejoin="round"
      strokeWidth="1.5"
    />
  </svg>
);

const MutedIcon = () => (
  <svg
    aria-hidden="true"
    fill="none"
    height="16"
    viewBox="0 0 16 16"
    width="16"
  >
    <path
      d="M1.83 5.17H3.8C3.93 5.17 4.06 5.13 4.16 5.06L8.17 2.5V13.5L4.16 10.94C4.06 10.87 3.93 10.83 3.8 10.83H1.83C1.47 10.83 1.17 10.53 1.17 10.17V5.83C1.17 5.47 1.47 5.17 1.83 5.17Z"
      stroke="currentColor"
      strokeLinecap="round"
      strokeLinejoin="round"
      strokeWidth="1.5"
    />
    <path
      d="M11 6L14.5 9.5M14.5 6L11 9.5"
      stroke="currentColor"
      strokeLinecap="round"
      strokeLinejoin="round"
      strokeWidth="1.5"
    />
  </svg>
);

const FullscreenIcon = () => (
  <svg
    aria-hidden="true"
    fill="none"
    height="16"
    viewBox="0 0 16 16"
    width="16"
  >
    <path
      d="M4.83 3.17H2.83C2.28 3.17 1.83 3.61 1.83 4.17V6.17M11.17 3.17H13.17C13.72 3.17 14.17 3.61 14.17 4.17V6.17M14.17 9.83V11.83C14.17 12.39 13.72 12.83 13.17 12.83H11.17M4.83 12.83H2.83C2.28 12.83 1.83 12.39 1.83 11.83V9.83"
      stroke="currentColor"
      strokeLinecap="round"
      strokeLinejoin="round"
      strokeWidth="1.5"
    />
  </svg>
);

const ExitFullscreenIcon = () => (
  <svg
    aria-hidden="true"
    fill="none"
    height="16"
    viewBox="0 0 16 16"
    width="16"
  >
    <path
      d="M1.83 6.17H3.83C4.39 6.17 4.83 5.72 4.83 5.17V3.17M14.17 6.17H12.17C11.61 6.17 11.17 5.72 11.17 5.17V3.17M11.17 12.83V10.83C11.17 10.28 11.61 9.83 12.17 9.83H14.17M4.83 12.83V10.83C4.83 10.28 4.39 9.83 3.83 9.83H1.83"
      stroke="currentColor"
      strokeLinecap="round"
      strokeLinejoin="round"
      strokeWidth="1.5"
    />
  </svg>
);

const VideoHero = () => (
  <Video.Root className="w-full max-w-160">
    <Video.Player aria-label="Big Buck Bunny">
      <Video.Viewport>
        <Video.Media poster="/video/bunny-poster.jpg">
          <source src="/video/bunny.mp4" type="video/mp4" />
        </Video.Media>
        <Video.Overlay>
          <PlayLargeIcon />
          <Video.Label>Play</Video.Label>
        </Video.Overlay>
      </Video.Viewport>
      <Video.Controls>
        <Video.Play>
          <Video.Show when="paused">
            <PlayIcon />
            <Video.Label>Play</Video.Label>
          </Video.Show>
          <Video.Show when="playing">
            <PauseIcon />
            <Video.Label>Pause</Video.Label>
          </Video.Show>
        </Video.Play>
        <Video.Time />
        <Video.Timeline>
          <Video.Track>
            <Video.Pointer />
            <Video.Fill />
          </Video.Track>
          <Video.Thumb>Position</Video.Thumb>
          <Video.ValueText>
            <Video.Time spoken /> of <Video.Time spoken type="duration" />
          </Video.ValueText>
        </Video.Timeline>
        <Video.Time type="duration" />
        <Video.Mute>
          <Video.Show when="unmuted">
            <VolumeIcon />
            <Video.Label>Mute</Video.Label>
          </Video.Show>
          <Video.Show when="muted">
            <MutedIcon />
            <Video.Label>Unmute</Video.Label>
          </Video.Show>
        </Video.Mute>
        <Video.Fullscreen>
          <Video.Show when="windowed">
            <FullscreenIcon />
            <Video.Label>Full screen</Video.Label>
          </Video.Show>
          <Video.Show when="fullscreen">
            <ExitFullscreenIcon />
            <Video.Label>Exit full screen</Video.Label>
          </Video.Show>
        </Video.Fullscreen>
      </Video.Controls>
    </Video.Player>
    <Video.Caption>
      Big Buck Bunny by Blender Foundation, CC BY 3.0.
    </Video.Caption>
  </Video.Root>
);

export default VideoHero;
```

# Accordion - Terma & Syarat (FAQ) 

##### Halaman Utama 

|Tolong Buatkan Ayat Baharu |

```sh
import { Accordion } from "@mintlify/mentha/accordion";

const Plus = () => (
  <svg
    aria-hidden="true"
    fill="none"
    height="16"
    viewBox="0 0 16 16"
    width="16"
  >
    <path
      d="M8 3.5V8M8 8V12.5M8 8H3.5M8 8H12.5"
      stroke="currentColor"
      strokeLinecap="round"
      strokeWidth="1.5"
    />
  </svg>
);

const Minus = () => (
  <svg
    aria-hidden="true"
    fill="none"
    height="16"
    viewBox="0 0 16 16"
    width="16"
  >
    <path
      d="M3.5 8H12.5"
      stroke="currentColor"
      strokeLinecap="round"
      strokeWidth="1.5"
    />
  </svg>
);

<Accordion.Root defaultValue={["git"]} multiple side="end" size="base" variant="filled">
  <Accordion.Item value="git">
    <Accordion.Header>
      <Accordion.Trigger>
        <Accordion.Indicator>
          <Accordion.ExpandIcon><Plus /></Accordion.ExpandIcon>
          <Accordion.CollapseIcon><Minus /></Accordion.CollapseIcon>
        </Accordion.Indicator>
        <Accordion.Title>Can I skip connecting a Git provider?</Accordion.Title>
      </Accordion.Trigger>
    </Accordion.Header>
    <Accordion.Panel>Yes. Mintlify creates a private repository for you.</Accordion.Panel>
  </Accordion.Item>
</Accordion.Root>
```

# Banner Failed - Setiap kali ada error ia muncul

```sh
 client";

import { Alert } from "@mintlify/mentha/alert";
import { useState } from "react";

const BannerExample = () => {
  const [open, setOpen] = useState(true);
  const [retrying, setRetrying] = useState(false);

  if (!open) {
    return null;
  }

  return (
    <Alert.Root layout="banner" variant="destructive">
      <Alert.Content>
        <Alert.Title variant="destructive">Deploy failed</Alert.Title>
      </Alert.Content>
      <Alert.Actions>
        <Alert.Action
          loading={retrying}
          onClick={() => {
            setRetrying(true);
            setTimeout(() => {
              setRetrying(false);
            }, 1500);
          }}
          variant="primary"
        >
          Retry
        </Alert.Action>
        <Alert.Close
          onClick={() => {
            setOpen(false);
          }}
        >
          Dismiss
        </Alert.Close>
      </Alert.Actions>
    </Alert.Root>
  );
};

export default BannerExample;
```

# Avatar - Di bahagian User Panel dan ditepi Nama Pengguna

```tsx
|Contoh|
```
(avatar) Selamat kembali, {`customer_name`}

```bash
|Avatar|
import { Avatar } from "@mintlify/mentha/avatar";
import type { AvatarSize } from "@mintlify/mentha/avatar";

const SIZES: AvatarSize[] = [16, 18, 20, 24, 28, 32, 40, 48];

const SizesExample = () => (
  <div className="flex flex-wrap items-center justify-center gap-3 @max-[19.5rem]:grid @max-[19.5rem]:grid-cols-4 @max-[19.5rem]:justify-items-center">
    {SIZES.map((size) => (
      <Avatar.Root aria-label="Ada Lovelace" key={size} size={size}>
        <Avatar.Fallback>Ada Lovelace</Avatar.Fallback>
      </Avatar.Root>
    ))}
  </div>
);

export default SizesExample;
```

## Component Chart - `Untuk tambahkan di halaman utama Login form & Halaman utama di dalam butang Mohon Sekarang`

- Arahan :
*/ `Tolong buatkan chart ini kepada versi Financing punya, salah satu Peratusan yang sudah memohon pinjaman di bulan 9,10,11,12. Jumlah Harini buatkan 82 orang telah lulus. Jumlah keseluruhan Pelanggan DuitJom 50,000+`

```sh
import { Chart } from "@mintlify/mentha/chart";

const SERIES = [
  { key: "assistant", label: "Assistant" },
  { key: "agent", label: "Agent" },
];

const DATA = [
  { date: "2026-11-25", values: { agent: 4100, assistant: 10100 } },
  { date: "2026-11-26", values: { agent: 3800, assistant: 10900 } },
  { date: "2026-11-27", values: { agent: 4300, assistant: 11400 } },
  { date: "2026-11-28", values: { agent: 1900, assistant: 6900 } },
  { date: "2026-11-29", values: { agent: 2000, assistant: 6400 } },
  { date: "2026-11-30", values: { agent: 4500, assistant: 12900 } },
  { date: "2026-12-01", values: { agent: 5400, assistant: 12100 } },
];

<Chart.Root className="w-full" data={DATA} series={SERIES}>
  <Chart.Header>
    <Chart.Title>Requests</Chart.Title>
  </Chart.Header>
  <Chart.Bars />
  <Chart.Legend />
</Chart.Root>
```

#### Command Search - Tolong buatkan Kotak Carian browser ada di dalam web app saya, guna Brave search API atau apa-apa janji pelanggan boleh Keyword perkataan dan keluar keyword yang yang dicari. contoh "Youtube", "Google", DuitJom,com" dan lain-lain.

```bash
import { Button } from "@mintlify/mentha/button";
import { Command } from "@mintlify/mentha/command";

type IconProps = { children: React.ReactNode; className?: string };

const Icon = ({ children, className }: IconProps) => (
  <svg
    aria-hidden="true"
    className={className}
    fill="none"
    height="16"
    stroke="currentColor"
    strokeLinecap="round"
    strokeLinejoin="round"
    strokeWidth="1.5"
    viewBox="0 0 16 16"
    width="16"
  >
    {children}
  </svg>
);

const File = () => (
  <Icon>
    <path d="M3.17 13.5V2.5C3.17 2.13 3.47 1.83 3.83 1.83H12.17C12.53 1.83 12.83 2.13 12.83 2.5V10.4V10.64C12.83 11.15 12.67 11.65 12.36 12.05C11.36 13.38 9.79 14.17 8.12 14.17H4H3.83C3.47 14.17 3.17 13.87 3.17 13.5Z" />
    <path d="M12.83 10.4C12.83 12.11 10.43 12.11 9.4 11.43L8.66 12.16C7.37 13.44 5.82 14.17 4 14.17" />
  </Icon>
);

const Search = () => (
  <Icon>
    <circle cx="7.25" cy="7.25" r="4.5" />
    <path d="m10.75 10.75 2.75 2.75" />
  </Icon>
);

type Page = { label: string; value: string };

const PAGES: Page[] = [
  { label: "Quickstart", value: "quickstart" },
  { label: "Custom domains", value: "domains" },
  { label: "API reference", value: "api" },
  { label: "Changelog", value: "changelog" },
];

<Command.Dialog>
  <Command.Trigger
    render={
      <Button iconLeft={<Search />} size="base" variant="secondary">
        Search
      </Button>
    }
  />
  <Command.Portal>
    <Command.Backdrop />
    <Command.Viewport>
      <Command.Popup>
        <Command.Title>Search</Command.Title>
        <Command.Root items={PAGES}>
          <Command.Input aria-label="Search" placeholder="Search…" />
          <Command.Content loading>
            <Command.Empty />
            <Command.List>
              {(item: Page) => (
                <Command.Item key={item.value} value={item}>
                  <File />
                  <Command.ItemText>{item.label}</Command.ItemText>
                </Command.Item>
              )}
            </Command.List>
            <Command.Loading />
          </Command.Content>
          <Command.Footer />
        </Command.Root>
      </Command.Popup>
    </Command.Viewport>
  </Command.Portal>
</Command.Dialog>
```

##### `Butang "`Pembayaran`" & "`Permohonan'" yang pelanggan baharu/Lama kena pilih sebelum dapat log masuk dan halaman selepas log masuk pun muncul juga butang ini yang memisahkan halaman berbeza. halaman Pembayaran (asing) & Halaman Permohonan (asing)`

```tsx
import { Button } from "@mintlify/mentha/button";
import { Divider } from "@mintlify/mentha/divider";

const LabelExample = () => (
  <div className="flex w-full max-w-80 flex-col gap-3">
    <Button className="w-full" size="base" variant="secondary">
      Teruskan Permohonan
    </Button>
    <Divider variant="solid">or</Divider>
    <Button className="w-full" size="base" variant="primary">
      Buat Pembayaran
    </Button>
  </div>
);

export default LabelExample;
```

##### Grid with row header - 

- Arahan : 

- `Jadikan ini sebagai jadual display harga jumlah Pinjaman yang tersedia dan ditawar. Tambahkan di halaman utama dan halaman sama dengan butang Permohonan & Pinjaman, tapi jadual ini dalam bentuk Popup yang timbul serta merta selepas pelanggan berjaya log masuk.`

- `Bahagian ini di halaman utama/Login form ialah permanent`

```bash
import { Table } from "@mintlify/mentha/docs-table";

const ROWS = [
  {
    bayaran balik: "RM600.00",
    tempoh: "7 hari",
    diterima: "RM300.00",
    pro: "10,000",
  },
  { bayaran balik: "Custom", free: "1", label: "Seats", pro: "5" },
  { enterprise: "Unlimited", free: "1", label: "Custom domains", pro: "3" },
];

const GridExample = () => (
  <Table.Root className="w-full" variant="grid">
    <Table.Content aria-label="Limits per plan">
      <Table.Header>
        <Table.Row>
          <Table.Cell />
          <Table.HeaderCell>Diterima</Table.HeaderCell>
          <Table.HeaderCell>Tempoh</Table.HeaderCell>
          <Table.HeaderCell>Bayaran balik</Table.HeaderCell>
        </Table.Row>
      </Table.Header>
      <Table.Body>
        {ROWS.map((row) => (
          <Table.Row key={row.label}>
            <Table.RowHeader>{row.label}</Table.RowHeader>
            <Table.Cell data-numeric>{row.diterima}</Table.Cell>
            <Table.Cell data-numeric>{row.tempoh}</Table.Cell>
            <Table.Cell>{row.bayaranbalik}</Table.Cell>
          </Table.Row>
        ))}
      </Table.Body>
    </Table.Content>
  </Table.Root>
);

export default GridExample;
Pagination
```






