# プロフィールヘッダー SVG バリエーション

GitHub プロフィール（`Nagatani/Nagatani` リポジトリの README）に置く、名前とメッセージを見せるアニメーション SVG の候補集です。リポジトリ直下の `header.svg` を基準に、4つの系統で3案ずつ、計12案を作りました。

## 使い方

気に入った案を、リポジトリ直下の `README.md` で次のように読み込みます（ファイル名は差し替えてください）。

```html
<p align="center">
  <img src="./header-variations/04-neon-sign.svg" alt="Profile Header" width="100%" />
</p>
```

## 全案に共通する設計

- `<img>` で読み込まれても動くよう、JavaScript・外部フォント・外部画像は使っていません。アニメーションは CSS `@keyframes` と SMIL（`<animate>` など）だけです。
- フォントはシステムフォントのみです。OS ごとの字幅の違いで崩れないよう、`textLength` やクリップ幅に余裕を持たせています。
- `prefers-reduced-motion: reduce` では、アニメーションせず最終状態を静止表示します。
- カードに背景色を持たせるか、`prefers-color-scheme` で配色を切り替えて、GitHub のライト／ダーク両テーマに対応しています。
- 最初に一度だけ登場アニメーションが流れ、その後は控えめなループだけが続く構成を基本にしています。

## 一覧

- A. ターミナル / コード / タイピング系：[01 macOS ターミナル自己紹介](#01) / [02 コードエディタ自己紹介](#02) / [03 タイプ＆削除ループ](#03)
- B. 光・色・エフェクト系：[04 ネオンサイン](#04) / [05 グリッチ / サイバーパンク](#05) / [06 流れるグラデーション + シマー](#06)
- C. 線画・描画・タイポグラフィ系：[07 輪郭を描くネームロゴ](#07) / [08 雑誌の扉ページ（エディトリアル）](#08) / [09 なんでも屋の道具箱（線画アイコン）](#09)
- D. 背景シーン・世界観系：[10 重なる波](#10) / [11 星空と周回惑星](#11) / [12 シンセウェーブの夕日](#12)

## A. ターミナル / コード / タイピング系

<a id="01"></a>

### 01. macOS ターミナル自己紹介

`01-terminal-whoami.svg`

<img src="./01-terminal-whoami.svg" alt="macOS ターミナル自己紹介" width="100%" />

- コンセプト: 信号機ボタン付きの zsh ウィンドウで `whoami` → グラデーションの「Hi, I'm Nagatani」、`cat motto.txt` → メッセージがタイプされ、最後のプロンプトでカーソルが点滅し続ける。
- 技法: CSS keyframes（ウィンドウの浮上、行の表示、出力のフェード、オーロラ漂い、ステータス LED の呼吸、カーソル点滅）/ SMIL discrete（clip 幅・カーソル位置）/ `<set>` / clipPath / feGaussianBlur・feDropShadow。
- タイムライン: 0–0.6s ウィンドウ浮上 → 0.35s プロンプト1＋カーソル → 0.9–1.5s `whoami` タイプ → 1.9s 名前出力 → 2.4s プロンプト2 → 2.7–3.9s `cat motto.txt` → 4.1–6.0s メッセージ（61文字）タイプ → 6.0s 以降 最終プロンプトでカーソル点滅（ループ）。背景オーロラと「main」LED が控えめにループ。
- 注意: プロンプト・コマンド・出力すべて textLength で等幅グリッドに固定。名前は等幅太字 30px（自然幅より広いフォントでは若干字間が詰まる）。

<a id="02"></a>

### 02. コードエディタ自己紹介

`02-code-editor-profile.svg`

<img src="./02-code-editor-profile.svg" alt="コードエディタ自己紹介" width="100%" />

- コンセプト: GitHub Dark 配色のエディタで `nagatani.ts` に `const nagatani = { name, role, motto } as const;` が一行ずつ高速タイプされ、保存されると状態表示が「0 problems · saved」に変わる。
- 技法: トークンごとに列位置を計算して個別 `<text>`（textLength 固定）で配置したシンタックスハイライト / 行ごとの clipPath を SMIL discrete で伸長 / 行番号の点灯（SMIL fill）、アクティブ行ハイライトとキャレットの discrete 移動（keyTimes）/ ミニマップのバーが行に合わせて出現 / CSS keyframes（未保存ドット→×、ステータス切替、緑ドットの呼吸、ミニマップ表示枠のゆっくりした上下、キャレット点滅）。
- タイムライン: 0–0.6s ウィンドウ表示 → 0.75s〜5.27s 6行を順にタイプ（1文字 24ms、行間 0.14s。行番号が点灯→減光、ハイライト行とキャレットが追従）→ 5.6s タブの未保存ドットが × に、ステータスが「typing…」→「0 problems · saved」→ 以降キャレット点滅・緑ドット呼吸・ミニマップ枠の微動がループ。
- 注意: メッセージは role「IT Jack-of-all-trades」と motto「eager to take on lots of fun projects!」に分割（カンマは省略）。UI ラベル（タブ名・ステータスバー）はサンセリフで固定幅計算に依存しない配置。

<a id="03"></a>

### 03. タイプ＆削除ループ

`03-typing-loop-phrases.svg`

<img src="./03-typing-loop-phrases.svg" alt="タイプ＆削除ループ" width="100%" />

- コンセプト: 名前を一度だけ大きくタイプした後、下段で「IT Jack-of-all-trades,」→削除→「eager to take on lots of fun projects!」→削除…をループ（readme-typing-svg の multiline=false・複数フレーズ型）。右側のキーキャップが打鍵しているように淡く点滅。
- 技法: SMIL discrete + keyTimes で 1 サイクル（約11.1s）分の幅値を生成し repeatCount="indefinite"（2 フレーズそれぞれの clip とカーソル x を同じ時計で駆動）/ フレーズ表示インジケーター（2本のピル）も同じ keyTimes で切替 / CSS keyframes（キー点滅、オーロラ、カーソル点滅、フェード）/ dot pattern 背景・グラデーション文字は既存 header.svg と同系統。
- タイムライン: 0.2s ラベルとキーボード表示 → 0.5–1.8s 「Hi, I'm Nagatani」タイプ → 2.2s〜ループ開始: フレーズ1 タイプ 1.5s → 保持 2.2s → 削除 0.5s → 0.35s 間 → フレーズ2 タイプ 2.5s → 保持 3.0s → 削除 0.8s → 0.35s 間 → 繰り返し。
- 注意: 2 フレーズを順番に出すことでメッセージ全文を原文順で読める。reduced-motion 時はメッセージ全文を 15px で一行表示。読ませる時間を確保するため削除は高速・保持は長め。

#### A 系統（01〜03）に共通する技法
- 参考にした系統: readme-typing-svg（DenverCoder1）に代表される「一文字ずつ現れる＋カーソル」演出。同ツールは SMIL で path/clip を伸ばして文字を出すが、ここでは **clipPath 内 rect の width を SMIL `<animate calcMode="discrete">` で 1 文字ぶんずつ段階的に増やす**方式（CSS の steps() と同等の見え方）。CSS の rect width アニメは Safari 等で不安定なため、離散 SMIL を採用。
- 文字幅: `ch` は使わず「文字数 × 想定幅（font-size × 0.6）」で計算。各テキストに `textLength = 文字数×想定幅` と `lengthAdjust="spacingAndGlyphs"` を付けて実際の描画幅をグリッドに固定 → クリップ境界と文字境界が常に一致。途中ステップは +0.12 文字、最終値は +2〜3 文字ぶんの余裕を持たせて末尾切れを防止（Courier New に差し替えた状態でも崩れないことを確認済み）。
- カーソル: rect の x を同じタイミングの discrete 値で移動、`<set visibility>` で表示区間を制御。待機中の点滅は CSS `steps(1,end)`。
- reduced-motion: SMIL は CSS で止められないため、アニメ用グループ `.anim` と最終状態の静的グループ `.static` を両方持ち、`@media (prefers-reduced-motion: reduce)` で切り替え。
- ライト/ダーク: いずれもカード自体に暗色の背景を持たせているので両テーマで成立。

## B. 光・色・エフェクト系

<a id="04"></a>

### 04. ネオンサイン

`04-neon-sign.svg`

<img src="./04-neon-sign.svg" alt="ネオンサイン" width="100%" />

- コンセプト: 夜のレンガ壁に掛かったネオン管看板。消灯したガラス管が見えている状態から、名前がチカチカと不規則に点滅して点灯し、そのあと安定して発光する。メッセージは細く控えめなネオン管。
- 技法:
  - filter: `feGaussianBlur` を 2 段（stdDeviation 2.5 / 9）かけて `feMerge` で元図形の下に重ねる、定番のネオン発光フィルタ（CSS の多重 text-shadow ネオンを SVG に移したもの）。filter は名前・Hi・アイコン用の 1 種類とメッセージ用の軽い 1 種類だけ
  - 文字は fill なしの stroke のみ（中抜き文字）で管を表現し、上に細い白っぽい stroke を重ねて「管の芯」を表現
  - 壁への照り返しは filter を使わず `radialGradient` の楕円で軽量化
  - 点滅: CSS `@keyframes` + `steps(1, end)`（キーフレーム間を補間せず、パッと切り替わる）
  - 背景: `pattern` によるレンガ目地
  - 系統: CodePen などで定番の「neon flicker text」、GitHub プロフィールのネオン風ヘッダー
- タイムライン:
  - 0.0s: 消灯状態（暗い管の輪郭だけ見える）
  - 0.2〜1.6s: 「Hi, I'm」（シアン）が点滅して点灯
  - 0.5〜2.3s: 「Nagatani」（ピンク）が不規則に点滅 → 点灯、壁の照り返しも同期
  - 1.6〜3.0s: 右の `</>` アイコンと枠が点滅して点灯
  - 2.4〜3.4s: メッセージが一度だけ瞬いて点灯
  - 3.0s〜: 発光がごくわずかにゆらぐ（4s alternate）。名前は 8 秒ごと、Hi は 11 秒ごとに一瞬だけ電圧が落ちたように暗くなる
- 注意点:
  - フォントは textLength + lengthAdjust で幅を固定しているので、Segoe UI / Helvetica でもレイアウトは崩れない。ただし macOS の SF（可変フォント）では stroke 表示時に輪郭の重なり（N の内側など）が線として見える。ネオン管の継ぎ目っぽく見えるので許容範囲
  - filter 領域は `filterUnits="userSpaceOnUse"` でカード全体を指定（textLength で伸ばした文字に対して bbox 基準だとグローが途中で切れたため）
  - ダーク背景をカード自体に持たせているので、ライト/ダーク両テーマで同じ見え方
  - prefers-reduced-motion: 点灯済みの最終状態を静的表示

<a id="05"></a>

### 05. グリッチ / サイバーパンク

`05-glitch-cyberpunk.svg`

<img src="./05-glitch-cyberpunk.svg" alt="グリッチ / サイバーパンク" width="100%" />

- コンセプト: サイバーパンク風 HUD の端末画面。名前は普段は静かに表示されているが、5 秒に一度だけ一瞬、RGB のずれ・横スライスのずれ・ノイズ歪みが走る。
- 技法:
  - 名前を `<text id>` で 1 回だけ定義し、`<use>` で複製（赤 / シアン / 本体 / スライス 3 本）。fill は use 側から指定
  - RGB ずれ: 赤 #ff2a6d とシアン #05d9e8 の複製を `mix-blend-mode: screen` で重ね、CSS transform で逆方向へオフセット
  - スライス: `clipPath` の横帯の中で、背景色の矩形 + 文字をまとめて translateX → 帯の部分だけ横ずれして見える（CSS の clip-path glitch text を SVG 化した定番手法）
  - ノイズ歪み: `feTurbulence`（baseFrequency="0.001 0.35" の横長ノイズ）+ `feDisplacementMap`。scale を SMIL `<animate calcMode="discrete">` で普段 0、グリッチ時だけ 20 / -14 などに切替
  - タイプ表示: CSS `clip-path: inset()` を `steps(62)` で開く。カーソル点滅
  - 走査線・グリッドは `pattern`
  - 系統: 「glitch text」CSS（::before/::after の RGB スプリット + clip）、サイバーパンク 2077 風配色の GitHub ヘッダー
- タイムライン:
  - 0.1s: 「>> Hi, I'm」表示
  - 0.2〜1.1s: 名前が激しく明滅しながら RGB が大きくずれて登場 → 安定
  - 1.0s: 右の HUD がフェードイン
  - 1.2〜3.0s: メッセージがタイプ表示、以後カーソル点滅
  - 3.0s〜（5 秒周期）: 周期の 50% で RGB の小さな揺れ（約 0.08 秒）、90〜96% で本番グリッチ（RGB ずれ + 3 本のスライス横ずれ + ノイズ歪み + HUD のメーターが落ちる、約 0.3 秒）
- 注意点:
  - 名前・メッセージは textLength で幅固定。フォント差異で字形は変わるが配置は崩れない
  - CSS アニメと SMIL は別タイムラインだが、どちらも文書読み込み起点で begin を 3s に揃えているため同期する
  - カード自体に暗い背景があるのでライト/ダーク両対応
  - prefers-reduced-motion: RGB / スライスは非表示、filter も外す（SMIL は CSS で止められないため filter 自体を `filter: none` で無効化）、メッセージは全文表示
  - グリッチは 5 秒中約 0.4 秒のみで、常時のちらつきはなし

<a id="06"></a>

### 06. 流れるグラデーション + シマー

`06-gradient-shimmer.svg`

<img src="./06-gradient-shimmer.svg" alt="流れるグラデーション + シマー" width="100%" />

- コンセプト: 余白を活かしたミニマルなカード。名前の中をゆっくりとグラデーションが流れ続け、6 秒に一度だけ斜めの光沢の帯が文字の上をすっと通過する。ライト/ダーク両テーマで配色を切り替える。
- 技法:
  - 流れるグラデーション: `linearGradient`（userSpaceOnUse, spreadMethod="repeat", 最初と最後の色を同じにする）の `gradientTransform` を SMIL `<animateTransform type="translate">` で 1 周期分（420px）動かして継ぎ目なくループ（CSS の background-clip:text + background-position アニメの SVG 版）
  - シマー: 同じ位置に重ねたテキストに、中央だけ白い斜めグラデーションを fill し、gradientTransform を keyTimes/keySplines で「0.22 の時間で通過 → 残りは待機」させる
  - ライト/ダーク: `@media (prefers-color-scheme: dark)` で背景・枠線・グラデーションの stop-color（CSS クラス指定）・文字色を切替
  - 右側の光はぼかし filter ではなく `radialGradient` で描画（filter 不使用で軽量）。ゆっくり拡大縮小 + 点線リングが 40 秒で 1 回転
  - 登場: CSS keyframes の translateY + opacity、区切り線は stroke-dashoffset
  - 系統: Vercel / Linear 系の「gradient text + shine」演出、GitHub プロフィールのグラデーション名前ヘッダー
- タイムライン:
  - 0.2s: 「HI, I'M」がふわっと上昇
  - 0.45s: 名前が上昇して表示（グラデーションは常時 9 秒周期で流れる）
  - 0.6〜2.6s: 右の光とリングがフェードイン
  - 0.9〜2.1s: 区切り線が伸びる、1.1s に短いグラデーション線
  - 1.3s: メッセージ表示
  - 2.2s〜: 6 秒ごとにシマーの帯が約 1.3 秒で通過
  - 2.6s〜: 右の光がゆっくり呼吸（7s alternate）
- 注意点:
  - 名前は textLength="330" で幅固定。メッセージは 16px のサンセリフで、Segoe UI / Arial でも約 480px 前後に収まり右の装飾とは重ならない
  - stop の色を CSS で上書きするため、透明側の stop は `.end { stop-opacity: 0 !important }` で明示（属性だけだと CSS に負ける）
  - prefers-reduced-motion: SMIL は CSS で止められないので、名前の fill を静止グラデーション（#flow-static）に差し替え、シマー用テキストを display:none
  - ライトでは白カード + 濃い目の藍〜紫〜シアン、ダークでは #0d1117 + 明るめのパステル寄り配色

## C. 線画・描画・タイポグラフィ系

<a id="07"></a>

### 07. 輪郭を描くネームロゴ

`07-outline-draw-name.svg`

<img src="./07-outline-draw-name.svg" alt="輪郭を描くネームロゴ" width="100%" />

- **コンセプト**: タイプ見本（キャップハイト・ベースラインのガイド線）の上で、大きな「Nagatani」の輪郭がペンで引かれ、描き終わるとグラデーションで塗りつぶされる。メッセージは単語ごとに現れる。
- **技法**:
  - `<text>` に `stroke` を付け、`stroke-dasharray: 700` / `stroke-dashoffset: 700 → 0`（CSS keyframes）で輪郭を描く。グリフごとに破線がリセットされるので全文字が同時に描かれる。700 は最大グリフ（g, N）の輪郭長より長い値
  - 塗りは `fill-opacity: 0 → 1`。`paint-order: stroke` で線を塗りの下に回し、塗り後に線が太って見えないようにした
  - `textLength` + `lengthAdjust="spacingAndGlyphs"` で名前の幅を 520px に固定（フォント差異対策）
  - ループ: 同じ文字を `fill: none` で重ね、`stroke-dasharray: 18 682` の短い光を `stroke-dashoffset` で輪郭上に流す
  - メッセージ: 1つの `<text>` 内の `<tspan>` ごとに `fill-opacity` を順番にアニメ（tspan の `opacity` はブラウザによって効かないため）
  - よくある系統: 「SVG text stroke animation」「signature / handwriting reveal」、Vivus 風の line drawing
- **タイムライン**: 0.1s ガイド線 → 0.3s「// Hi, I'm」→ 0.5〜2.7s 輪郭描画 → 2.5〜3.4s 塗り → 2.6s 右側の注記 → 2.9〜4.6s メッセージを単語ごと（0.15s 間隔）→ 3.4s 以降、輪郭上を光が周回（7s ループ）
- **注意点**: カード背景はダーク固定（ライトテーマでもカードとして成立）。輪郭の描き始め位置はフォント依存。`textLength` によりフォントが変わっても幅は一定だが、字形の太さは環境で変わる。

<a id="08"></a>

### 08. 雑誌の扉ページ（エディトリアル）

`08-editorial-serif.svg`

<img src="./08-editorial-serif.svg" alt="雑誌の扉ページ（エディトリアル）" width="100%" />

- **コンセプト**: オフホワイトの紙面に罫線・小さな見出しラベル（PROFILE — 2026 / ISSUE Nº 01）を置き、大きなセリフ体の名前がクリップの窓から下へせり上がって現れる雑誌風デザイン。ダークモードでは墨色の紙に反転。
- **技法**:
  - マスク出現: `clipPath`（窓の矩形）内で、`<g>` を CSS `transform: translateY(110px → 0)` で持ち上げる（「Hi, I'm」と名前を 0.18s ずらす）。メッセージも同じ手法
  - 罫線: `transform-box: fill-box; transform-origin: left center` + `scaleX(0 → 1)`
  - CSS 変数 + `@media (prefers-color-scheme: dark)` で紙・墨・アクセント色を反転
  - ループ: メッセージ行右端の朱色の点が `breathe`（opacity と scale）するだけの控えめな演出
  - よくある系統: エディトリアル / Swiss スタイルのポートフォリオ、テキストの「mask reveal（line reveal）」アニメ
- **タイムライン**: 0.1s 上罫線 → 0.2s ラベル → 0.35s 下罫線 → 0.6〜1.9s 名前がせり上がる → 1.3s 中罫線 → 1.5s メッセージ → 1.8s 「P. 01」と点 → 2.4s 以降、点が 3.2s 周期で呼吸
- **注意点**: セリフ体は `Iowan Old Style → Palatino → Georgia → Times` の順。名前の x 位置は固定なので、「Hi, I'm」がかなり幅広なフォントだと近づく（Georgia で余裕は約 15px）。ディセンダ（g）が切れないよう、クリップ窓の下端は中罫線（y=166）の直上まで取っている。

<a id="09"></a>

### 09. なんでも屋の道具箱（線画アイコン）

`09-lineart-toolbox.svg`

<img src="./09-lineart-toolbox.svg" alt="なんでも屋の道具箱（線画アイコン）" width="100%" />

- **コンセプト**: 「Jack-of-all-trades」を道具で表す。右側の 3×2 タイルに、コード・ギア・カメラ・ターミナル・電球・地球儀の線画アイコンが順に描かれ、描き終わると1つずつ順番に色がともる。
- **技法**:
  - アイコンの各パスに `pathLength="1"` を指定して長さを正規化し、`stroke-dasharray: 1 2` / `stroke-dashoffset: 1.05 → 0` で描画（`1` / `1` だと round cap が初期状態で点として残るため、ずらしてある）
  - アイコンは 24px グリッドで描き、`scale(1.5)` で配置
  - 名前とメッセージ: `clipPath` 内の `<rect>` の `width` を SMIL `<animate>`（calcMode="spline"）で伸ばす左→右のワイプ
  - ループ: アイコンのグループの `stroke` 色を 7.2s 周期、1.2s ずつずらしたキーフレームで順番に点灯
  - ライト / ダークは CSS 変数で GitHub Primer に近い配色に切り替え
  - よくある系統: Feather / Lucide 風の線画アイコン + line-drawing アニメ、スキルアイコン列
- **タイムライン**: 0.3〜1.3s 名前のワイプ → 1.1〜2.2s メッセージのワイプ（2行）→ 1.4〜4.05s タイルとアイコンを 0.35s 間隔で描画 → 4.2s 以降、コード→ギア→…→地球儀の順に 1.2s ずつ色がともる（7.2s 周期）→ 4.4s 「ALL-ROUNDER KIT」
- **注意点**: メッセージは 2 行に分けたので、等幅フォントの差異があってもタイル（x=588〜）にかからない。CSS（アイコン）と SMIL（ワイプ）を併用しているので、ヘッドレス Chrome の `--virtual-time-budget` ではキャプチャのたびにタイミングがぶれた（片方だけ進んだ画が出る）。通常の表示では問題なく、最終状態は正しく描画されることを確認済み。

## D. 背景シーン・世界観系

<a id="10"></a>

### 10. 重なる波

`10-layered-waves.svg`

<img src="./10-layered-waves.svg" alt="重なる波" width="100%" />

- コンセプト: カード下部で 3 層の半透明グラデーション波がゆったり揺れ、中央に名前とメッセージを置く。capsule-render の `type=waving` 風の落ち着いたヘッダーを、自前の SVG で再現した。
- 技法:
  - SMIL `<animate attributeName="d">` で path の形を補間する（3 つのキーフレームでコマンド構成を揃える。`calcMode="spline"` で ease-in-out にする）。各層の周期は 9s / 7s / 11s とずらし、うねりが単調にならないようにした
  - CSS `@keyframes` で、波が下からせり上がる登場と、テキストのフェード＋スライドを行う
  - linearGradient（userSpaceOnUse）、feGaussianBlur による背後のぼかしグロー、clipPath による角丸
  - 参考にした系統: capsule-render（waving / wave）、GitHub README で定番の「波形フッター/ヘッダー」
- タイムライン:
  - 0〜1.9s: 波 3 層が 0.15s ずつずれて下からせり上がる
  - 0.3〜2.3s: 中央のグローが点灯する
  - 0.9s: 名前がフェードしながら上昇する（〜1.8s）
  - 1.3s: メッセージが続いて上昇する（〜2.2s）
  - 以降: 波が 7〜11s 周期でゆっくり揺れ続ける（ずっと繰り返す）
- 注意点:
  - テキストは `text-anchor="middle"` の中央揃えなので、フォントで幅が変わっても左右対称のまま崩れない。メッセージは左右に 150px 以上の余白がある
  - カード自体が暗い背景を持つため、ライト/ダークどちらのテーマでも同じ見た目になる
  - reduced-motion 時は、SMIL で動く path を `display:none` にし、静止版の path に切り替える（CSS からは SMIL を止められないため）

<a id="11"></a>

### 11. 星空と周回惑星

`11-starry-orbit.svg`

<img src="./11-starry-orbit.svg" alt="星空と周回惑星" width="100%" />

- コンセプト: 瞬く星空の中で、名前の周りを楕円軌道に沿って惑星と衛星が回り、ときどき流れ星が横切る宇宙テーマ。
- 技法:
  - 星 42 個（circle）。4 つのクラスで出現の遅延と twinkle の周期（3.2〜5.1s）を分け、まばらに瞬かせる。名前とメッセージの領域には星を置いていない
  - 流れ星は CSS `@keyframes` の translate と opacity で描く。周期 9s / 13s のうち最初の 7% だけ見え、残りは待機する（「ときどき」流れる）
  - SMIL `<animateMotion>` で、楕円の path（arc 2 本）に沿って惑星を 16s で周回させる。衛星は `begin="-7s"` で位相をずらす
  - 軌道線は stroke-dasharray / dashoffset で描画しながら登場させる
  - radialGradient の惑星、feGaussianBlur＋feMerge の発光、ぼかした楕円の星雲 2 つ、右下に見切れた輪付きの巨大惑星を配置
  - 参考にした系統: GitHub プロフィールで人気の starfield / space 系ヘッダー（瞬く星や流れ星の SVG）、オービットアニメーション
- タイムライン:
  - 0〜2.5s: 星雲がフェードインする
  - 0.1〜1.65s: 星が 4 グループに分かれて順に現れる
  - 0.4s: 巨大惑星がフェードインする
  - 0.6s: 名前がフェードインする（〜1.8s）
  - 1.2s: 軌道線を描く（〜2.8s）
  - 1.4s: メッセージが上昇する
  - 2.2s: 惑星と衛星が現れる
  - 以降: 星が瞬き続け、惑星が 16s で一周する。流れ星は 3s 以降 9s ごと、7.5s 以降 13s ごとに流れる
- 注意点:
  - 軌道（中心 425,96、rx275、ry46）は、名前（y≈70〜115）とメッセージ（y≈158〜170）の間を通る。名前の端（x≈235/615）では軌道が名前の上下に離れるので、グリフとは重ならない。ただし、極端に幅の広いフォントでは名前の端が軌道に近づく可能性がある
  - 惑星はテキストより手前に描くが、通り道は文字にかからない
  - カードに背景があるため、テーマに依存しない
  - reduced-motion 時は、animateMotion の惑星を静止版に切り替え、流れ星を非表示にし、瞬きを止める

<a id="12"></a>

### 12. シンセウェーブの夕日

`12-synthwave-sunset.svg`

<img src="./12-synthwave-sunset.svg" alt="シンセウェーブの夕日" width="100%" />

- コンセプト: 80 年代レトロウェーブ風。地平線に縞模様の夕日が昇り、ネオンピンクの遠近グリッドが手前へ流れ続ける。名前はネオンの明滅で点灯し、メッセージはタイプ風に表示される。
- 技法:
  - 遠近グリッド: 縦線 13 本は夕日の中心（690,150）を消失点とする放射線にした。横線 8 本は SMIL `<animateTransform type="translate">` で、等比数列（150+2·1.6^k）の位置から次の位置へ 1.4s で移動させ、繰り返すことで「手前に流れる」錯覚を作る。地平線付近はグラデーションの rect で溶かす
  - 夕日: linearGradient と、mask の黒帯（下に行くほど太くなる）で定番の縞模様を作る。clipPath で地平線より上だけを見せ、CSS translateY で昇らせる。背後のぼかしグローは breathe でゆっくり明滅する
  - 名前: italic＋縦グラデーションのクローム風文字。feFlood＋feComposite のピンクのネオングローを付け、CSS の不規則な opacity キーフレームで点灯時にちらつかせる
  - メッセージ: clipPath の rect を CSS `scaleX` と `steps(40)` で伸ばし、タイプライター風に表示する
  - 空に星 14 個（nth-child で瞬きの周期をずらす）
  - 参考にした系統: GitHub README やバナーで人気のシンセウェーブ / アウトラン（Outrun）系のグリッド＋サンセット表現
- タイムライン:
  - 0.2〜2.4s: 夕日が地平線から昇る
  - 0.4〜1.6s: グリッドがフェードインする（グリッドは最初から流れている）
  - 1.0s: 星が現れ、その後ずっと瞬く
  - 1.2〜2.3s: 名前がネオンのように明滅しながら点灯する
  - 2.2〜4.2s: メッセージをタイプ表示する
  - 3s 以降: 夕日のグローがゆっくり呼吸する
- 注意点:
  - メッセージは 14px の monospace で、x=56 から約 530px の幅になり、夕日（x≥618）との間に余裕がある。タイプ用のクリップは幅 560 で、フォント差を吸収する
  - 名前は左揃え・幅約 380px で、右側に大きな余白があるため、フォントで幅が変わっても崩れにくい
  - カードに背景があるため、テーマに依存しない
  - reduced-motion 時は、SMIL で動くグリッド線を静止版の横線に切り替え、夕日・名前・メッセージは最終状態で表示する
