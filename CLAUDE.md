# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

素の HTML/CSS/JS だけで書かれた、個人開発アプリ4本の紹介ページ集。GitHub Pages の
legacy build（`main` ブランチのルートをそのまま配信）で https://nakakei6439.github.io/ に公開される。

ビルドもテストも依存関係もない。`.html` を直接編集し、push すれば本番に反映される。

## Commands

```bash
# ローカル確認（ビルド不要）
python3 -m http.server 8765
open http://localhost:8765/kondate-cart/

# OGP が JS なしで読めるか（クローラーと同じ条件での確認）
curl -s https://nakakei6439.github.io/kondate-cart/ | grep -E 'og:(title|description|image)"'

# 画像リンク切れの一括確認
for lang in ja en es fr de ko zh-Hans zh-Hant; do for n in 01 02 03 04 05 06; do
  curl -s -o /dev/null -w "$lang/$n %{http_code}\n" \
    "https://nakakei6439.github.io/kondate-cart/assets/screenshots/$lang/$n.png"
done; done

# GitHub Pages のビルド状況（push 後の反映確認。画像を多く足すと数分かかる）
gh api repos/nakakei6439/nakakei6439.github.io/pages/builds --jq '.[0].status'
```

## i18n アーキテクチャ

全ページ8言語対応（`ja` `en` `de` `es` `fr` `ko` `zh-Hans` `zh-Hant`）。
**全11ページが共通部品 `/assets/i18n.js` に統一済み。** 新しいページも同じ作法で書く。

### 1. 共通部品 `/assets/i18n.js`（移行先。新規はこれを使う）

ページ側は翻訳データ `var I18N = {…}` を持ち、末尾で `FGI18N.init(I18N)` を呼ぶだけ。

| 属性 | 差し込み先 |
|---|---|
| `data-i18n` | `textContent` |
| `data-i18n-html` | `innerHTML`（markup を含む文用） |
| `data-i18n-alt` | `img` の `alt` |
| `data-i18n-label` | `aria-label` |
| `data-i18n-src` | `img` の `src` |

`data-i18n-src` **だけは辞書を引かない**。値はパスそのもので、含まれる `{lang}` が現在の
言語コードに置換される（`./assets/screenshots/{lang}/01.png`）。8言語ぶんのパスを辞書に
並べずに済ませるための仕組み。

キーは **ドット区切りで入れ子をたどれる**（`hero.eyebrow`）。平坦なキーにドットは
現れないため、平坦な辞書と入れ子の辞書が混在していても壊れない。

ページが**自前の切替UIを持つ場合**は、その `<select>` に `data-i18n-switcher` を付ける。
部品はそれに接続し、`#fg-lang-switch` を注入しない。付け忘れると**切替UIが2つ出る**。
暗色テーマの `Code-Tweet/index.html` がこれを使っている。

`html:not(.i18n-ready) body { opacity: 0 }` を置いているページでは、適用完了後に部品が
`<html>` へ `i18n-ready` を付ける。この CSS が無いページには何の影響もない。

言語の判定順は `?lang=xx` → `localStorage("site-lang")` → `navigator.languages` → `en`。
`?lang=xx` で来た場合はその言語を保存する。旧キー `fg_lang` / `ct_lang` は初回に
`site-lang` へ自動移行し、旧キーは削除される。右上の切替プルダウン（`#fg-lang-switch`）は
部品側が自動で挿入するので、ページ側にUIを書かない。

### 2. 訳が一部の言語にしか無いとき

`kondate-cart/how-to-use.html` の `.step-hint` のように、日本語には補足があるが他言語には
無い項目がある。**キーを省略してはいけない。** 部品はキーが無い要素に触れないため、
直前に表示していた言語の文字がそのまま残る（日本語表示のあとフランス語に切り替えると、
その要素だけ日本語のままになる）。

訳が無い言語では **空文字 `""` を明示的に入れる**。空要素が余白だけ残る場合は
`.step-hint:empty { display: none; }` のように CSS で畳む。

### 現状の対応表

| ページ | i18n方式 | OGP |
|---|---|---|
| `index.html`（トップ） | **共通部品** | なし |
| `focus-gym/index.html` | **共通部品** | **英語で直書き済み** |
| `focus-gym/{privacy,terms,evidence}.html` | **共通部品** | なし |
| `kondate-cart/index.html` | **共通部品** | **英語で直書き済み** |
| `kondate-cart/privacy.html`（`privacy-policy.html` は転送のみ） | **共通部品** | なし |
| `{relaxwithme,scrollback}/index.html` | **共通部品** | 英語で直書き（画像なし） |
| `{relaxwithme,scrollback}/privacy.html` | **共通部品** | 英語で直書き（画像なし） |
| `kondate-cart/how-to-use.html` | **共通部品**（全文 `data-i18n-html`） | なし |
| `tabememo/index.html` | **共通部品** | **英語で直書き済み** |
| `tabememo/privacy.html` | **共通部品**（全文 `data-i18n-html`） | なし |
| `Code-Tweet/index.html` | **共通部品**（入れ子キー・全文 `data-i18n-html`・自前の切替UI） | **英語で直書き済み** |
| `Code-Tweet/{how-to-use,privacy-policy}.html` | 多言語化なし | なし |

全11ページが共通部品に統一済み。インライン実装は残っていない。

スクショ欄の実装例は `focus-gym/index.html`（8枚）と `kondate-cart/index.html`（6枚）。
どちらも `data-i18n-src` で言語連動し、`alt` は既存の機能名キーを流用している。

### 既存ページを共通部品へ移行するときの確認点

インライン実装はページごとに微妙に違う。移行前に必ず旧コードを読み、次を揃えること。

| 旧実装にありがちな差異 | 揃え方 |
|---|---|
| `document.title` を `dict.title` から取っている | 辞書のキー名を `pageTitle` に直す（訳文は不変） |
| `aria-label` を `data-i18n-aria` で差している | 属性名を `data-i18n-label` に直す |
| `data-i18n` に `innerHTML` を代入している | 訳文にリンクや `<strong>` が含まれる。属性名を `data-i18n-html` に直す。<br>`tabememo/privacy.html` は42箇所すべてがこれに該当した |
| ページ自身が `<select id="lang-select">` を持っている | markup と `.lang-select` の CSS を削除する。共通部品が `#fg-lang-switch` を注入するため、残すと切替UIが2つ出る |
| 8言語ぶんのHTMLを重複させて出し分けている | 1つの骨組みに集約する。`kondate-cart/how-to-use.html` がこれだった（1443行 → 843行）。<br>言語ごとに要素数が違うことがあるので、集約前に構造の差を必ず洗い出す |

大きな集約をしたときは、**旧版を残したまま新旧を並べて配信し、8言語ぶんの表示テキストを
機械的に突き合わせる**こと。`how-to-use.html` では隠し iframe で旧版を読み込み、
言語を切り替えながら `innerText` を比較して全8言語の一致を確認してから差し替えた。

`data-i18n` のまま移行すると、リンクが `&lt;a href=…&gt;` のように文字列として表示される。
移行後は必ずブラウザで `document.querySelectorAll('[data-i18n-html] a').length` を確認すること。

## OGP の方針

**OGP は `<head>` に英語で直書きし、JavaScript で書き換えない。**
クローラーは JS を実行しないため、JSで `og:` を差し替えても効果がないため。

閲覧者向けの表示（`<title>` や本文）は従来どおり言語で切り替わり、`og:` / `twitter:` だけが
英語で固定される、という住み分けにする。実装例は `kondate-cart/index.html` の `<head>`。

4アプリすべて対応済み。`Code-Tweet/index.html` は当初、日本語の `og:` を持ち、
インラインJSが言語切替のたびに `og:title` / `og:description` を書き換えていたが、
英語化のうえその書き換えを削除した。**同じ実装を復活させないこと。**

## 画像素材

元データはこのリポジトリにはなく、各アプリのソースリポジトリにある。
Web用に縮小・圧縮してから `<app>/assets/` 配下へ配置する。

| アプリ | 素材の場所（`~/Products/iOSApp/` 配下） |
|---|---|
| 献立カート | `KondateCart/resources/assets/appstore-screenshots/<lang>/1125x2436/`、`.../producthunt/en/` |
| フォーカスジム | `FocusGym/resources/assets/screenshots/ja/`、`FocusGym/resources/assets/producthunt/en/` |
| 食べメモ | `TabeMemo/resources/assets/store-1.6.1/out/<lang>/`（使い方ガイドの切り抜き元は同 `raw/iPhone/<lang>/`） |
| Code Tweet | `Code-Tweet/docs/ad-assets/*.png` |

```bash
# OGP画像: 2540x1520 の Product Hunt バナー -> 中央で切って 1200x630 へ
sips -c 1334 2540 <元画像> --out /tmp/og-crop.png
sips -z 630 1200 /tmp/og-crop.png --out <app>/assets/og.png

# スクリーンショット: 1125x2436 -> 幅600px（表示は200px幅なので3x相当）
sips -Z 1300 <元画像> --out <app>/assets/screenshots/<lang>/01.png

# 圧縮。必須。これを飛ばすとリポジトリが数十MB増える（26MB -> 4MB の実績）
# 対象は screenshots 配下と og.png に限る。assets 全体にかけないこと。
find <app>/assets/screenshots -name '*.png' -print0 \
  | xargs -0 -n1 pngquant --quality=60-88 --speed 1 --force --ext .png --skip-if-larger
pngquant --quality=60-88 --speed 1 --force --ext .png --skip-if-larger <app>/assets/og.png
```

`icon.png` にはかけないこと。パステル調のなめらかなグラデーションは256色に落とすと
バンディングが出る（`focus-gym/assets/icon.png` で実際に発生させ、revert した）。
写真やUIスクショは問題ないが、なめらかなグラデーションが主体の画像は目視で確認してから採用する。

中国語のフォルダ名は素材側が `zh-Hans（简体）` のようになっているが、URL に非ASCIIが
入らないよう `zh-Hans` / `zh-Hant` に正規化して配置する。

スクショは `data-i18n-src` で言語連動させるため、訪問者は表示中の言語の6枚しか
読み込まない。多言語化してもページの表示速度は変わらず、増えるのはリポジトリ容量だけ。

## 編集時の制約

- **`data-i18n` / `data-i18n-alt` が付いた本文は変更しない。** 既存の翻訳文はそのまま温存する。
  新しいキーが必要になったら、まず既存の辞書や他ページに使える訳語がないか探すこと
  （`screenshotsLabel` は `focus-gym/index.html` の8言語ぶんを流用した実績がある）。
- 既存の配色・トーン・レイアウトは維持する。スクショ欄の体裁は `focus-gym/index.html` の
  `.screenshots`（横スクロール、`img` は幅200px）に合わせる。
- 翻訳データ `var I18N = {…}` の言語キーの並び順はページごとに違う。行番号で挿入する
  スクリプトを書くときは、必ず挿入前に `assert` で対象行を検証すること。

## リリース手順

`~/.claude/CLAUDE.md` のルールにより、**push の前に `README.md` を更新する**。
README は Code Tweet（https://code-tweet.vercel.app/）が宣伝素材を生成する入力になるため、
古いままだと生成物も古くなる。「push 後に README を直す」は不可。

README 更新 → commit → push の順。push すると GitHub Pages に即座に公開される。
