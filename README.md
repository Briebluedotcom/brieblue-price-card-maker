# brieblue-price-card-maker

Flyer in → print-ready price cards + a manifest out.

The design half of Brieblue's two-program price-card pipeline. The other
half is [brieblue-walmart-printer](https://github.com/Briebluedotcom/brieblue-walmart-printer),
which takes the manifest this program issues and turns it into a verified,
paid Walmart Photo order. The two programs never reach inside each other —
the **manifest is the whole contract**. The umbrella write-up lives in
[brieblue-walmart-playbook](https://github.com/Briebluedotcom/brieblue-walmart-playbook).

This program is platform-agnostic: its output could feed any print service.

**Status (Dec 1, 2026):** repo created from the approved two-program split
draft (Nov 30, 2026). The per-event build scripts it generalizes are in
production use (Muertos, Diwali v3, Esperanza, SAMA runs); generalizing
them into `make_cards.py` is the next step. Nothing here is claimed built
that isn't.

## Inputs

- Event flyer image (organizer email, IG post, owner's upload)
- Event name + dates
- Standing price sheet — prices are set once, not re-decided per event
- Print counts, decided HERE, at design time — never improvised at staging

## The locked format (proven across four events)

- Price sheets: 1170×1754 (4×6 portrait), two identical panels stacked
- Whole flyer, never cropped, scaled to panel height; price zone on a
  color sampled from the flyer itself
- Prices in Londrina Solid Black, warm cream
- Lineup: $8, $15, $30, $50, 3 FOR $20, 2 FOR $25, plain $20
- 2-up IG QR sheet (same panels) + full-page QR sign (1800×1200)

## Hard rules (each one is a scar)

- Whole flyer, no crop — a cropped version shipped once; the redo exists
  because of it
- Deal wording is never invented from a price — plain "$20," never
  "2 for $20"
- Design is LOCKED before a manifest is issued — a design change after
  staging kills the downstream cart
- Every sheet is visually viewed before the manifest is written

## Outputs

- The print JPGs
- `manifest.yaml` — see `manifest.example.yaml` in this repo for a real,
  filled manifest (the Nov 30, 2026 test order)

## Layout (planned)

```
brieblue-price-card-maker/
  README.md
  LICENSE            — Apache-2.0 (matches the other Brieblue repos)
  make_cards.py      — flyer + config → sheets + QR sign + manifest
  prices.yaml        — the standing price sheet, machine-readable
  manifest.example.yaml
  examples/
    sama-2026/       — flyer, config, outputs, manifest (a real run)
```

## License

Apache-2.0. See [LICENSE](LICENSE).
