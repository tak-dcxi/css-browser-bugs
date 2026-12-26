---
title: "corner-shape: squircle の要素が一定の高さを超えると、枠が崩れ、overflow: clip の中身が描画されない"
slug: corner-shape-tall-box-not-painted
created: 2026-12-26
updated: 2026-12-26
features: corner-shape, border-radius, overflow
status.webkit: not-affected
status.gecko: unsupported
status.blink: reported
links.webkit:
links.gecko:
links.blink: https://issues.chromium.org/issues/600731072
links.spec: https://drafts.csswg.org/css-borders-4/#corner-shape-rendering
---

# corner-shape: squircle の要素が一定の高さを超えると、枠が崩れ、overflow: clip の中身が描画されない

## 症状

行の多い一覧を枠で囲んだ画面で、一覧が空に見える不具合として見つけた。枠の要素に `border-radius: 12px`、`corner-shape: squircle`、`overflow: clip` を指定していて、Chrome で行が増えて枠が高くなると、中身が描画されなくなった。

テストケースで確かめた症状は次のとおり。

- 枠線が、指定した 1px ではなく太い帯になる。Chrome 159 では上と左右に帯が出て、Canary 162 では箱の内側全体が枠の色で塗られる。
- `overflow: clip` か `overflow: hidden`、`overflow: auto` を付けると、中身が左上の角の小さな三角の部分にしか描かれない。`overflow` が `visible` なら中身は描かれるが、枠の帯は同じ高さの範囲で出る。

枠線と `overflow` の切り抜きは、どちらも内側の輪郭（inner contour）で決まる。どちらも左上の角だけが残った形になるので、内側の輪郭の計算の結果が、左上の角だけに潰れていると見られる（ソースコードでは確かめていない）。

起きる高さは「ある高さを超えたら」ではなく、半径で決まる範囲になる。半径 12px と枠 1px なら約 16560〜31800px で起き、それより高いと正しい描画に戻る（下の「条件を変えた比較」）。

## 期待する挙動と根拠

要素の高さにかかわらず、枠線は指定した幅で描かれ、中身は内側の輪郭の中に描かれる。仕様が形を決めている挙動で、UA に任せた部分ではない。

[CSS Borders and Box Decorations Module Level 4 §3.9.4 Rendering corner-shape](https://drafts.csswg.org/css-borders-4/#corner-shape-rendering)（Editor's Draft、2026-12-21）は、次のことを定めている。

- 枠線は、外側の輪郭と内側の輪郭のあいだの範囲に描く（"An element’s border is rendered in the area between its outer contour and its inner contour."）。
- `overflow` で見える範囲は、内側の輪郭の形になる（"An element’s overflow area is shaped by its inner contour."）。
- 輪郭は、対象の矩形から4つの角の部分を切り取って作る（[§3.9.4.2](https://drafts.csswg.org/css-borders-4/#corner-shape-rendering) の border contour path の手順）。切り取りの計算の細部は実装に任せているが、結果の形は決まっている。角のほかの辺は、矩形の辺のまま残る。

[§3.7 Corner Shaping](https://drafts.csswg.org/css-borders-4/#corner-shaping) は、`squircle` を `superellipse(2)` と同じ値と定め、`corner-*-shape` は角の形を変えるほかに `border-*-radius` の overflow の規則を変えない、としている。

要素の大きさで描き方を変えてよいという規定は、どちらの節にもない。大きさを使う手順は、角の半径を外側へのずれ（outset）に合わせて直す計算（outset-adjusted border radius の coverage）だけである。半径が outset より大きければ coverage は結果に影響しない。テストケースの内側の輪郭は、半径 12px に対して outset が -1px なので、この場合に当たる。

## 再現

- テストケース: [repro.html](repro.html)
- 公開URL: https://tak-dcxi.github.io/css-browser-bugs/bugs/corner-shape-tall-box-not-painted/repro.html

テストケースは、同じ大きさの箱を2つ並べる。テストは `corner-shape: squircle`、参照は `corner-shape` の指定なし（`round`）で、ほかの宣言は同じにしてある。判定するのは次の2つで、違ってよいのは四隅の形だけである。

- 枠線が、上から下まで 1px で描かれるか。
- 青い縞が、上から下まで描かれるか。

ページの表示倍率は 100% にする。症状は箱の左端の位置と半径で決まるためである（箱に CSS の `zoom: 1.25` を付けると出なくなった）。

## 確認した環境

OS: macOS 27.3（arm64）。確認日: 2026-12-26。

表の手段で確かめたあと、Playwright に同梱のものを除く6つのブラウザのアプリでテストケースを開き、目で見て同じ結果になることを確かめた。

| ブラウザ | バージョン | 変えた設定 | 確かめた手段 | 結果 |
|---|---|---|---|---|
| Google Chrome | 159.0.8154.113 | なし | Playwright 1.65.2（`chrome` チャンネル、ヘッドレスと画面ありの両方） | 失敗。上と左右に太い帯が出て、縞は左上の角の三角にしか描かれない |
| Google Chrome Canary | 162.0.8239.0 | なし | Playwright（`chrome-canary` チャンネル） | 失敗。箱の内側全体が黒く塗られ、縞は左上の角の三角にしか描かれない |
| Chromium（Playwright に同梱） | 159.0.8154.6 | なし | Playwright | 失敗。Chrome 159 と同じ |
| Safari | 27.3 (22626.1.17.11.6) | なし | Safari の MCP サーバ | 合格 |
| Safari Technology Preview | 27.0 (22627.1.6.3) | なし | Safari Technology Preview の MCP サーバ | 合格 |
| WebKit（Playwright に同梱） | 27.2 | なし | Playwright | 合格 |
| Firefox | 162.0.2 | なし | Firefox DevTools MCP | `corner-shape` に未対応（`CSS.supports('corner-shape', 'squircle')` が false） |
| Firefox（Playwright に同梱） | 159.0 | なし | Playwright | `corner-shape` に未対応 |
| Firefox Nightly | 163.0a1（BuildID 20261129213559） | なし | 一時プロファイルのヘッドレス | `CSS.supports()` は true を返すが、角の形が描画に反映されない（`bevel` も丸い角のまま）。テストは参照と同じ見た目になる |

### 条件を変えた比較（Chrome 159）

Playwright で、テストケースを変えたページを作って確かめた（この比較はテストケースに入れていない）。特に書かない条件は、テストケースと同じ `squircle`、枠 1px、`overflow: clip`、箱の左端 x = 20px である。

**高さ**: 半径 12px の境目を調べた。16550px は正常で、16560px から失敗する。31800px まで失敗し、32000px で正常に戻る。40000px、50000px、66000px も正常だった。

**半径**: 高さを半径の1300〜2800倍の範囲で50倍ずつ変えて調べた。失敗した高さは、おおむね半径の1400〜2600倍だった。

| 半径 | 失敗した高さ |
|---|---|
| 5px 以下 | なし |
| 6px | 7800〜15900px |
| 7px | 9100〜18200px |
| 8px | 10800〜21200px |
| 9px | 12150〜23850px |
| 10px | 14000〜26500px |
| 11px | 15400〜29150px |
| 12px | 16800〜31800px |
| 13px | 18200〜33800px |
| 14px | 19600〜36400px |
| 15〜20px | なし |

半径 24px、32px、50px、100px も、調べた高さでは起きなかった。

**ほかの条件**:

| 条件 | 起きた値 | 起きなかった値 |
|---|---|---|
| `corner-shape` | `squircle`、`superellipse(2)` | `round`、`square`、`bevel`、`scoop`、`notch`、`superellipse()` の -0.5、0.5、1.2、1.3、1.5、1.8、1.9、2.1、2.2、2.5、3、4 |
| `overflow` | `clip`、`hidden`、`auto`。`visible` は枠の帯だけが出る | なし |
| 枠の幅（半径 12px） | 1〜6px | 0 |
| 枠の幅（半径 16px） | 3〜6px | 0〜2px |
| 箱の左端の x（半径 12px） | 16〜40px | 0〜12px、64px 以上 |
| 箱の幅 | 100〜700px | なし |
| デバイスピクセル比 | 1、1.25、1.5、1.75、2、3（範囲は同じ） | なし |
| 向き | 縦長 | 横長（幅 8000〜40000px、半径 8px と 12px） |
| 要素の `transform`、`will-change` | なし | `transform: translateY(7px)`、`will-change: transform` |

デバイスピクセル比を変えても範囲が変わらないので、テクスチャの大きさの上限が原因とは考えにくい。値が2のときだけ起き、半径、枠の幅、左端の位置のわずかな差で起きたり起きなかったりするので、輪郭の計算の精度の問題と推測している（ソースコードでは確かめていない）。

Canary 162 で半径と高さの組み合わせを調べた結果は、Chrome 159 と同じだった。Playwright に同梱の WebKit 27.2 では、どの組み合わせでも起きなかった。

### 回避策

次のどれかで避けられる。1つめ以外は計算の条件をずらすだけなので、別の半径や高さで起きないとは確かめていない。

- 高さが伸びる要素には `corner-shape` を指定しない（`round` のままにする）。
- `superellipse(1.9)` のように、2 からずらした値を使う。
- `will-change: transform` を付ける。

## web-platform-tests

確認日: 2026-12-26。wpt.fyi の 2026-12-18 の実行（安定版: Chrome 159.0.8154.112、Firefox 162.0.1、Safari 27.3。先行版: Chrome 162.0.8223.0、Firefox 164.0a1、Safari Technology Preview 259）。

検索語は `corner-shape`（208件）、`superellipse`（11件）、`squircle`（8件）。題を見たかぎり、高さの大きい要素を扱うテストはない（各テストの中身は読んでいない）。近いテストの結果は次のとおり。各欄は「安定版 / 先行版」。

| テスト | Chrome | Firefox | Safari |
|---|---|---|---|
| [corner-shape-squircle.html](https://wpt.fyi/results/css/css-borders/corner-shape/corner-shape-squircle.html) | PASS / PASS | FAIL / PASS | PASS / PASS |
| [corner-shape-overflow-clip-margin.html](https://wpt.fyi/results/css/css-borders/corner-shape/corner-shape-overflow-clip-margin.html) | PASS / PASS | PASS / PASS | FAIL / FAIL |
| [corner-shape-bevel-overflow.html](https://wpt.fyi/results/css/css-borders/corner-shape/corner-shape-bevel-overflow.html) | PASS / PASS | FAIL / FAIL | PASS / PASS |
| [corner-shape-overflow-clip-one-axis-composited.html](https://wpt.fyi/results/css/css-borders/corner-shape/corner-shape-overflow-clip-one-axis-composited.html) | PASS / PASS | PASS / PASS | FAIL / PASS |

## 検索の記録

検索日: 2026-12-26

| 検索先 | 検索語 | 件数 | 関係する件 |
|---|---|---|---|
| Chromium | `title:corner-shape` | 57 | [532163949](https://issues.chromium.org/issues/532163949)、[427095321](https://issues.chromium.org/issues/427095321)、[558956325](https://issues.chromium.org/issues/558956325)、[579210201](https://issues.chromium.org/issues/579210201)、[428131114](https://issues.chromium.org/issues/428131114)（下に記す） |
| Chromium | `title:squircle` | 5 | なし |
| Chromium | `title:superellipse` | 5 | なし |
| Chromium | `title:corner-shape title:overflow` | 2 | なし |
| Chromium | `title:PathOps large coordinates` | 0 | なし |
| Chromium | `corner-shape squircle overflow clip` | 2 | なし |
| Chromium | `corner-shape squircle border thick` | 1 | [585390697](https://issues.chromium.org/issues/585390697)（下に記す） |
| Chromium | `corner-shape height squircle` | 3 | [585390697](https://issues.chromium.org/issues/585390697) |
| Chromium | `corner-shape PathOps` | 4 | [532163949](https://issues.chromium.org/issues/532163949)、[427095321](https://issues.chromium.org/issues/427095321) |
| Chromium | `corner-shape 16384` | 0 | なし |
| Chromium | `skia pathops squircle` | 0 | なし |
| Chromium | `squircle border-radius height content not painted` | 0 | なし |
| Chromium | `corner-shape content disappears` | 84 | なし（最初のページだけを見た。大半は WPT の取り込みの件） |
| Chromium | `corner-shape tall element` | 105 | なし（約35件だけを見た。すべて WPT の取り込みの件） |
| Chromium | `corner-shape long list blank` | 124 | なし（最初の部分だけを見た。WPT の取り込みの件） |
| Chromium | `component:blink>paint corner-shape overflow hidden invisible` | 55 | なし（同上） |
| web-platform-tests | `corner-shape`、`superellipse`、`squircle` | 208、11、8 | 上の「web-platform-tests」に記す |

w3c/csswg-drafts の Issue は検索していない。`gh search issues` が作業環境の権限の設定で使えなかったためである。

同じ症状の件は見つからなかった。読んだ件の内容:

- [Chromium 532163949](https://issues.chromium.org/issues/532163949)（Fixed、Blink>Paint と Internals>Skia）: 輪郭をずらした outline と inset の box-shadow の丸い角が、正しい円にならない件。担当者が「Skia PathOps の既知の問題」と書いている。2026-09-04 に修正済みとして閉じられた。輪郭の計算の精度という点は近いが、高さとの関係は書かれていない。
- [Chromium 585390697](https://issues.chromium.org/issues/585390697)（Assigned、Blink>Paint）: `squircle` の枠線が、角の 45° の位置で約19%太くなる件。角だけの話で、辺の帯や中身の消失は扱っていない。
- [Chromium 427095321](https://issues.chromium.org/issues/427095321)（Fixed、Blink>CSS）: 角の1つの半径が 100% に近いと枠が描かれない件。半径と要素の大きさがほぼ同じときの件で、条件が逆である。コメントは途中まで読んだ。
- [Chromium 558956325](https://issues.chromium.org/issues/558956325)（Fixed、Blink>Paint）: `notch` の描画がちらつく件。向かい合う角の縮小率を求める計算の誤差が原因だった。
- [Chromium 579210201](https://issues.chromium.org/issues/579210201)（Fixed、Blink>Paint）: WPT の取り込みで見つかった、inset の box-shadow のテストの失敗。
- [Chromium 428131114](https://issues.chromium.org/issues/428131114)（Fixed、Blink>CSS）: 枠に隙間ができる件。Chrome 139 で修正された。

WebKit は合格し、Gecko は安定版が未対応なので、どちらのトラッカーも検索していない。

## 結論

- Blink: `reported`。Chrome 159、Chromium 159、Canary 162 で再現する。`squircle` の要素の高さが半径のおおむね1400〜2600倍のとき、枠線が太い帯になり、`overflow` で切り抜いた中身が左上の角にしか描かれない。仕様では、枠線は外側と内側の輪郭のあいだに描かれ、中身は内側の輪郭の中に見えるので、期待に反する。検索した範囲に既存の報告は見つからなかったので、報告文を下書きした（[report.blink.en.md](report.blink.en.md)）。
  2026-12-26 に [Chromium Issue 600731072](https://issues.chromium.org/issues/600731072) として報告した。本文は下書きのまま、手順の欄と問題の説明の欄に分けて送った。Component には Blink>Paint を選んだが、送った件の Component は Blink になった。
- Gecko: `unsupported`。Firefox 162.0.2 は `corner-shape` に未対応。Firefox Nightly 163.0a1 は値を受け付けるが、角の形を描画に反映しない。wpt.fyi では Firefox 164.0a1 が `corner-shape-squircle.html` に合格しているので、新しい Nightly では描画される可能性がある。その版でこの症状が出るかは確かめていない。
- WebKit: `not-affected`。Safari 27.3、Safari Technology Preview 27.0、Playwright に同梱の WebKit 27.2 で期待どおりに描かれる。
