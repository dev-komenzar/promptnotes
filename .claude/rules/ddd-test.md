---
paths:
  - "**/*.{spec,test}.{ts,tsx}"
  - "**/tests.rs"
---

## テスト規約

- frontend のテストランナーは vitest
- Rust のテストランナーは `cargo test`。property test は proptest
- `describe` / `it` の最外殻に slice または scenario の ID を置く。例: `describe('slice:<slice-id>', ...)`
- Mock / fake は adapter 境界だけ。domain の純粋コードは実物を使う
- 副作用 (clock / fs 等) は引数か trait で渡し、domain に直書きしない
- UI の selector は `getByRole` / `getByLabelText` を第一に使う
- VO の構築は fast-check または proptest で境界を試す
