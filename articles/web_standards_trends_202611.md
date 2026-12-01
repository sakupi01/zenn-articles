---
title: "Web 標準動向 2026年11月版"
emoji: "🍁"
type: "idea"
topics: ["cybozuwebstandards", "frontend"]
published: true
publication_name: "cybozu_frontend"
published_at: 2026-12-01 12:00
---

こんにちは！ サイボウズ株式会社 デザインテクノロジストの [saku (@sakupi01)](https://x.com/sakupi01) です。

## はじめに

サイボウズは 2025 年 4 月より、W3C のメンバーに加入しました。
https://blog.cybozu.io/entry/joining-w3c
標準化プロセスに関わることができるようになるための最初の一歩として、フロントエンドエンジニアの一部のメンバーは積極的に Web 標準のキャッチアップを行っています。
そこで、毎月メンバーが興味を持った Web 標準に関する話題や、実際に標準化プロセスに関わることができた場合にはその報告などを 1 つの記事としてまとめ、紹介していきます。
また、ここでは W3C に限らず、TC39 や WHATWG などの標準化団体のトピックについても扱います。

:::message
今月の執筆者は以下の 5 名です。

- [mehm8128](https://x.com/mehm8128)
  - 主にアクセシビリティに関連するトピックを執筆
  - 今月の推しトピックは「Blink: Intent to Prototype: <input type="checkbox" defaultindeterminate>」
- [くらっち](https://x.com/kuracchi04)
  - 主にECMA262に関連するトピックを執筆
  - 今月の推しトピックは「Immutable ArrayBuffers for stage 3」
- [こばりょー](https://x.com/re00871489)
  - 主にDesign tokenに関連するトピックを執筆
  - 今月の推しトピックは「Style Dictionary v5.8.0のリリース」
  - 自己紹介：kintoneのプロダクトデザイナーです。よろしくお願いします。
- [saji](https://x.com/sajikix)
  - 主にECMA402に関連するトピックを執筆
  - 今月の推しトピックは「Intl Locale Matcher」
- [saku](https://x.com/sakupi01)
  - HTML, CSS に関連するトピックを執筆
  - 今月の推しトピックは「window.open() to split tabs」

:::

## HTML

### 【mehm8128の推し】Blink: Intent to Prototype: `<input type="checkbox" defaultindeterminate>`

https://groups.google.com/a/chromium.org/g/blink-dev/c/ccG9jRd2YfA

今まで`<input type="checkbox">`の[indeterminateプロパティ値](https://developer.mozilla.org/ja/docs/Web/API/HTMLInputElement/indeterminate)は、JavaScript経由で動的にのみ設定可能でした。

しかし今回の`defaultindeterminate`属性で、HTMLから静的に設定できるようになります。

### Blink: Intent to Ship: Allow input in select in HTML parser

https://groups.google.com/a/chromium.org/g/blink-dev/c/3IKuJLCd55Y

HTML パーサーで `<select>` 内に `<input>` をネストできるようにする Intent to Ship が出ました。現在は `<select>` が開いた状態で `<input>` タグをパースすると、自動的に `</select>` が補われて `<select>` が閉じられます。この挙動を廃止し、`<input>` の検索欄を持つ filterable `<select>` の前提を整える変更です。

### Declarative fragment includes with `<template for="..." src="...">`

https://github.com/whatwg/html/issues/13195

[2026年8月の記事](https://zenn.dev/cybozu_frontend/articles/web_standards_trends_202608)で紹介した Fragment Include の提案が、`<template for="..." src="...">` として WHATNOT で Stage 1 へ進みました。外部の HTML フラグメントを JavaScript なしで非同期取得し、文書内の指定位置へストリーミング挿入する仕組みです。

```html
<main>
  <section><?start name="feed"?><p>Loading...</p><?end?></section>
</main>
<template for="feed" src="/partials/feed.fragment"></template>
```

### 【saku の推し】Proposal: extend `window.open()` to split tabs, and add declarative equivalents for `window.open()` generally

https://github.com/whatwg/html/issues/13153

リンク先を分割タブ (split tabs) で開く提案が WHATNOT で Stage 1 に進みました。Blink でも Chrome 160 から 169 を対象とした Origin Trial がされています。

既存の `window.open()` や `target="_blank"` では、新しいタブか独立したポップアップウィンドウしか選べません。今回の提案では、`window.open()` の第 3 引数に `split`、`splitposition`、`splitsize` を追加します。あわせて `<a>` 要素へ宣言的な `windowfeatures` 属性を導入し、JavaScript なしで分割タブやポップアップをリクエストできるようにします。

```html
<a href="https://example.com" target="_blank" windowfeatures="split,splitposition=right,splitsize=40">
  分割タブで開く
</a>
```

- Blink: Intent to Experiment: Opening links in a split tab
  - https://groups.google.com/a/chromium.org/g/blink-dev/c/VIJnQqfqL7I
- Split Tabs Explainer
  - https://github.com/mfreed7/split-tabs

### Gecko: Intent to ship: "Context Aware Headings" (:heading selector and headingoffset/reset attributes)

https://groups.google.com/a/mozilla.org/g/dev-platform/c/ZNrPqk1gQxc

DOM ツリーの構造に応じて見出しレベルを相対制御する Context Aware Headings が、Firefox 162 で ship される見通しです。`headingoffset`・`headingreset` 属性と、計算後の見出しレベルに一致する `:heading`・`:heading(N)` セレクタが対象です。

## CSS

### Introducing spatial CSS: A developer preview

https://webkit.org/blog/18621/introducing-spatial-css-a-developer-preview/

visionOS 27.3 の Safari で、`<model>` 要素などの 3D コンテンツを CSS で配置・操作する spatial CSS の開発者プレビューが公開されました。Feature Flags で `CSS Portals` を有効にすると試せます。

`spatial: portal` を指定したコンテナ要素の配下に複数の `<model>` 要素を置くと、それらが 1 つの 3D 空間となります。空間内の各モデルは既存の `transform` で移動・回転・拡大縮小でき、CSS Anchor Positioning の `position-anchor` を使ってモデル同士を関連づけることができます。

```css
.world {
  spatial: portal;
  portal-action: orbit;
}
```

プレビューには、環境光を管理する `@environment-map`、視点を回転操作できる `portal-action: orbit`なども含まれます。3D 表現を CSS で扱うことで、アスペクト比やカラーテーマ、`prefers-reduced-motion` などのメディアクエリを空間レイアウトにも適用できることが特徴です。

現時点では visionOS 27.3 向けの限定的なプレビューであり、標準化と他ブラウザでの実装はこれからです。

- CSS Spatial Module Level 1 (Editor's Draft)
  - https://drafts.csswg.org/css-spatial-1/

### Introducing Adaptive Dark Mode

https://webkit.org/blog/18541/introducing-adaptive-dark-mode/

Safari 27.3 beta で、ダークモード未対応の明るい Web サイトを自動的にダーク表示へ変換する Adaptive Dark Mode が導入されました。システム外観をダークに設定しているユーザーがプレビューを有効にすると動作します。`<meta name="color-scheme" content="light dark">` や CSS の `color-scheme: light dark` を宣言しているサイト、または元々暗い配色のサイトなどには適用されません。

また、適用を避けたい場合は、 `color-scheme: light only` などで可能です。

### First Public Working Draft: Pointer-driven Animations Module Level 1

https://www.w3.org/news/2026/first-public-working-draft-pointer-driven-animations-module-level-1/

CSSWG が、ポインタ位置に連動してアニメーションを進行させる Pointer-driven Animations Module Level 1 の First Public Working Draft を公開しました。

Scroll-driven Animations の設計モデルを拡張し、時間ではなくビューポートや要素の境界ボックスに対するポインタ位置の進捗割合をタイムラインとして扱います。CSS では `animation-timeline` に匿名の `pointer()` 関数や、`pointer-timeline` プロパティで宣言した名前付きタイムラインを指定することが提案されています。

- Pointer-driven Animations Module Level 1 (W3C Working Draft)
  - https://www.w3.org/TR/2026/WD-pointer-animations-1-20261124/

### [css-cascade] Make user-agent `!important` rules not overridable by transitions

https://github.com/w3c/csswg-drafts/issues/14697

CSS Transitions のカスケード順位をユーザーエージェント (UA) スタイルシートの `!important` 規則より下へ変更することが決まりました。user `!important` より上の位置は維持し、Cascade Level 3 から Level 6 までの全レベルへ適用する方針です。

従来のカスケード仕様では、Transitions が UA `!important` より上位に置かれていました。通常は変化しない UA `!important` 規則にはトランジションが発火しません。しかし Web Animations API の `KeyframeEffect.target` や `setKeyframes()` で別のトランジションを付け替えると、`overlay: none !important` のような仕様上の UA スタイルの不変条件を破れてしまう問題がありました。

Firefox ではこの順位変更がすでに先行実装されており、互換性上の大きな問題は報告されていないようです。

- CSSWG resolution
  - https://github.com/w3c/csswg-drafts/issues/14697#issuecomment-6986122476

## ARIA・WCAG

### Convert AT supported to assertion

https://github.com/w3c/wcag3/pull/952

WCAG 3 のアンケートで、Accessibility SupportedをRequirementから外すことに合意が取られました。その代わりに、支援技術で試験したことを宣言するAssertionに置き換えるPRが出されています。
ただしAssertionにすること自体にも反対意見があるため、検討段階（exploratory）のステータスとして入れる形です。試験・報告に関するガイダンスとの重複、Default Support Setに何を含めるか、エミュレーターでの試験で足りるかといった論点が残っており、今後検討される予定です。

## JavaScript

### ECMA402

#### Intl Supported Time Zone Options

https://github.com/tc39-transfer/proposal-intl-supported-time-zone-options

`EST5EDT` などのタイムゾーン ID は、IANA の TZDB で一度非推奨になっていましたが、TZDB 2026d で非推奨が取り消され、再び独立したゾーンとして扱われるようになりました。今の仕様のままだと、これらの古い ID が `Intl.supportedValuesOf("timeZone")` の結果に含まれ、タイムゾーンの選択 UI にも表示されてしまいます。先月の TG2 ではこの問題が議論され、ECMAScript 側で対応する方針になっていました。

この提案は、その対応として `Intl.supportedValuesOf("timeZone")` が返すタイムゾーンの一覧をそろえるためのものです。現在、この一覧はブラウザごとに異なっています。Chrome は都市ベースのゾーンのみ、Safari はそれに加えて `UTC` や `Etc/GMT+5` のような固定オフセットのゾーンも返します。

提案では、既定の一覧を「都市ベースのゾーン + `UTC`」に統一したうえで、一覧の範囲を選べる option（none / utc / offset / all）を追加することを考えていました。しかし、この API の主な用途はタイムゾーン選択 UI を作ることなので、`all` のような option があると、開発者がユーザーに見せるべきでない古いゾーンまで含めてしまうおそれがあるという反対意見が出ました。

会議の結果、option を入れるかどうかはユースケースを調べてから決めることになりました。「`Intl.supportedValuesOf` が返すゾーンの一覧が実装ごとに異なるので、既定の挙動をそろえつつ、一覧の範囲を調整するユースケースを調べる」という問題設定で Stage 1 に進めることを TG2 として支持し、次回の TG1（TC39 の本会議）で Stage 1 を求める予定です。

#### eraDisplay/yearStyle

https://github.com/tc39/proposal-intl-eradisplay/issues/10

eraDisplay は、`Intl.DateTimeFormat` で年に紀元（「紀元前」など）を表示するかどうかを制御できるようにする Stage 2 の提案です。現在の `Intl.DateTimeFormat` は、紀元前 753 年の日付を `{ year: "numeric" }` でフォーマットすると、紀元を付けずに「753」とだけ表示するため、紀元後の年と区別できないという問題があります。

この会議では、追加する option の名前と値が議論されました。option 名（`yearStyle` など）と、次の 3 つの値の名前を決める必要があります。

- 紀元を常に表示する値（`withEra` など）
- 年を省略せずに常にすべての桁を表示する値（`fullYear` など）
- ロケールやカレンダーに応じて年を省略して表示してよい値（`auto` など）

一方で、新しい option を追加せず、既存の `year` option に `"long"` のような値を足すか、既存の値の挙動を直すだけで済むのではないかという案も出ました。

会議の結果、新しい option を追加しない案を検討しつつ、名前は会議の外で引き続き議論することになりました。次回の TG1 で進捗を報告し、仕様を書き進める予定です。

#### 【Sajiの推し】Intl Locale Matcher

https://github.com/tc39/proposal-intl-localematcher

Intl Locale Matcher は、アプリが対応しているロケールの中から、ユーザーが要求したロケールに最も合うものを選ぶ API を追加する Stage 1 の提案です。ECMA-402 の内部ではすでに同じ処理（`ResolveLocale` など）を行っており、それを公開 API として使えるようにするものです。

この会議では、どのようなユースケースを想定するかが議論されました。たとえば、ユーザーがカタルーニャ語を要求したがアプリの翻訳が 50% しかない場合にスペイン語に切り替えるべきか、`fr-CA` が `fr` にフォールバックしたときに日付の書式では `CA` の地域情報を残すべきか、といった論点があります。これらは API が返す値の形（利用可能なロケールを返すのか、解決済みのロケールを返すのか）にも関わります。

会議の結果、以前からこの問題に取り組んでいた関係者と目標をすり合わせたうえで、2027 年の早い時期に TG2 で改めて議論し、ステージを進めるか判断することになりました。

#### How to read the list of units?

https://github.com/tc39/proposal-intl-sequence-units/issues/20

Intl Sequence Units は、「5 ft, 11 in」のように複数の単位を組み合わせた値を `Intl.NumberFormat` でフォーマットできるようにする Stage 2 の提案です。この Issue の論点は先月の TG2 でも別の Issue として議題に上がりましたが、その Issue が TC39 の AI ポリシーに違反しているという指摘があり、議論されないまま延期されていました。

今月は新しい Issue として改めて議論されました。フォーマットする単位のリストを、iterator・配列かどうかの判定（`IsArray`）・`length` とインデックスによる読み取り、のどの方法で読むかという論点です。

会議の結果、iterator で読み取る現在の仕様を維持することになりました。

#### Should a default locale be allowed to have a Unicode locale extension sequence?

https://github.com/tc39/ecma402/issues/1098

ECMA-402 の仕様では、処理系の既定のロケール（DefaultLocale）に `-u-nu-arab` のような Unicode 拡張を含めてはいけないと定めています。しかし、macOS の JavaScriptCore などはすでに拡張付きのロケールを返すことがあり、仕様と実装が食い違っています。Safari では、数字の表記にラテン数字とアラビア数字の両方が使われる地域向けに、あらかじめ決めた組み合わせに限って数字の種類の拡張を付けているとのことです。

一方で、拡張を含めるとユーザーの設定が Web に公開されることになるため、プライバシーの面で問題がないかという指摘も出ました。

会議の結果、拡張を含めることを禁止する制約を仕様から外す PR を作り、具体的な文言をもとに次回以降に議論することになりました。拡張を実際に含めるかどうかは、引き続き実装の判断に任されます。

### ECMA262

#### 【くらっちの推し】Immutable ArrayBuffers for stage 3

https://github.com/tc39/proposal-immutable-arraybuffer

内容を変更できない `ArrayBuffer` を作れるようにする提案です。

TC39 第 117 回の MTG（2026 年 11 月）で Stage 2.7 から Stage 3 への昇格が提案されています。

現在の `ArrayBuffer` にはリサイズや `transfer` の仕組みはありますが、内容を変更不可にする手段がありません。

`ArrayBuffer` の内容は `TypedArray` などのビューを通して読み書きしますが、同じバッファに対してビューはいくつでも作れます。

凍結したオブジェクトは値が変わらないことが保証されますが、ビューを凍結できたとしても、同じバッファを見る別のビューから書き換えれば値は変わってしまいます。

この保証を守れないため、要素を持つ `TypedArray` は凍結そのものが認められておらず、`Object.freeze` に渡すと TypeError になります。

この提案では `ArrayBuffer.prototype` に、immutable なバッファを作る `transferToImmutable()` と `sliceToImmutable()`、判定用のプロパティ `immutable` を追加します。

immutable なバッファは書き込み・リサイズ・detach のいずれもできず、これを参照する `TypedArray`や `DataView` は凍結できるようになります。

```javascript
const buffer = new Uint8Array([1, 2, 3]).buffer;
// 内容を新しい immutable なバッファへ移す（元のバッファは detach される）
const immutable = buffer.transferToImmutable();
buffer.detached; // true
immutable.immutable; // true
// 書き込みも、さらなる transfer もできない
const view = new Uint8Array(immutable);
view.fill(0); // TypeError
immutable.transfer(); // TypeError
// immutable なバッファを参照する TypedArray は凍結できる
Object.freeze(view);
// 一部だけを immutable なバッファとして切り出す
const head = immutable.sliceToImmutable(0, 2);
```

#### AbortController (Cancellation) for stage 2

https://github.com/tc39/proposal-cancellation

Web 標準の `AbortController` と `AbortSignal` のサブセットを ECMAScript に取り込む提案です。

TC39 第 117 回の MTG（2026 年 11 月）で Stage 1 から Stage 2 への昇格が提案されています。

`AbortController` はブラウザや Node.js などで広く使えますが、仕様は ECMAScript ではなく WHATWG DOM で定義されています。

キャンセルの通知には `EventTarget` の `abort` イベントを使い、理由を指定せずにキャンセルしたときの `reason` は `DOMException` になるなど、Web の仕様に依存しています。

`EventTarget` も `DOMException` も ECMAScript には存在しないため、ECMAScript の仕様からは `AbortSignal` を参照できず、言語組み込みの API にキャンセルの仕組みを持たせることができませんでした。

この提案は、キャンセルのための API を新しく作るのではなく、既存の `AbortController` を Web プラットフォームに依存しない形で定義し直すものです。

イベントの仕組みの代わりとして、`AbortSignal.prototype.addAbortCallback()`が新たに追加されます。

```javascript
const controller = new AbortController();
const { signal } = controller;
// これまで: EventTarget に依存する
signal.addEventListener("abort", () => cleanup());
// この提案: コールバックを直接登録できる
const registration = signal.addAbortCallback(() => cleanup());
// 不要になったら登録を解除できる
registration.remove();
// Symbol.dispose を持つので using でも解除できる
{
  // スコープを抜けると登録が解除される
  using registration = signal.addAbortCallback(() => cleanup());
}
```

#### Trim Specific Characters for stage 1 or 2

https://github.com/eemeli/proposal-trim-chars

`String.prototype.trim` / `trimStart` / `trimEnd` で、取り除く文字を指定できるようにする提案です。

TC39 第 117 回の MTG（2026 年 11 月）で Stage 1 または Stage 2 への昇格が提案されています。

現在の `trim` 系メソッドが取り除けるのは空白文字だけで、その範囲は Unicode の定義に従います。

たとえば JSON が空白として認めるのはスペース・タブ・改行（`\n` と `\r`）の 4 文字だけなので、`trim()` をそのまま使うと余分な文字まで取り除いてしまいます。

空白以外の文字を取り除きたい場合も含め、これまでは正規表現を書く必要がありました。

この提案では、取り除く文字の集合を文字列として引数に渡せるようにします。

```javascript
// これまで: 正規表現で前後の文字を取り除く
jsonValue.replace(/^[\r\n\t ]+|[\r\n\t ]+$/g, "");
// この提案: 取り除く文字を文字列で指定できる
jsonValue.trim("\r\n\t ");
// 引数は「取り除く文字の集合」として扱われる
"bar:: ".trimEnd(" :"); // "bar"
"\n\n foo".trim("\r\n"); // " foo"
// 文字列以外を渡すと TypeError
"bar:: ".trimEnd([" ", ":"]); // TypeError
```

## Design Tokens

今月から、W3CのDesign Tokens Community Group（DTCG）の動きも紹介します。

DTCGは、デザイントークンをツール間でやりとりするためのフォーマットを策定しているコミュニティグループです。2025年10月に最初の安定版として2025.10が公開され、Format、Color、Resolverの3つのモジュールで構成されています。

11月は仕様の新しいリリースや大きな変更はなく、提案の議論と実装ツール側のリリースが中心でした。

### Add a "specificationURL" or "specificationUrl" or "specification" (required) property to the "extensions" property for vendors

https://github.com/design-tokens/community-group/issues/144

DTCGのトークンファイルでは、ツールが独自のデータを`$extensions`に入れられます。2025.10 はその中身を説明する仕様の公開を勧めていますが、ファイルからその仕様をたどる方法がなく、見慣れない extension があっても意味を調べられませんでした。このissueはその参照先を書けるようにする提案です。

2022年から動きが止まっていましたが、11月に起票者が当初の「URLを必須にする」案を取り下げ、2022年にJames Nashさんがコメントで示した案に乗り換えると表明しました。James Nashさんの案では、ファイルのルートに任意の `$extensionSpecifications`を置き、`extension`のキーとURLを対応させます。

```json
{
  "$extensionSpecifications": {
    "com.example.tool": "https://example.com/docs/dtcg-extension"
  }
}
```

※上の例は提案の趣旨を説明するための仮のものです。

現在は、起票者からのPull Requestを書く申し出に対する、担当者の返答待ちです。

### Design Tokens Resolver Module 2025.10の修正Pull Request

https://github.com/design-tokens/community-group/pull/457

https://github.com/design-tokens/community-group/pull/458

Resolverモジュールの誤りを修正するPull Requestが2本出ていました。1本はバンドルの例に必須プロパティの`"version": "2025.10"`が抜けている件、もう1本は目次と節番号のずれを直すものです。

[Design Tokens Resolver Module 2025.10（日本語訳）](https://jp.htmlspecs.com/css/design-tokens-resolver/)

### Terrazzo 2.11.0

https://github.com/terrazzoapp/terrazzo/releases

DTCGフォーマットのトークンを各プラットフォーム向けに変換するツール、Terrazzoの2.11.0がリリースされました。

Jetpack Compose向けのAndroidプラグインが新しく追加されています。Resolverの`theme`modifierからライトとダークの値を作り、Display P3のColorとして出力します。Resolverモジュールを使って、1つのトークン定義から複数のテーマとプラットフォームに書き出す例として分かりやすいと思います。

また、Figmaから取り込むときに、色や影の変数バインディングをDTCGの参照として保持する修正も入っています。なお、スタイルのみを取り込む場合、影の値は生の値のままになります。

### 【こばりょーの推し】Style Dictionary v5.8.0のリリース

https://github.com/style-dictionary/style-dictionary/releases/tag/v5.8.0

Style Dictionaryのv5.8.0がリリースされました。

`color/css`変換で、8桁・4桁のhexカラーのアルファ値を、ブラウザと同じように丸めるようになっています。たとえば`#00000014`はこれまで`rgba(0, 0, 0, 0.07843137…)`になっていましたが、`rgba(0, 0, 0, 0.08)`に変換されます。

ほかに、`source`のトークンが`include`やインラインの`tokens`オプションのトークンを上書きするときにマージではなく置き換えになる挙動の変更があります。上書きされた側にだけあった`$extensions`などは引き継がれなくなるので、アップデートの際は注意が必要です。

### DTCGのDiscordサーバー

DTCGは公式のDiscordサーバーを公開していて、誰でも参加できます。仕様の議論や決定はGitHubで行われますが、Discordではツールの作者や利用者が気軽にやりとりしています。

デザイントークンに関心のある方は参加してみてください。[design-tokens/community-group](https://github.com/design-tokens/community-group#community-chat)リポジトリのREADMEにあるURLから参加できます。

## Baseline

### 📃 November 2026 release notes

https://web-platform-dx.github.io/web-features-explorer/release-notes/november-2026/

## Misc

### BlueskyにW3Cのアカウントが誕生

https://bsky.app/profile/w3cdevs.w3.org/post/3mzv37qafvk2k

BlueskyにW3Cのアカウントが誕生しました。

[@w3.org](https://bsky.app/profile/w3.org)と[@w3cdevs.w3.org](https://bsky.app/profile/w3cdevs.w3.org)の2つがあります。

### Ladybird is now in alpha - Ladybird

https://ladybird.org/posts/alpha/

Ladybirdがalpha版となり、macOSとLinuxで利用可能になっています。

Ladybirdは既存のChromiumやWebKitとは異なる新しいブラウザエンジンを搭載したブラウザで、フィードバックを募集中とのことです。

### Introducing the Cross-Origin Storage API

https://developer.chrome.com/blog/introducing-cross-origin-storage

オンデバイス AI モデルや WebAssembly ランタイム、大規模フォントなどの共通アセットを、暗号学的ハッシュを鍵としてオリジン間で共有キャッシュできる Cross-Origin Storage API (COS) 提案が紹介されました。
