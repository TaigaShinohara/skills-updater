# skills-updater

TaigaShinohara が作って GitHub に上げているスキルを、どのAIコーディングツール（Claude Code / Codex / Cursor など）からでも **1行で導入・最新化** するためのスクリプト置き場。

## 使い方（導入も更新も同じ1行）

```bash
curl -fsSL https://raw.githubusercontent.com/TaigaShinohara/skills-updater/main/update-skills.sh | bash
```

- 初回：対象リポジトリを `~/.taiga-skills-src` に clone し、スキルを `~/.claude/skills` にコピー
- 2回目以降：clone を pull で最新化してからコピーし直すので、**同じ1行で常に最新**になる
- 置き場を変えたい場合：`SKILLS_DIR=~/.codex/skills bash update-skills.sh`（環境変数で指定）

## 対象（16リポジトリ・21スキル）

| リポジトリ | スキル |
|---|---|
| concept-driven-ux-skill | concept-driven-ux-improvement-skill / experience-balance-review-skill / design-independent-review-skill |
| mobile-onboarding-design-skill | mobile-onboarding-design-skill |
| meaningful-app-ui-design-skill（非公開） | meaningful-app-ui-design-skill |
| store-submission-skill | store-review-readiness-skill / store-listing-assets-skill / store-submission-workflow-skill / store-rejection-check-skill |
| app-i18n-localization-skill | app-i18n-localization-skill |
| simple-glass-ui-skill | simple-glass-ui-skill |
| material-design-3-ui-skill | material-design-3-ui-skill |
| agent-friendly-app-design-skill | agent-friendly-app-design-skill |
| external-reason-motivation-review-skill | external-reason-motivation-review-skill |
| minimal-information-design-skill | minimal-information-design-skill |
| pleasant-motion-skill | pleasant-motion-skill |
| yohaku-ui-design-skill | yohaku-ui-design-skill |
| flowing-light-design-skill | flowing-light-design-skill |
| android-new-app-setup-skill | android-new-app-setup-skill（Android 専用） |
| apple-hig-ios-design-skill | apple-hig-ios-design-skill（iOS 専用） |
| game-improvement-essence-skill | game-improvement-essence-skill |

- 命名規則：単語の区切りは `-`、末尾は `-skill`、名前から用途が分かること。
- 旧名からの移行：スキル名の統一で旧名（`pleasant-motion`、`store_listing_pack` など）が改名された。更新時に、新名が入っていて旧名の `SKILL.md`（`name:` が旧名のまま）が残っている場合に限り、旧名のフォルダを自動で削除する（同じスキルが2つ並ぶのを防ぐ。他のフォルダは触らない）。
- meaningful-app-ui-design-skill は非公開リポジトリ。gh CLI で本人のアカウントにログイン済みの環境なら自動で取得でき、できない場合はその旨を表示して他だけ進める。
- スキルの使い方は各 SKILL.md が正本。ストア提出の確定・支払い・規約同意は本人の明示承認が必要で、鍵類（署名鍵・証明書秘密鍵・APIキー）は扱わない、という約束は各スキル側の指示に従うこと。
