# EMBER — Semantic Intent Language (.sil)

Syntax highlighting for `.sil` files — EMBER Semantic Intent Language, the artifact format of [Project Phoenix](https://phoenix.semanticintent.dev).

[![Marketplace](https://img.shields.io/visual-studio-marketplace/v/semanticintent.phoenix-sil)](https://marketplace.visualstudio.com/items?itemName=semanticintent.phoenix-sil)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## What it highlights

| Element | Examples |
|---|---|
| Header keywords | `CONSTRUCT` `ID` `VERSION` |
| Construct types | `signal` `workflow` `screen` `spec` `episode` `architecture` `blueprint` `build` `certification` |
| Separator line | `─────────────────────────────────────────` |
| Field keys | `intent:` `rules:` `status:` `confidence:` |
| List prefixes | `- ` |
| Arrow operator | `→` |
| Status values | `open` `resolved` `certified` `approved` `returned` `pending` `conditional` `on-hold` |
| Confidence values | `high` `medium` `low` |

---

## Example

```
CONSTRUCT  spec
ID         cart.checkout
VERSION    1
─────────────────────────────────────────
intent:
  Allow a customer to purchase items in their cart
  and receive order confirmation

rules:
  - Charge must succeed before order is created
  - Guest checkout allowed — login not required
```

---

## Related

- [EMBER — Semantic Intent Language](https://phoenix.semanticintent.dev/ember/) — full language spec
- [@semanticintent/ember](https://www.npmjs.com/package/@semanticintent/ember) — parser and serializer
- [@semanticintent/phoenix-runtime](https://www.npmjs.com/package/@semanticintent/phoenix-runtime) — pipeline CLI

---

## Authoring grammar credit

TextMate grammar authored with [tmlanguage-syntax-highlighter](https://marketplace.visualstudio.com/items?itemName=RedCMD.tmlanguage-syntax-highlighter) by RedCMD.
