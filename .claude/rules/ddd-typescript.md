---
paths:
  - "apps/*/src/**/*.ts"
---

## モジュール構造

- frontend の実装は `apps/promptnotes/src/` に置く
- Bounded Context の TS 実装は `apps/promptnotes/src/lib/<bc>/` に置く
  - `slices/<slice-id>/` が use case 単位
- UI の page は `apps/promptnotes/src/ui-page/`、widget は `apps/promptnotes/src/ui-widget/`
- route は `apps/promptnotes/src/routes/`

## Rust

- backend は `apps/promptnotes/src-tauri/src/<bc>/`
  - `shared/`: BC 共有の型、port、adapter
  - `slices/<slice>/`: use case。`commands.rs` が Tauri command の公開面
- Value Object は newtype と構築関数で守る
- ドメインエラーは `thiserror` で書く
- 副作用 (fs / clock 等) は trait か引数で渡す

## 禁止事項

- `.ori/` 配下へ production コードを置かない
- slice の外から、別 slice の内部実装を直に import しない
