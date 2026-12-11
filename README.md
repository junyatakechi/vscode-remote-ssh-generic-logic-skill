# vscode-remote-ssh-generic-logic-skill

VS Code の Remote-SSH でリモートのホストにつなぐときの、一般的な判断を持つロジックスキル。
Windows のホストにつなぐときの設定と、つながらないときに原因をどこで見て、ログのどの行を読むかを答える。

## 必要なもの

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) か [Codex](https://developers.openai.com/codex)
- VS Code と、拡張機能 Remote - SSH

## インストール

プロジェクトのフォルダで、Claude Code では `.claude/skills/` に、Codex では `.agents/skills/` にクローンする。

```bash
git clone https://github.com/junyatakechi/vscode-remote-ssh-generic-logic-skill.git .claude/skills/vscode-remote-ssh-generic-logic-skill
```

## セットアップ

なし。

## 使い方

主に、アプリケーションスキルから呼ばれる。
直接聞くときも、`/vscode-remote-ssh-generic-logic-skill` で名前を指名する。指名しないと、このスキルは読み込まれない。Codex では、例の `/` を `$` に替えて指名する。

- 「/vscode-remote-ssh-generic-logic-skill Windows の PC につなぐ設定をして」
- 「/vscode-remote-ssh-generic-logic-skill Could not establish connection と出てつながらない」
