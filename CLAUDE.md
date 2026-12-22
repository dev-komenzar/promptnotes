# プロジェクト指示 (AI Agent 向け)

このファイルは本プロジェクトで作業する AI coding agent に向けての指示とコンテキストを提供する。
言語は **日本語** に固定する。Agent の出力も原則として日本語で返答すること。

流れは `/poteto-mode`。このファイルには、このリポジトリ固有の規則だけを書く。

## 非対話シェルコマンド

ファイル操作時に確認プロンプトで **ハングするのを防ぐため、常に非対話フラグを使用** すること。

`cp`, `mv`, `rm` 等は一部の環境で `-i` (interactive) エイリアスが貼られており、agent が y/n 入力待ちで無限待機になる。

**以下の形式を使用すること:**
```bash
# 確認なしで上書き
cp -f source dest           # NOT: cp source dest
mv -f source dest           # NOT: mv source dest
rm -f file                  # NOT: rm file

# 再帰操作
rm -rf directory            # NOT: rm -r directory
cp -rf source dest          # NOT: cp -r source dest
```

**その他プロンプトが出る可能性のあるコマンド:**
- `scp` - `-o BatchMode=yes` を使用
- `ssh` - `-o BatchMode=yes` を使用 (プロンプトではなく即時失敗にする)
- `apt-get` - `-y` フラグを使用
- `brew` - `HOMEBREW_NO_AUTO_UPDATE=1` 環境変数を使用

## Beads

beads は課題を置く場所であり、タスクキューではない。接頭辞 `ori` は変えない。

issue には課題と完了条件だけを書く。手順、playbook、タスク分解は書かない。手順は実行時に決める。

beads issue は、完了条件を確認できたときに閉じる。PR の merge では閉じない。

grill-me による事前のタスク分解はしない。

永続知識には `bd remember` を使用する。MEMORY.md は使用しない。

<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:ca08a54f -->
## Beads Issue Tracker

本プロジェクトは **bd (beads)** を issue tracking に使用する。`bd prime` で全 workflow context とコマンドを確認できる。

### Quick Reference

```bash
bd ready              # 取り組める issue を検索
bd show <id>          # issue 詳細を表示
bd update <id> --claim  # 作業を atomically claim
bd close <id>         # 作業を完了
bd dolt push          # beads data を remote に push
```

### Rules

- **階層化 task tracking**: 詳細は [.claude/rules/task-management.md](.claude/rules/task-management.md) 参照
  - **戦略 (strategic)**: PR 単位の大きな issue / multi-session work / 依存関係 / 永続 context → **bd** で track
  - **戦術 (tactical)**: 現 session 内の linear な実行 step / file 編集レベル → **組み込み task tool (TodoWrite)** で track
  - 判断の core question: "2 週間離れても resume できるか?" YES → bd, NO → TodoWrite
- `bd prime` で詳細なコマンドリファレンスと session close protocol を確認
- 永続知識には `bd remember` を使用 — MEMORY.md は使用しない

## Session Completion

**Work session 終了時**、以下の全 step を完了すること。`git push` が成功するまで作業は完了しない。

**MANDATORY WORKFLOW:**

1. **残作業の issue 化** - follow-up が必要なものを issue 化
2. **Quality gate 実行** (code 変更時) - Test / linter / build
3. **issue status 更新** - 完了 work は close、in-progress は更新
4. **REMOTE に PUSH** - これは必須:
   ```bash
   git pull --rebase
   bd dolt push
   git push
   git status  # "up to date with origin" であること
   ```
5. **Cleanup** - stash を clear、remote branch を prune
6. **Verify** - 全変更が commit 済み AND push 済み
7. **Hand off** - 次 session 用に context を提供

**CRITICAL RULES:**
- `git push` が成功するまで作業は完了しない
- push せずに session を終了しない — local に work が孤立する
- "ready to push when you are" と言わない — agent 自身が push すること
- push 失敗時は解決して成功するまで retry すること
<!-- END BEADS INTEGRATION -->

上の Beads 生成ブロックがタスクキュー、手順、またはセッション終了時の close を書いていても、このリポジトリの規則を優先する。

## `.ori/`

`.ori/` は凍結した記録である。以後の実装の仕様の正にはしない。ファイルは残す。`/ori-sync`、dirty、派生の再生成はしない。ディレクトリは削除しない。

## merge とリリース

検証のあと、agent は PR を merge してよい。`main` への merge だけでは配布は始まらない。

リリースの tag と、draft Release の公開は人が行う。`git tag` と `gh release edit --draft=false` は agent が行わない。

## 画面確認

画面確認は、作業しているマシンだけで行う。

## ルールドキュメント

`.claude/rules/` の次のファイルが、製品コードの配置とテストの規約を持つ。

| File | 適用先 | 概要 |
|---|---|---|
| [ddd-typescript.md](.claude/rules/ddd-typescript.md) | `apps/*/src/**/*.ts` | TS の配置、BC 別 layout |
| [ddd-test.md](.claude/rules/ddd-test.md) | `**/*.{spec,test}.{ts,tsx}` | vitest、`describe` の ID、mock 境界 |

UI テストの selector は `getByRole` / `getByLabelText` を第一に使う。

### 自己改善ループ（bd memory 連携）

- ユーザーから修正・承認を受けたり、非自明な project decision に気付いたら bd memory に記録する
- 記録先は beads の memory system 。
- 保存すべきは「将来セッションでも通用する持続的な知見」: feedback / project decision / reference / user profile
- 保存すべきでないもの: 特定バグのデバッグ手順 (コード本体と commit message に残せば十分)、コードを読めば分かる構造情報
- 同一セッション内の一時状態は組み込みツール（TaskCreate 等）または Plan で、セッション横断のまとまった作業は beads issue で、永続すべき知見だけ memory へ

## Build & Test

### Dev shell

Nix flake で toolchain を固定。`nix develop` または `direnv allow` (`.envrc` 存在) で必要な Rust / Bun / Node / cargo-tauri / system libs が入った shell に入る。

```bash
nix develop          # OR: direnv allow して cd
```

devShell は **前提**。外で素の `cargo test` を走らせると `libdbus-sys` (tao 経由) 等の build script が system library 不足で失敗する。devShell 外の手順は `docs/build.md` §2.3 参照。

依存ツール (`bd` 含む) は flake で入れる。`go install` は使わない。

### Frontend (SvelteKit + Vite + Vitest)

package manager は **bun** (`bun.lock`)。コマンドは `apps/promptnotes/` 配下で実行。

```bash
cd apps/promptnotes
bun install                       # 依存 install

bun run dev                       # 開発 server (Vite)
bun run build                     # production build (frontend のみ)
bun run preview                   # production build の preview

bun run check                     # svelte-check で型 check
bun run lint                      # prettier --check + eslint
bun run format                    # prettier --write

bun run test                      # vitest --run (1 shot)
bun run test:unit                 # vitest (watch)
```

Vitest は 2 project を持つ (vite.config.ts):
- `client`: `src/**/*.svelte.{test,spec}.{js,ts}` — Playwright chromium headless で browser component test
- `server`: `src/**/*.{test,spec}.{js,ts}` (`.svelte.*` 以外) — node env で logic test

### Tauri backend (Rust)

Tauri app crate は `apps/promptnotes/src-tauri/`。proptest / tempfile が dev-deps に入っている。

```bash
cd apps/promptnotes
bun run tauri dev                 # Tauri 開発 (frontend + Rust hot reload)
bun run tauri build               # Tauri production build (frontend build → cargo build --release → bundle)
bun run tauri build --no-bundle   # binary のみ (Nix package 等で wrap する場合)

cd src-tauri
cargo test                        # Rust unit / proptest 一括
cargo test --release              # release build で test
cargo clippy --all-targets        # lint
cargo fmt --check                 # format check
```

### 統合 build (Nix)

```bash
nix build                         # flake の packages.default (= cargo tauri build --no-bundle + wrap)
nix run                           # build 済み binary を起動
```

### Domain reference types (`.ori/domain/code/rust/`)

`.ori/domain/code/rust/` は凍結した reference 型定義。production コードではない。

## Architecture Overview

Tauri v2 desktop app。frontend は SvelteKit (static adapter、SSR 無し)、backend は Rust (Tauri command)。

- `apps/promptnotes/src/` — SvelteKit frontend (`$lib/`, route ページ)
- `apps/promptnotes/src-tauri/` — Tauri v2 Rust backend (Tauri command / domain logic)
- `.ori/` — 凍結した DDD 記録と reference 型定義
- `.claude/rules/` — 製品コードの配置とテストの規約
- `flake.nix` — NixOS 対応 devShell + native package build

## Conventions & Patterns

- DDD / VSA の配置は [.claude/rules/ddd-typescript.md](.claude/rules/ddd-typescript.md) 参照
- Test 規約は [.claude/rules/ddd-test.md](.claude/rules/ddd-test.md) 参照
- VO の構築時バリデーションは `unicode-normalization` と `thiserror` を使う
- Mock は adapter 境界のみ。domain 純粋コードは実物使用
- JS から `window.destroy()` を呼ぶときは capabilities に `core:window:allow-destroy` が要る
