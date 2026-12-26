# css-browser-bugs

ブラウザの CSS のバグを調べた記録です。1件ごとに次のことを残します。

- 最小のテストケース
- 仕様に照らした判断
- 各ブラウザで確かめた結果
- 既存の報告を探した検索の記録

既存の報告がなければ、英語の報告文の下書きも残します。

## 対象のエンジンと報告先

| エンジン | 主なブラウザ | 報告先 |
|---|---|---|
| WebKit | Safari | [WebKit Bugzilla](https://bugs.webkit.org/) |
| Gecko | Firefox | [Mozilla Bugzilla](https://bugzilla.mozilla.org/) |
| Blink | Chrome、Edge | [Chromium Issue Tracker](https://issues.chromium.org/) |

仕様の議論は [w3c/csswg-drafts](https://github.com/w3c/csswg-drafts/issues) で、テストの結果は [wpt.fyi](https://wpt.fyi/) で確かめます。

## ディレクトリの構成

```text
bugs/<slug>/
  README.md               調査の記録（日本語）。frontmatter に状態とリンクを書く
  repro.html              テストケース（外部の資源を読まない単体の HTML）
  report.<engine>.en.md   報告文の下書き（英語）。新しく報告するときだけ作る
templates/                上の3つの雛形（scripts/new-bug.mjs と scripts/new-report.mjs が埋める）
scripts/                  検索、バージョンの取得、一覧の生成に使うスクリプト（Node.js、依存なし）
.githooks/pre-commit      コミットする行に、ローカルの絶対パスやメールアドレスがないかを確かめるフック
```

複製したら、`npm run hooks` を1回実行してフックを有効にします。

テストケースは GitHub Pages で公開し、報告文からその URL を示します。

## 状態の値

`README.md` の frontmatter に、エンジンごとに `status.webkit`、`status.gecko`、`status.blink` を書きます。

GitHub は frontmatter を YAML として読み、読めないときは表の代わりにエラーを表示します。そのため、`@` や `-` などの記号で始まる値と、`: ` や ` #` を含む値は `"..."` で囲みます（まだ確かめていない状態も `"-"` と書きます）。囲み忘れがあると、`npm run index` が警告を出します。

| 値 | 意味 |
|---|---|
| `-` | まだ確かめていない |
| `investigating` | 調査中 |
| `not-affected` | このエンジンでは期待どおりに動く |
| `not-a-bug` | 仕様どおり（仕様が UA に任せている挙動を含む） |
| `unsupported` | 機能が未実装、または既定で無効 |
| `cannot-reproduce` | 最新版と先行版で再現しない |
| `duplicate` | 既存の報告がある（`links.<engine>` にその URL） |
| `drafted` | 報告文の下書きができた |
| `reported` | 報告した（`links.<engine>` にその URL） |
| `fixed` | 修正された（直ったバージョンを `README.md` の結論に書く） |

## 一覧

`node scripts/build-index.mjs` で、各件の frontmatter から作り直します。

<!-- index:start -->
| 件 | WebKit | Gecko | Blink | 更新 |
|---|---|---|---|---|
| [アンカーで配置した ::after のトランジションが、元の要素に :has() の規則が当たると始まらない](bugs/anchor-pseudo-transition-has-originating/) | reported [1](https://bugs.webkit.org/show_bug.cgi?id=332060) | unsupported | not-affected | 2026-11-25 |
| [チェックボックスとラジオボタンの aspect-ratio が守られず、潰れる](bugs/checkbox-radio-aspect-ratio-collapses/) | reported [1](https://bugs.webkit.org/show_bug.cgi?id=333010) | not-affected | not-affected | 2026-11-25 |
| [corner-shape: squircle の要素が一定の高さを超えると、枠が崩れ、overflow: clip の中身が描画されない](bugs/corner-shape-tall-box-not-painted/) | not-affected | unsupported | reported [1](https://issues.chromium.org/issues/600731072) | 2026-12-26 |
| [content-visibility を hidden へ transition させると、始めから中身が描画されない（::details-content の閉じるアニメーション）](bugs/details-content-visibility-transition-hides-early/) | reported [1](https://bugs.webkit.org/show_bug.cgi?id=332674) | not-affected | not-affected | 2026-11-24 |
| [段組みの2段目にある絶対配置の要素が、段に分ける前の位置に置かれて下にずれる](bugs/multicol-abspos-static-position-unfragmented/) | duplicate [1](https://bugs.webkit.org/show_bug.cgi?id=137506) | not-affected | not-affected | 2026-11-25 |
| [progress() に長さを渡して未登録のカスタムプロパティに入れ、calc() で使えるか（対応状況の確認）](bugs/progress-function-length-custom-property/) | not-affected | not-affected | not-affected | 2026-11-25 |
| [::-moz-range-thumb に指定した anchor-name で、アンカーにならない](bugs/range-thumb-anchor-name/) | not-affected | duplicate [1](https://bugzilla.mozilla.org/show_bug.cgi?id=1993699) | not-affected | 2026-11-24 |
| [reading-flow の中の popover から Tab で出ると、開いたボタンの後ろの要素を飛ばす](bugs/reading-flow-popover-focus-skips-after-invoker/) | unsupported | unsupported | reported [1](https://issues.chromium.org/issues/590893467) | 2026-11-27 |
| [@scope の中で ::details-content に指定したスタイルが描画されない](bugs/scope-details-content-transition/) | not-affected | duplicate [1](https://bugzilla.mozilla.org/show_bug.cgi?id=2063991) | not-affected | 2026-11-24 |
| [style 要素の @scope で、暗黙の範囲の起点の a に :any-link:hover が当たらない](bugs/scope-implicit-root-any-link-hover/) | cannot-reproduce | not-affected | not-affected | 2026-11-18 |
| [縦書きで scrollIntoView() の block と inline が、横書きの向きとして扱われる](bugs/scroll-into-view-vertical-block-start/) | not-affected | fixed [1](https://bugzilla.mozilla.org/show_bug.cgi?id=1789464) [2](https://bugzilla.mozilla.org/show_bug.cgi?id=1699045) | not-affected | 2026-11-24 |
| [和文の text-wrap: pretty が、balance のように各行を短く揃えて折り返す](bugs/text-wrap-pretty-cjk-balances/) | reported [1](https://bugs.webkit.org/show_bug.cgi?id=332074) | unsupported | not-affected | 2026-11-21 |
| [startViewTransition() の types と :active-view-transition-type() が使えるか（対応状況の確認）](bugs/view-transition-types-support/) | not-affected | not-affected | not-affected | 2026-11-25 |
<!-- index:end -->

## ライセンス

[CC0 1.0](LICENSE)。テストケースは、web-platform-tests やブラウザの回帰テストにそのまま使えます。
