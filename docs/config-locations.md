# 設定ファイルの置き場所（チーム共有 / 個人用）

「この設定、どこに書くんだっけ？」用の早見表。
出典：Claude Code 紹介動画のスライド「Share with your team」（どの動画かは未確認）。

## 早見表

| 種類 | Enterprise（組織で共有） | Global（自分だけ・全プロジェクト） | Project（チームで共有・git 管理） | Project（自分だけ） |
|---|---|---|---|---|
| メモリ | `/Library/Application Support/ClaudeCode/CLAUDE.md` | `~/.claude/CLAUDE.md` | `CLAUDE.md` | `CLAUDE.local.md` |
| スラッシュコマンド | - | `~/.claude/commands/` | `.claude/commands/` | - |
| 権限（permissions） | `/Library/Application Support/ClaudeCode/policies.json` ※ | `~/.claude/settings.json` | `.claude/settings.json` | `.claude/settings.local.json` |
| MCP サーバー | - | `claude mcp add`（user スコープ） | `.mcp.json` | `claude mcp add`（local スコープ） |

※ Enterprise 欄のパスは macOS の例。

## 覚え方

- **`.local` が付くものは自分だけ** → git に入れない（`.gitignore` に追加）。
- **`~/.claude/` は全プロジェクト共通の個人設定**。
- **リポジトリ直下 / `.claude/` はチーム共有** → git にコミットして共有する。

## よく使う操作

```bash
# MCP サーバーをチーム共有で追加（.mcp.json に書かれる）
claude mcp add <name> --scope project -- <command> [args...]

# 自分だけ・このプロジェクトだけ（デフォルト）
claude mcp add <name> -- <command> [args...]

# 自分だけ・全プロジェクト
claude mcp add <name> --scope user -- <command> [args...]
```

- メモリに素早く追記：プロンプト先頭に `#` を付けて入力すると、どのメモリファイルに保存するか選べる。
- スラッシュコマンド：`.claude/commands/foo.md` を置くと `/foo` で呼べる（`$ARGUMENTS` で引数を受け取れる）。

## 補足（スライドとの差分）

- スライドの `.mpc.json` は誤記で、正しくは **`.mcp.json`**。
- 新しいバージョンでは、Enterprise の権限ポリシーのファイル名は `managed-settings.json` になっている。
- スラッシュコマンドは、現在は Skills（`.claude/skills/<name>/SKILL.md`）としても作れる。
