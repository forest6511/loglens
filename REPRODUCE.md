# loglens の作られ方（再現ガイド）

この CLI は、書籍「Claude Codeで実践するLoop Agent」の題材として、
手動の対話開発から完全自律の spec-to-release まで、12段階で育てられました。
コードとテストはすべて Claude Code のループが書き、人間は仕様と判断だけを
担当しています。

## 現在の到達状態

- `count` / `alert` の2サブコマンド（レベル集計・しきい値監視）
- テスト 104 件・カバレッジ 99%・ruff クリーン
- 検証ゲート: Stop hook（`.claude/hooks/verify.sh`）+ prompt 型 README 検問
- レビュー: `.claude/agents/checker.md`（読み取り専用サブエージェント）
- 検証スキル: `.claude/skills/verify-loglens/`
- 保存済みワークフロー: `.claude/workflows/diff-review-per-file.js`
  （マージ前レビュー。`/diff-review-per-file` で再実行）
- CI: `.github/workflows/verify.yml`（pull_request → Agent SDK 検証ループ
  `verify_loop.py` + 決定的ゲート3点）
- 維持プロファイル: 無人運転・定期処理はテスト保護 deny つきで起動する

```bash
claude --settings .claude/settings.maintenance.json
```

## 検証コマンド

```bash
python3 -m pytest -q                                   # 104 passed
python3 -m ruff check .                                # All checks passed!
python3 -m pytest -q --cov=loglens --cov-fail-under=90 # 99%
```

## 章ごとの到達状態と再現手順

各章終了時点のスナップショットと、実測値つきの再現手順（プロンプト・
実行コマンド・コスト）は、書籍のサンプルリポジトリにあります。

https://github.com/forest6511/claude-code-loop-agent-samples

- ch01 手動の対話開発 → ch02 検証を渡す → ch03 Stop hook →
  ch04 Ralph loop → ch05 Maker-Checker → ch06 検証スキル →
  ch07 /goal → ch08 worktree 並列 → ch09 /loop と /schedule →
  ch10 Agent SDK + CI → ch11 運用と安全 → ch12 spec-to-release

各 `chNN/REPRODUCE.md` に、その章の実測ログと再現手順が記録されています。
