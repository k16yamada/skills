# k16yamada/skills

開発・設計・調査・UI/UX・動画制作・日本語推敲の厳選 **32 スキル** と、Google コネクタプラグイン付属スキルを上書き無効化する **6 スタブ**（計 **38 スキル**）、さらにセットでコピーして使える共通 **`AGENTS.md`** をまとめた Public リポジトリです。

## 構成

- `skills/<skill-name>/` — 厳選 32 スキル本体 + Google コネクタ BAN 上書きスタブ 6 種（計 38 スキル、各ディレクトリ直下に `SKILL.md` を配置）
- `AGENTS.md` — スキル一式とセットで導入先リポジトリへコピーして使える共通エージェント規約テンプレート
- `skills-lock.json` — 外部配布元 28 スキル分の出典記録（`source` / `commit` / `computedHash`）

## 厳選 32 スキル一覧

| スキル名 | カテゴリ / 概要 | 配布元 / 備考 |
| --- | --- | --- |
| `apple-design` | UI・モーション / Apple 風の流体モーション・ジェスチャー・質感設計 | `emilkowalski/skills` |
| `architect` | 設計 / 実装前の型・シグネチャ・モジュール構造設計 | `backnotprop/pstack` |
| `ask-sonner` | UI ライブラリ / React トーストライブラリ Sonner の導入・活用・トラブル対応 | `emilkowalski/skills` |
| `benchmark-checklist` | 性能計測 / ベンチマーク結果の妥当性・再現性・ボトルネック検証 | `backnotprop/pstack` |
| `blast-radius` | 品質・検証 / 変更の影響範囲をコード外まで調査し、安全性を実コードで検証 | `backnotprop/pstack` |
| `break-ui` | UI 検証 / 極端なデータ（長文・ゼロ件・絵文字等）で UI の崩れを検出 | `emilkowalski/skills` |
| `correct` | 品質改善 / エージェントの繰り返しミスを構造・型・lint・テストで再発防止 | `backnotprop/pstack` |
| `create-verification-skill` | 検証 / リポジトリ固有のユーザー操作ベース検証スキルを生成 | `backnotprop/pstack` |
| `emil-design-eng` | UI 仕上げ / コンポーネント設計・マイクロインタラクション・細部の品質向上 | `emilkowalski/skills` |
| `engineering-principles` | 原則 / 設計・型安全性・デバッグ・リファクタ・テスト・実行規律の統合原則 | **手元フォーク**（`backnotprop/pstack` の `principle-*` 24 スキルを統合） |
| `filming-software` | 動画制作 / ソフトウェアのデモ動画・撮影・端末フレーム描画・ffmpeg 出力 | **手元フォーク**（`ibelick/skills` の 3 スキルを統合） |
| `fix-layout-shift` | UI 修正 / フォント・画像・データ読込に伴うレイアウトシフトの特定と修正 | `emilkowalski/skills` |
| `how` | 調査 / 既存コードの挙動解説および配置・責務・レイヤー判断 | `backnotprop/pstack` |
| `imozuru` | 調査 / 一次資料（論文・記事・動画字幕）の芋づる式収集・学術7DB横断検索・書誌出力・RSS ウォッチ（3ギア構成） | **手元フォーク**（`MaryCache/imozuru` v3.1.0 `e9088064ea` を 2026-12-22 に再統合、`contexts`・`related`・`scripts/test_chain.py` を保持） |
| `impeccable` | UI/UX / Web・アプリ UI の設計、批評、監査、仕上げ、アクセシビリティ改善 | `pbakaus/impeccable` |
| `interrupt-ui` | モーション / アニメーションの途中割り込み・連打時の挙動検証と修正 | `emilkowalski/skills` |
| `landing-page-design` | LP 設計 / 高 CV ランディングページの構成、レイアウト、コピー、SEO、造形規約 | `elayadesign/ai-design-skills` |
| `learn-taste` | デザイン規約 / セッション内のデザイン指摘を `DESIGN.md` 等へルール化 | `emilkowalski/skills` |
| `logo-design` | ブランド / ロゴ・ブランドマーク設計（SVG ライブラリ同梱） | `kaankiziltug/logo-design-skill` |
| `maintain-verification-skill` | 検証保守 / プロジェクト固有の検証スキルと機能マップを実態に同期 | `backnotprop/pstack` |
| `mobile-native` | モバイル Web / スマホでネイティブアプリのように動かす CSS・メタ設定指針 | `emilkowalski/skills` |
| `pick-ui-library` | 選定 / 厳選リストからのフロントエンド UI ライブラリ選定 | `emilkowalski/skills` |
| `prototype` | プロトタイプ / UI の異なる複数案をピッカー付きで並列実装・比較 | `emilkowalski/skills` |
| `security-audit` | セキュリティ / コードベース・API・CLI・依存関係の脆弱性レビュー・監査 | `cloudflare/security-audit-skill` |
| `taste-copywriting` | コピー / LP・プロダクト・ボタン・エラー・ダッシュボードの自然な文言作成 | `Leonxlnx/taste-skill` |
| `tdd` | テスト / 明示依頼時または安価なテスト対象がある場合の TDD・回帰テスト | `backnotprop/pstack` |
| `teach` | 解説 / `how` と `why` を組み合わせて実装と背景をわかりやすく説明 | `backnotprop/pstack` |
| `typescript-best-practices` | TypeScript / `.ts`・`.tsx` 読解・編集時のベストプラクティス | `backnotprop/pstack` |
| `unslop-anything` | UI 改善 / AI 生成風・テンプレート感のある UI/UX の検出と改善 | `erkamyaman/unslop-anything` |
| `web-motion` | モーション / Web アニメーション・振付・ジェスチャー・性能・監査・削減の統合 | **手元フォーク**（`emilkowalski/skills` の Web モーション関連 9 スキルを統合） |
| `why` | 調査 / 設計理由・選定背景・リグレッション・トレードオフの根拠付き調査 | `backnotprop/pstack` |
| `yomiyasu` | 日本語推敲 / 明示的に呼ばれたときの日本語文章の推敲 | `nanaism/yomiyasu` |

> **手元フォークに関する注記**  
> `engineering-principles`・`filming-software`・`imozuru`・`web-motion` の 4 スキルは、配布元からの独自統合・改変版のため `skills-lock.json` には掲載していません。導入先リポジトリの `AGENTS.md` / `DESIGN.md` が常に優先します。  
> `imozuru` は 2026-12-22 に `MaryCache/imozuru` v3.1.0（commit `e9088064ea1ad4bd714d65791c9619a1a856e14b`、学術7DB横断検索 `scholar.py`・書誌/PRISMA-S出力 `biblio.py`・本人契約ベース取得 `access.py`・3ギア構成等）をベースに再統合し、手元拡張（`chain.py` の `contexts`・`related`、`scripts/test_chain.py`）を保持しています。

## Google コネクタ BAN 上書きスタブ 6 種

`~/.gemini/config/plugins/<name>/skills/` 配下のプラグイン付属スキルを上書きし、参照・読取を禁止するための軽量スタブです（特定のフックやプロジェクト固有ツールへの依存は含めず、汎用規約として記述しています）。

| スキル名 | 概要 |
| --- | --- |
| `gcalendar` | プラグイン付属スキル BAN（仕様は `gcalendar --help` のみ参照） |
| `gdocs` | プラグイン付属スキル BAN（仕様は `gdocs --help` のみ参照） |
| `gdrive` | プラグイン付属スキル BAN（仕様は `gdrive --help` のみ参照） |
| `gmail` | プラグイン付属スキル BAN（仕様は `gmail --help` のみ参照） |
| `gsheets` | プラグイン付属スキル BAN（仕様は `gsheets --help` のみ参照） |
| `gslides` | プラグイン付属スキル BAN + `gslides mutate` 全ロール禁止（閲覧・確認のみ `gslides readonly --help` 参照、制作は各プロジェクトの正本パイプラインへ誘導） |

## 導入方法

### 1. `AGENTS.md` とスキル一式をセットでコピー

本リポジトリをクローンし、導入先プロジェクトへ `skills/`・`skills-lock.json`・`AGENTS.md` をセットでコピーします。

```bash
git clone --depth 1 https://github.com/k16yamada/skills.git /tmp/k16yamada-skills
mkdir -p /path/to/target-repo/.agents/skills
cp -r /tmp/k16yamada-skills/skills/* /path/to/target-repo/.agents/skills/
cp /tmp/k16yamada-skills/skills-lock.json /path/to/target-repo/skills-lock.json
cp /tmp/k16yamada-skills/AGENTS.md /path/to/target-repo/AGENTS.md

# 個別コピー（例: impeccable と yomiyasu のみ）
cp -r /path/to/skills/skills/impeccable /path/to/skills/skills/yomiyasu /path/to/target-repo/.agents/skills/
```

### 2. `rsync` で同期

更新を繰り返し反映する場合は `rsync` が便利です。

```bash
rsync -av --exclude='__pycache__' --exclude='.yomiyasu' \
  /path/to/skills/skills/ /path/to/target-repo/.agents/skills/
```

### 3. `npx skills add` を使う場合

外部配布元のある 28 スキルを個別に取得したい場合は `skills-lock.json` の `source` を参照して `npx skills add` を実行できます。

```bash
# 例: backnotprop/pstack / emilkowalski/skills / nanaism/yomiyasu
npx skills add backnotprop/pstack -a universal claude-code -s '*' -y
npx skills add emilkowalski/skills -a universal claude-code -s '*' -y
npx skills add nanaism/yomiyasu -a universal claude-code -s '*' -y
```

> **注意**: `npx skills add` で配布元から入れ直すと、手元フォーク 4 スキル（`engineering-principles`, `filming-software`, `imozuru`, `web-motion`）の独自統合・追加機能や本リポジトリの選定サブセット構成が上書きされる場合があります。そのまま再利用したい場合は、本リポジトリの `skills/` と `AGENTS.md` をセットでコピーしてください。

### 4. Claude Code 用リンク（任意）

`.claude/skills/` から参照する構成のリポジトリでは、必要に応じてシンボリックリンクを作成してください。

```bash
ln -s ../../.agents/skills/<skill-name> /path/to/target-repo/.claude/skills/<skill-name>
```
