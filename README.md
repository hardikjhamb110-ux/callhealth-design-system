# CallHealth Design System

A React + Tailwind CSS v4 implementation of the CallHealth / portfolio design language captured from Figma.

## Source of truth

The system is based on the supplied Figma sweep for `call health and portfolio` (`f-mtati2nl-rhmhc2l9`). The source describes a healthcare/service UI language centered on deep-blue actions, white contrast surfaces, and Montserrat typography.

### Core semantics

- Primary action: `bg-primary text-secondary`
- Hover: `bg-hover`
- Pressed: `bg-pressed`
- Disabled: `bg-disabled text-disabled border-disabled`
- Default content/navigation text: `text-azure-15`
- Hover navigation text: `text-grey-13`
- Standard icon stroke: `border-weight-1-04`
- Body: `text-www-callhealth-com-montserrat-regular`
- Heading: `text-www-callhealth-com-semantic-heading-1`
- Compact item: `text-www-callhealth-com-semantic-item`

## Install

```bash
npm install
npm run build
```

## Usage

```tsx
import { Button, NavItem } from 'design-system'
import 'design-system/index.css'

export function Example() {
  return (
    <div className="p-6">
      <Button variant="primary">Book a test</Button>
      <NavItem href="/services">Services</NavItem>
    </div>
  )
}
```

## Component model

### Button

The Figma `ButtonSet` has these axes:

- size: `small | medium | large`
- state: `default | hover | pressed | disabled`
- type: `secondary | text | elevated | primary`

CSS pseudo-states are used for hover/pressed/disabled so the React API stays small. Disabled state uses the dedicated disabled token family rather than opacity reduction.

### NavItem

`NavItem` implements the captured navigation/text-item behavior used by `Component2` / `Component3`: Montserrat body typography, dark default text, and darker hover/active text.

### MedicalIcon

The Figma inventory contains a large Medico Bold/Line icon family. This repository includes a tokenized wrapper while individual SVG exports are added. Do not substitute arbitrary palette values; use the captured source roles.

## Token rules

Tokens live in `index.css` under Tailwind v4 `@theme`. Use generated utility classes rather than `var()` wrappers or arbitrary hex values.

For example:

```tsx
<div className="bg-primary text-secondary rounded-md p-4" />
```

Not:

```tsx
<div className="bg-[var(--color-primary)] text-[#fff]" />
```

## Scope note

The supplied inventory contains 133 Figma components, but the source package explicitly says component code was not generated in the import pass. Only components whose behavior is actually documented in the supplied design guidance are implemented here. The remaining Figma components should be generated from their live specs rather than guessed.
