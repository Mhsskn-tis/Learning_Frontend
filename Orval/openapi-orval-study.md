---
marp: true
theme: default
paginate: true
style: |
  :root {
    --color-primary: #0066cc;
    --color-accent: #e85d04;
    --color-bg: #f8f9fa;
    --color-text: #1a1a2e;
    --color-muted: #6c757d;
    --color-code-bg: #282c34;
    --color-green: #2d9a4e;
  }

  section {
    background-color: #ffffff;
    color: var(--color-text);
    font-family: 'Hiragino Sans', 'Noto Sans JP', 'Yu Gothic', sans-serif;
    font-size: 20px;
  }

  h1 {
    color: var(--color-primary);
    font-size: 2em;
    border-bottom: 3px solid var(--color-primary);
    padding-bottom: 0.2em;
    margin-bottom: 0.6em;
  }

  h2 {
    color: var(--color-primary);
    font-size: 1.5em;
    margin-bottom: 0.5em;
  }

  h3 {
    color: var(--color-accent);
    font-size: 1.1em;
    margin-bottom: 0.3em;
  }

  code {
    background: #f0f4f8;
    border-radius: 4px;
    padding: 1px 5px;
    font-size: 0.9em;
    color: #c0392b;
  }

  pre {
    background: var(--color-code-bg);
    border-radius: 8px;
    padding: 0.5em 0.8em;
    font-size: 0.72em;
    color: #abb2bf;
    margin: 0.3em 0;
  }

  pre code {
    background: transparent;
    color: #abb2bf;
    padding: 0;
    line-height: 1.5;
  }

  /* highlight.js — YAML/TypeScript syntax colors
     pre code を前置して specificity を上げ !important で theme を上書き */
  pre code .hljs-attr,
  pre code .hljs-selector-tag        { color: #e06c75 !important; }  /* YAML keys */
  pre code .hljs-string,
  pre code .hljs-template-variable   { color: #98c379 !important; }  /* 文字列 */
  pre code .hljs-number,
  pre code .hljs-literal             { color: #d19a66 !important; }  /* 数値/true/false/null */
  pre code .hljs-comment             { color: #7f848e !important; font-style: italic; }
  pre code .hljs-keyword             { color: #c678dd !important; }  /* import/const/return */
  pre code .hljs-built_in,
  pre code .hljs-type                { color: #56b6c2 !important; }  /* Promise/配列型 */
  pre code .hljs-title,
  pre code .hljs-title.function_     { color: #61afef !important; }  /* 関数名 */
  pre code .hljs-property            { color: #e5c07b !important; }  /* オブジェクトキー */
  pre code .hljs-operator            { color: #56b6c2 !important; }
  pre code .hljs-meta                { color: #be5046 !important; }  /* @decorators */
  pre code .hljs-variable,
  pre code .hljs-params,
  pre code .hljs-punctuation         { color: #abb2bf !important; }

  strong {
    color: var(--color-accent);
  }

  blockquote {
    border-left: 4px solid var(--color-primary);
    background: #eef4ff;
    margin: 0.3em 0;
    padding: 0.35em 0.8em;
    border-radius: 0 6px 6px 0;
    color: #2c3e50;
    font-style: normal;
    font-size: 0.9em;
  }

  table {
    border-collapse: collapse;
    width: 100%;
    font-size: 0.85em;
  }

  th {
    background: var(--color-primary);
    color: white;
    padding: 0.5em 0.8em;
    text-align: left;
  }

  td {
    border: 1px solid #dee2e6;
    padding: 0.4em 0.8em;
  }

  tr:nth-child(even) td {
    background: #f8f9fa;
  }

  .tag {
    display: inline-block;
    background: var(--color-primary);
    color: white;
    border-radius: 20px;
    padding: 2px 12px;
    font-size: 0.75em;
    margin: 2px;
  }

  .tag-green {
    background: var(--color-green);
  }

  .tag-orange {
    background: var(--color-accent);
  }

  .box {
    background: #eef4ff;
    border: 1px solid #c5d9f5;
    border-radius: 8px;
    padding: 0.5em 0.8em;
    margin: 0.3em 0;
    font-size: 0.9em;
  }

  .warning-box {
    background: #fff3cd;
    border: 1px solid #ffc107;
    border-radius: 8px;
    padding: 0.5em 0.8em;
    margin: 0.3em 0;
    font-size: 0.9em;
  }

  .success-box {
    background: #d4edda;
    border: 1px solid #28a745;
    border-radius: 8px;
    padding: 0.5em 0.8em;
    margin: 0.3em 0;
    font-size: 0.9em;
  }

  section.cover {
    background: linear-gradient(135deg, #0a2a6e 0%, #0066cc 60%, #004499 100%);
    color: white;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: flex-start;
    padding: 60px 80px;
  }

  section.cover h1 {
    color: white;
    border-bottom: 3px solid rgba(255,255,255,0.4);
    font-size: 2.4em;
    line-height: 1.3;
    margin-bottom: 0.4em;
  }

  section.cover h2 {
    color: rgba(255,255,255,0.75);
    font-size: 1.1em;
    font-weight: normal;
    margin: 0;
  }

  section.cover p {
    color: rgba(255,255,255,0.6);
    font-size: 0.85em;
    margin-top: 2em;
  }

  section.section-divider {
    background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
    color: white;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding-left: 80px;
  }

  section.section-divider h1 {
    color: white;
    border-bottom: 3px solid var(--color-accent);
    font-size: 2.2em;
  }

  section.section-divider p {
    color: rgba(255,255,255,0.65);
    font-size: 1em;
    margin-top: 0.5em;
  }

  section.appendix {
    background: #f0f4f8;
  }

  section.appendix h1 {
    color: #495057;
    border-bottom-color: #adb5bd;
  }

  /* 見えなくなっていたトークンの色 */
  pre code .hljs-name                { color: #e06c75 !important; }  /* JSXタグ名 */
  pre code .hljs-subst,
  pre code .hljs-tag,
  pre code .hljs-bullet,
  pre code .hljs-code,
  pre code .hljs-emphasis,
  pre code .hljs-strong              { color: #abb2bf !important; }  /* ${...}・YAMLの- など */
  pre code .hljs-section             { color: #61afef !important; }  /* Markdown見出し */

  /* 図（SVG） */
  svg.flow {
    display: block;
    width: 100%;
    height: auto;
    margin: 0.3em 0 0.4em;
  }

  .stepnav {
    position: absolute;
    top: 24px;
    right: 70px;
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 14px;
    font-weight: 700;
  }
  .stepnav span {
    padding: 3px 14px;
    border-radius: 999px;
    background: #eef2f7;
    color: #94a3b8;
  }
  .stepnav span.on {
    background: #0066cc;
    color: #fff;
  }
  .stepnav span.arr {
    background: none;
    padding: 0;
    color: #cbd5e1;
  }
  .lead {
    font-size: 21px;
    margin: -0.3em 0 0.7em;
  }

  .small-note {
    font-size: 0.8em;
    color: var(--color-muted);
  }

  /* 2列レイアウト */
  .cols {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
    gap: 20px;
    align-items: start;
  }

  .cols pre {
    font-size: 0.66em;
  }

  /* 情報量の多い表を少し小さく */
  .compact table {
    font-size: 0.78em;
  }

  /* コード比較（違う行をハイライト） */
  .cmp {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
    gap: 16px;
    margin-bottom: 0.6em;
  }

  .cmp-h {
    font-weight: bold;
    color: var(--color-primary);
    margin: 0 0 6px;
  }

  pre.cmp-code {
    font-size: 0.6em;
    line-height: 2;
    padding: 10px 8px;
    margin: 0;
    color: #abb2bf;
    white-space: pre;
    overflow: hidden;
  }

  pre.cmp-code .l {
    display: block;
    padding: 0 6px;
    border-radius: 4px;
  }

  pre.cmp-code .hl {
    background: rgba(232, 93, 4, 0.3);
    color: #fff;
    box-shadow: inset 3px 0 0 #e85d04;
  }

  pre.cmp-code .ph {
    color: #7f848e;
    font-style: italic;
  }

  pre.cmp-code .n {
    display: inline-block;
    width: 3.3em;
    color: #fdba74;
    font-weight: bold;
  }

---

<!-- _class: cover -->

# OpenAPI.yamlからの自動生成-Orvalの利用

勉強会資料 — 2026 · チーム力向上施策（フロントエンドチーム）

情報は2026年12月時点（Orval v8.52.0 で生成結果を確認）

---

## 本日のアジェンダ

1. **OpenAPIとは** — APIを「仕様書」で管理する考え方
2. **Orvalとは** — OpenAPIからTypeScriptコードを自動生成
3. **FetchとAxiosで生成結果はどう違う？**
4. **Axios custom instance** — BASE URL・共通エラー処理の入れ方
5. **AI時代のOrval活用** — AIとOrvalの役割分担と、PJへの組み込み
6. **まとめ** — 今日のポイントとディスカッション
7. **（Appendix）よく使う設定・類似ツール**（配布資料）

<br>

> **前提知識の確認**
> REST APIの概念（エンドポイント・リクエスト・レスポンス）を知っていれば問題ありません。
> これまでの回とつながる箇所には <span class="tag tag-green">過去の回</span>、今後の回につながる箇所には <span class="tag tag-orange">今後の回</span> のラベルを付けています。

---

<!-- _class: section-divider -->

# 1. OpenAPIとは

API仕様を「機械が読める形式」で書く業界標準

---

## OpenAPIが解決する問題

**バックエンドとフロントエンドのあいだに起きがちなこと**

<br>

```
バックエンド：「/api/todos を作りました！」
フロントエンド：「レスポンスの型は？」
バックエンド：「Slackに書いたやつ見て」
フロントエンド：（3ヶ月前の仕様と違う…）
```

<br>

| よくある問題 | 影響 |
|---|---|
| ドキュメントが古い・不正確 | 型定義ミスによるランタイムエラー |
| 仕様変更の伝達漏れ | デバッグに時間を取られる |
| チームごとに書き方がバラバラ | 認識齟齬・手戻り |

---

## OpenAPIとは

> **OpenAPI Specification（OAS）** は、HTTP APIを記述するための、言語に依存しない標準フォーマットです。
> — OpenAPI Initiative

<br>

- 元は **Swagger**。2015年にSmartBear社が寄贈し、**OpenAPI Initiative**（Linux Foundation傘下）が発足
- **YAML** または **JSON** で記述する
- 人も読めるし、**ツールも読める**

<br>

<div class="box">

**ひとことで言うと：** APIの「何ができるか」「どんなデータを送受信するか」を、人間もツールも読める形で定義するフォーマット。

</div>

---

## バージョンの流れ

| 版 | 時期 | ポイント |
|---|---|---|
| Swagger 2.0 | 〜2015 | OpenAPIの前身（Orvalも読み込める） |
| OpenAPI 3.0 | 2017 | 構造を大きく整理（`components` など） |
| OpenAPI 3.1 | 2021 | JSON Schema 2020-12 と整合 |
| **OpenAPI 3.2** | **2025年9月** | 階層タグ・ストリーミングなどを追加 |

<br>

- 3.1 → 3.2 は **破壊的変更なし**
- 現場で一番よく見るのは **3.0 / 3.1**。ツールがどの版に対応しているかは個別に確認する

---

## OpenAPI仕様の基本構造

```yaml
openapi: "3.1.0"
info: { title: Todo API, version: "1.0.0" }
paths:
  /todos/{todoId}:
    get:
      operationId: getTodo        # ← 生成される関数名の元になる
      tags: [todos]               # ← 生成ファイルを分ける単位になる
      parameters:
        - { name: todoId, in: path, required: true, schema: { type: integer } }
      responses:
        "200":
          description: 成功
          content:
            application/json:
              schema: { $ref: "#/components/schemas/Todo" }
components:
  schemas:
    Todo:
      type: object
      properties:
        id:    { type: integer }
        title: { type: string }
        done:  { type: boolean }
      required: [id, title, done]
```

---

## 主要な構成要素

| 要素 | 説明 |
|---|---|
| `info` | APIのタイトル・バージョン・説明 |
| `servers` | APIのベースURL |
| `paths` | エンドポイント一覧（URL × HTTPメソッド） |
| `operationId` | 操作ごとの名前。**Orvalの関数名・hook名の元** |
| `tags` | 操作のグループ分け。**Orvalのファイル分割の単位** |
| `components/schemas` | 再利用可能なデータ型定義 |
| `components/securitySchemes` | 認証方式の定義（JWT・APIキー等） |

<br>

**`$ref` によるスキーマ再利用が重要**

```yaml
# 一度定義すれば何度でも参照できる
schema:
  $ref: "#/components/schemas/Todo"
```

---

## OpenAPIがもたらすもの

<svg class="flow" viewBox="0 0 1120 305" xmlns="http://www.w3.org/2000/svg" font-family="'Hiragino Sans','Noto Sans JP','Yu Gothic',sans-serif">
<defs><marker id="Ca" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#475569"/></marker><marker id="Cb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#0066cc"/></marker><marker id="Co" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#e85d04"/></marker></defs>
<rect x="20" y="92" width="242" height="116" rx="10" fill="#fff" stroke="#0066cc" stroke-width="2.5"/>
<text x="141" y="142" font-size="21" font-weight="700" fill="#0066cc" text-anchor="middle" font-family="monospace">openapi.yaml</text>
<text x="141" y="172" font-size="14" fill="#1a1a2e" text-anchor="middle">単一の信頼できる情報源</text>
<path d="M262 150 C300 150 300 39 334 39" fill="none" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<rect x="338" y="10" width="320" height="58" rx="10" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="498" y="45" font-size="17" font-weight="700" fill="#0066cc" text-anchor="middle">Swagger UI</text>
<line x1="658" y1="39" x2="706" y2="39" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<rect x="710" y="10" width="400" height="58" rx="10" fill="#eef4ff" stroke="#c5d9f5" stroke-width="1.5"/>
<text x="730" y="45" font-size="17" fill="#1a1a2e">APIドキュメント（HTML）</text>
<path d="M262 150 C300 150 300 111 334 111" fill="none" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<rect x="338" y="82" width="320" height="58" rx="10" fill="#0066cc" stroke="#0066cc" stroke-width="2"/>
<text x="498" y="117" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">Orval / openapi-generator</text>
<line x1="658" y1="111" x2="706" y2="111" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<rect x="710" y="82" width="400" height="58" rx="10" fill="#eef4ff" stroke="#c5d9f5" stroke-width="1.5"/>
<text x="730" y="117" font-size="17" fill="#1a1a2e">クライアントコード</text>
<path d="M262 150 C300 150 300 183 334 183" fill="none" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<rect x="338" y="154" width="320" height="58" rx="10" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="498" y="189" font-size="17" font-weight="700" fill="#0066cc" text-anchor="middle">Prism / Mockoon</text>
<line x1="658" y1="183" x2="706" y2="183" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<rect x="710" y="154" width="400" height="58" rx="10" fill="#eef4ff" stroke="#c5d9f5" stroke-width="1.5"/>
<text x="730" y="189" font-size="17" fill="#1a1a2e">モックサーバー</text>
<path d="M262 150 C300 150 300 255 334 255" fill="none" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<rect x="338" y="226" width="320" height="58" rx="10" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="498" y="261" font-size="17" font-weight="700" fill="#0066cc" text-anchor="middle">oapi-codegen</text>
<line x1="658" y1="255" x2="706" y2="255" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<rect x="710" y="226" width="400" height="58" rx="10" fill="#eef4ff" stroke="#c5d9f5" stroke-width="1.5"/>
<text x="730" y="261" font-size="17" fill="#1a1a2e">サーバースタブ（Go 等）</text>
<text x="1110" y="300" font-size="12.5" fill="#64748b" text-anchor="end">青塗り：今日の主役（Orval）</text>
</svg>

<br>

<div class="success-box">

**メリット：** YAMLを1ファイル管理するだけで、ドキュメント・クライアント・モックが自動生成できる

</div>

---

## Design-first と Code-first

OpenAPIを「いつ・誰が」書くかには、2つの流派がある

| | Design-first | Code-first |
|---|---|---|
| **順番** | 先にOpenAPIを書く → 実装 | 先にAPIを実装 → OpenAPIを出力 |
| **向いている場面** | フロントとバックで先に約束したい | 既存のバックエンドがある |
| **フロントの動き** | 仕様が決まった時点で開発を始められる | 出力されたOpenAPIを取り込む |

<br>

- OpenAPI公式のベストプラクティスは **Design-first を推奨**
- どちらでも大事なのは **情報を1か所にすること**（二重管理するとズレる）

---

<!-- _class: section-divider -->

# 2. Orvalとは

OpenAPI → TypeScript クライアントを自動生成するツール

---

## Orvalとは

> **Orval** は OpenAPI 仕様から TypeScript のクライアントコード・型定義・テスト用モックを生成するコードジェネレーターです。
> — orval.dev

<br>

- オープンソース（MIT ライセンス）。OpenAPI v3 / Swagger v2 を読み込める
- **TanStack Query / SWR / Fetch / Axios** など主要ライブラリに対応
- 設定ファイル（`orval.config.ts`）で細かく制御できる
- **MSW（Mock Service Worker）** のモックも生成できる

<br>

<div class="box">

**ひとことで言うと：** OpenAPIのYAMLから「型安全なAPIフック」を自動生成してくれるツール

</div>

---

## 全体像：OpenAPI・Orval とこれまでの回のつながり

<svg class="flow" viewBox="0 0 1120 465" xmlns="http://www.w3.org/2000/svg" font-family="'Hiragino Sans','Noto Sans JP','Yu Gothic',sans-serif">
<defs><marker id="Aa" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#475569"/></marker><marker id="Ab" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#0066cc"/></marker><marker id="Ao" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#e85d04"/></marker></defs>
<rect x="10" y="165" width="170" height="120" rx="10" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="95" y="210" font-size="19" font-weight="700" fill="#0066cc" text-anchor="middle" font-family="monospace">openapi.yaml</text>
<text x="95" y="238" font-size="14" fill="#1a1a2e" text-anchor="middle">APIの約束事</text>
<text x="95" y="260" font-size="12.5" fill="#64748b" text-anchor="middle">（唯一の情報源）</text>
<line x1="180" y1="225" x2="216" y2="225" stroke="#475569" stroke-width="2" marker-end="url(#Aa)"/>
<rect x="220" y="175" width="150" height="100" rx="10" fill="#0066cc"/>
<text x="295" y="214" font-size="24" font-weight="700" fill="#fff" text-anchor="middle">Orval</text>
<text x="295" y="240" font-size="14" fill="#fff" text-anchor="middle" font-family="monospace">npx orval</text>
<text x="295" y="261" font-size="12" fill="#dbeafe" text-anchor="middle" font-family="monospace">orval.config.ts</text>
<path d="M370 225 C400 225 398 45 426 45" fill="none" stroke="#475569" stroke-width="2" marker-end="url(#Aa)"/>
<path d="M370 225 C400 225 398 158 426 158" fill="none" stroke="#475569" stroke-width="2" marker-end="url(#Aa)"/>
<path d="M370 225 C400 225 398 281 426 281" fill="none" stroke="#475569" stroke-width="2" marker-end="url(#Aa)"/>
<path d="M370 225 C400 225 398 381 426 381" fill="none" stroke="#475569" stroke-width="2" marker-end="url(#Aa)"/>
<rect x="430" y="12" width="330" height="66" rx="10" fill="#fff" stroke="#0066cc" stroke-width="1.5"/>
<text x="446" y="40" font-size="17" font-weight="700" fill="#1a1a2e">型（TypeScript）</text>
<text x="446" y="63" font-size="12.5" fill="#64748b" font-family="monospace">interface Todo { id; title; done }</text>
<rect x="430" y="92" width="330" height="132" rx="10" fill="#fff" stroke="#0066cc" stroke-width="1.5"/>
<text x="446" y="120" font-size="17" font-weight="700" fill="#1a1a2e">通信関数・queryKey・hooks</text>
<text x="446" y="142" font-size="12.5" fill="#64748b" font-family="monospace">getTodo / useGetTodo など</text>
<rect x="446" y="152" width="156" height="22" rx="11" fill="#2d9a4e"/><text x="524.0" y="168" font-size="12.5" font-weight="700" fill="#fff" text-anchor="middle">第3回 TanStack Query</text>
<text x="446" y="195" font-size="13" fill="#0066cc">通信の中身 … <tspan font-weight="700">3章 Fetch / Axios</tspan></text>
<text x="446" y="214" font-size="13" fill="#0066cc">共通処理 … <tspan font-weight="700">4章 custom instance</tspan></text>
<rect x="430" y="238" width="330" height="86" rx="10" fill="#fff" stroke="#0066cc" stroke-width="1.5"/>
<text x="446" y="266" font-size="17" font-weight="700" fill="#1a1a2e">Zodスキーマ</text>
<text x="446" y="288" font-size="13" fill="#64748b">実行時のデータ検証</text>
<rect x="446" y="296" width="86" height="22" rx="11" fill="#2d9a4e"/><text x="489.0" y="312" font-size="12.5" font-weight="700" fill="#fff" text-anchor="middle">第2回 Zod</text>
<rect x="430" y="338" width="330" height="86" rx="10" fill="#fff" stroke="#0066cc" stroke-width="1.5"/>
<text x="446" y="366" font-size="17" font-weight="700" fill="#1a1a2e">MSWモック・ダミーデータ</text>
<text x="446" y="388" font-size="13" fill="#64748b">偽のAPIレスポンス</text>
<rect x="446" y="396" width="128" height="22" rx="11" fill="#e85d04"/><text x="510.0" y="412" font-size="12.5" font-weight="700" fill="#fff" text-anchor="middle">次回 第5回 MSW</text>
<path d="M760 45 C790 45 790 100 818 100" fill="none" stroke="#475569" stroke-width="2" marker-end="url(#Aa)"/>
<line x1="760" y1="150" x2="818" y2="150" stroke="#475569" stroke-width="2" marker-end="url(#Aa)"/>
<line x1="760" y1="281" x2="818" y2="281" stroke="#475569" stroke-width="2" marker-end="url(#Aa)"/>
<line x1="760" y1="381" x2="818" y2="381" stroke="#475569" stroke-width="2" marker-end="url(#Aa)"/>
<rect x="820" y="70" width="290" height="110" rx="10" fill="#eef4ff" stroke="#0066cc" stroke-width="2"/>
<text x="836" y="102" font-size="17" font-weight="700" fill="#0066cc">画面（コンポーネント）</text>
<text x="836" y="128" font-size="13" fill="#1a1a2e" font-family="monospace">useGetTodo(id)</text>
<text x="836" y="150" font-size="13" fill="#1a1a2e">を呼ぶだけ。URL・型・queryKey</text>
<text x="836" y="168" font-size="13" fill="#1a1a2e">は書かない</text>
<rect x="820" y="246" width="290" height="70" rx="10" fill="#eef4ff" stroke="#0066cc" stroke-width="2"/>
<text x="836" y="274" font-size="16" font-weight="700" fill="#0066cc">入力・レスポンスの検証</text>
<text x="836" y="298" font-size="13" fill="#1a1a2e">フォームや受け取ったデータ</text>
<rect x="820" y="346" width="290" height="70" rx="10" fill="#eef4ff" stroke="#0066cc" stroke-width="2"/>
<text x="836" y="374" font-size="16" font-weight="700" fill="#0066cc">バックエンド無しで開発・テスト</text>
<text x="836" y="398" font-size="13" fill="#1a1a2e">画面を先に作れる</text>
<text x="560" y="455" font-size="15" font-weight="700" fill="#e85d04" text-anchor="middle">yaml を直して再生成すれば、型・hooks・Zod・モックがまとめて追従する</text>
</svg>

<span class="tag tag-green">過去の回</span> で手書きしたものが、OpenAPIから **まとめて生成される**。3章・4章は「通信関数」の中身の話

---

## この先に出てくる用語

| 用語 | ひとことで |
|---|---|
| **hooks** | Reactのコンポーネントから使う `useXxx` という関数 |
| **TanStack Query** | サーバーのデータ取得とキャッシュを管理するライブラリ（旧称 React Query） |
| **queryKey** | TanStack Queryがキャッシュを見分けるためのキー |
| **MSW** | APIリクエストを横取りして、偽のレスポンスを返すライブラリ |
| **Faker** | それらしいダミーデータを作るライブラリ |
| **mutator** | Orvalの生成コードに「自分で作った通信関数」を差し込む仕組み |
| **interceptor** | Axiosで、全リクエスト・全レスポンスに共通の処理を挟む仕組み |

---

## Orvalがなぜ必要か

<span class="tag tag-green">第3回 TanStack Query</span>

**第3回で手書きしたコードと同じ形です**

```typescript
// 通信関数（手書き）
export async function fetchUsers(): Promise<User[]> {
  const res = await fetch('/api/users');
  if (!res.ok) throw new Error('failed');
  return res.json();
}

// hooks（手書き）
const { data, isPending, isError } = useQuery({
  queryKey: ['users'],
  queryFn: fetchUsers,
});
```

- APIが100本あれば、通信関数・queryKey・型を **100本ぶん書く** 必要がある
- `User` 型がバックエンドの仕様と **ズレても気づけない**

→ **これを OpenAPI から自動生成するのが Orval**

---

## Orvalが作るもの

<svg class="flow" viewBox="0 0 1120 250" xmlns="http://www.w3.org/2000/svg" font-family="'Hiragino Sans','Noto Sans JP','Yu Gothic',sans-serif">
<defs><marker id="Ba" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#475569"/></marker><marker id="Bb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#0066cc"/></marker><marker id="Bo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#e85d04"/></marker></defs>
<rect x="10" y="80" width="230" height="100" rx="10" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="125" y="122" font-size="20" font-weight="700" fill="#0066cc" text-anchor="middle" font-family="monospace">openapi.yaml</text>
<text x="125" y="150" font-size="14" fill="#1a1a2e" text-anchor="middle">約束事（API仕様）</text>
<line x1="240" y1="130" x2="296" y2="130" stroke="#475569" stroke-width="2" marker-end="url(#Ba)"/>
<rect x="335" y="0" width="170" height="40" rx="6" fill="#fff" stroke="#64748b" stroke-width="1.5" stroke-dasharray="5 4"/>
<text x="420" y="26" font-size="14" fill="#1a1a2e" text-anchor="middle" font-family="monospace">orval.config.ts</text>
<line x1="420" y1="40" x2="420" y2="76" stroke="#64748b" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#Ba)"/>
<text x="430" y="64" font-size="12" fill="#64748b">設定を読む</text>
<rect x="300" y="80" width="240" height="100" rx="10" fill="#0066cc"/>
<text x="420" y="124" font-size="22" font-weight="700" fill="#fff" text-anchor="middle" font-family="monospace">npx orval</text>
<text x="420" y="152" font-size="14" fill="#fff" text-anchor="middle">まとめて生成</text>
<line x1="540" y1="130" x2="584" y2="130" stroke="#475569" stroke-width="2"/>
<line x1="584" y1="36" x2="584" y2="210" stroke="#475569" stroke-width="2"/>
<line x1="584" y1="36" x2="606" y2="36" stroke="#475569" stroke-width="2" marker-end="url(#Ba)"/>
<rect x="610" y="12" width="500" height="48" rx="8" fill="#fff" stroke="#0066cc" stroke-width="1.5"/>
<text x="624" y="43" font-size="19" font-weight="700" fill="#e85d04">①</text>
<text x="662" y="42" font-size="16" font-weight="700" fill="#0066cc">型</text>
<text x="1094" y="42" font-size="14" fill="#64748b" text-anchor="end" font-family="monospace">Todo など</text>
<line x1="584" y1="94" x2="606" y2="94" stroke="#475569" stroke-width="2" marker-end="url(#Ba)"/>
<rect x="610" y="70" width="500" height="48" rx="8" fill="#fff" stroke="#0066cc" stroke-width="1.5"/>
<text x="624" y="101" font-size="19" font-weight="700" fill="#e85d04">②</text>
<text x="662" y="100" font-size="16" font-weight="700" fill="#0066cc">通信関数</text>
<text x="1094" y="100" font-size="14" fill="#64748b" text-anchor="end" font-family="monospace">getTodo など</text>
<line x1="584" y1="152" x2="606" y2="152" stroke="#475569" stroke-width="2" marker-end="url(#Ba)"/>
<rect x="610" y="128" width="500" height="48" rx="8" fill="#fff" stroke="#0066cc" stroke-width="1.5"/>
<text x="624" y="159" font-size="19" font-weight="700" fill="#e85d04">③</text>
<text x="662" y="158" font-size="16" font-weight="700" fill="#0066cc">hooks</text>
<text x="1094" y="158" font-size="14" fill="#64748b" text-anchor="end" font-family="monospace">useGetTodo など</text>
<line x1="584" y1="210" x2="606" y2="210" stroke="#475569" stroke-width="2" marker-end="url(#Ba)"/>
<rect x="610" y="186" width="500" height="48" rx="8" fill="#fff" stroke="#0066cc" stroke-width="1.5"/>
<text x="624" y="217" font-size="19" font-weight="700" fill="#e85d04">④</text>
<text x="662" y="216" font-size="16" font-weight="700" fill="#0066cc">MSWモック・ダミーデータ</text>
<text x="1094" y="216" font-size="14" fill="#64748b" text-anchor="end" font-family="monospace">getTodosMock など</text>
</svg>

<br>

- 1つの定義から、画面実装に必要な部品が **まとめて** 出てくる
- 仕様が変わったら **再生成するだけ**
- 型が変われば **コンパイルエラーで気づける**

---

## Orvalのセットアップ

**① インストール**（開発用の依存として）

```bash
npm install -D orval
```

**② 設定ファイル `orval.config.ts` をプロジェクト直下に作る**（次のスライド）

**③ 生成実行**

```bash
npx orval            # 設定ファイルを自動で探して生成
npx orval --watch    # 仕様の変更を監視して再生成
```

<br>

- Orval v8 は **Node.js 22.18 以上** が必要

---

## 設定ファイルの例

```typescript
// orval.config.ts
import { defineConfig } from 'orval';

export default defineConfig({
  todo: {
    input: {
      target: './openapi.yaml',              // 読み込むOpenAPI仕様
    },
    output: {
      target: './src/api/generated',         // 生成先
      schemas: './src/api/generated/model',  // 型の生成先
      mode: 'tags-split',                    // タグごとにファイルを分割
      client: 'react-query',                 // TanStack Query の hooks を生成
      mock: true,                            // MSWモックも生成
    },
  },
});
```

<br>

`mode`：`single`（1ファイル・既定）／`split`／`tags`／`tags-split` など

---

## 注意：`client` は必ず明示する

| 設定 | 何を決めるか | 省略したとき（v8） |
|---|---|---|
| `client` | 生成するコードの種類（hooksを作るか等） | **`axios-functions`**（axiosを使う関数だけ） |
| `httpClient` | hooksの中で使う通信の実装 | **`fetch`** |

**主な指定値**

- `client`
  - **hooks を作る**：`react-query`（TanStack Query）・`swr` など
  - **通信関数だけ**：`fetch`・`axios`
  - **検証スキーマ**：`zod`
- `httpClient`：`fetch`（既定）・`axios`

<span class="small-note">※ ほかにも Vue・Angular 向けやサーバー向けの値がある（公式ドキュメント参照）</span>

<div class="warning-box">

**`client` は必ず明示する。** 書き忘れると hooks は出ず、**axios が必要な関数** だけが出る（`httpClient` の違いは3章で）

</div>

---

## 実行すると…

```text
$ npx orval
🍻 orval v8.52.0 - A swagger client generator for typescript
todo - 🎉 Todo API - Your OpenAPI spec has been converted into ready to use orval!

src/api/generated/
├── index.ts
├── model/
│   ├── index.ts
│   └── todo.ts           ← 型
└── todos/                ← OpenAPI の tags 単位
    ├── todos.ts          ← 通信関数 + hooks
    ├── todos.msw.ts      ← MSW ハンドラー
    └── todos.faker.ts    ← ダミーデータ生成
```

<br>

`tags: [todos]` を付けた操作が `todos/` にまとまる

---

## Orvalが作るもの ① 型

```typescript
/**
 * Generated by orval 🍺
 * Do not edit manually.
 * Todo API
 * OpenAPI spec version: 1.0.0
 */

export interface Todo {
  id: number;
  title: string;
  done: boolean;
}
```

<br>

- OpenAPIで `required` に書いた項目は必須、それ以外は `?`（任意）になる
- 先頭に **「Do not edit manually.」** → 生成物は **手で直さない**
- 直したいときは **OpenAPI か設定を直して再生成**

---

## Orvalが作るもの ②③ 通信関数と hooks（既定の fetch 版）

<span class="tag tag-green">第3回 TanStack Query</span>

```typescript
// 通信関数：operationId: getTodo → getTodo
export const getTodo = async (todoId: number, options?: RequestInit)
  : Promise<getTodoResponse> => {
  const res = await fetch(getGetTodoUrl(todoId), { ...options, method: 'GET' });
  // …レスポンスを読み取って { data, status, headers } で返す
};

// queryKey も自動生成
export const getGetTodoQueryKey = (todoId: number) => [`/todos/${todoId}`] as const;

// hooks：useQuery に queryKey・queryFn を組み立てて渡している
export function useGetTodo(todoId: number, options?: { /* query / fetch の設定 */ }) { … }
```

- 第3回で手書きした **通信関数・queryKey・useQuery** が、まとめて出てくる
- `todoId` は OpenAPI で `integer` → `number` に **型が強制される**

---

## 使ってみる：生成された hooks をコンポーネントで呼ぶ（fetch 版）

```tsx
import { useGetTodo } from '@/api/generated/todos/todos';

export function TodoDetail({ id }: { id: number }) {
  const { data, isPending, isError } = useGetTodo(id);

  if (isPending) return <p>読み込み中…</p>;
  if (isError) return <p>通信エラー</p>;
  if (data.status !== 200) return <p>見つかりませんでした</p>;
  return <p>{data.data.title}</p>;   // title は string 型
}
```

<br>

- 自分で書くのは **画面のロジックだけ**。URL・型・queryKey は書かない
- `data.data` / `data.status` になっている理由は、次の章で説明します
- `QueryClientProvider` の設定は第3回と同じ

<!-- このコードは Orval v8.52.0 の生成物に対して型チェック済み -->

---

## Orvalが作るもの ④ MSWモック・ダミーデータ

<span class="tag tag-orange">次回 第5回 MSW・Mockoon</span>

`mock: true` を追加するだけで、**MSWハンドラー** と **ダミーデータ** が生成される

```typescript
// todos.msw.ts（自動生成）から使えるもの
getTodosMock()                // todos タグの全ハンドラーの配列
getGetTodoMockHandler(...)    // getTodo 1本分のハンドラー（レスポンスを差し替え可）

// テストでの使い方
const server = setupServer(...getTodosMock());

server.use(
  getGetTodoMockHandler({ id: 1, title: '牛乳を買う', done: false }),
);
```

- バックエンドが未完成でも **画面を作り始められる**
- モックも OpenAPI から生成されるので **仕様とズレにくい**
- MSWそのものの使い方は **次回（第5回）** で詳しく扱います

---

## Orvalを導入するメリット

- **APIの追加が速い**：仕様を更新して `npx orval` を実行するだけ
- **仕様変更に強い**：再生成で追従。仕様とのズレは **型エラーで検出** できる
- **型が正確**：スキーマから厳密に生成されるので、書き漏れや写し間違いがない
- **冪等性（再現性）**：同じ仕様・設定・版なら **毎回同じコード** が出る
- **バックエンドを待たずに開発できる**：偽のAPI（MSWのモック）も仕様から生成されるので、APIが未完成でも画面づくりやテストを始められる

<br>

> **冪等性：** 同じ入力から何度実行しても、同じ結果になること。レビューは「仕様の差分」だけ見ればよくなる

---

<!-- _class: section-divider -->

# 3. FetchとAxiosで生成結果はどう違う？

`httpClient` の設定1つで、生成コードと使い方が変わる

---

## hooks と 通信 は役割が別

<span class="tag tag-green">第1回 Roadmap</span>

第1回の「API Calls」：**Axiosは通信だけを担当。キャッシュ管理は TanStack Query と組み合わせる**

<br>

<svg class="flow" viewBox="0 0 1120 250" xmlns="http://www.w3.org/2000/svg" font-family="'Hiragino Sans','Noto Sans JP','Yu Gothic',sans-serif">
<defs><marker id="Da" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#475569"/></marker><marker id="Db" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#0066cc"/></marker><marker id="Do" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#e85d04"/></marker></defs>
<rect x="0" y="40" width="200" height="110" rx="10" fill="#fff" stroke="#64748b" stroke-width="2"/>
<text x="100" y="88" font-size="18" font-weight="700" fill="#1a1a2e" text-anchor="middle">コンポーネント</text>
<text x="100" y="116" font-size="13" fill="#64748b" text-anchor="middle" font-family="monospace">useGetTodo(id)</text>
<line x1="200" y1="95" x2="266" y2="95" stroke="#475569" stroke-width="2" marker-end="url(#Da)"/>
<text x="233" y="84" font-size="12" fill="#475569" text-anchor="middle">呼ぶ</text>
<rect x="270" y="40" width="280" height="110" rx="10" fill="#eef4ff" stroke="#0066cc" stroke-width="2"/>
<text x="410" y="84" font-size="19" font-weight="700" fill="#0066cc" text-anchor="middle">TanStack Query</text>
<text x="410" y="112" font-size="13.5" fill="#1a1a2e" text-anchor="middle">キャッシュ・ローディング状態の管理</text>
<line x1="550" y1="95" x2="616" y2="95" stroke="#475569" stroke-width="2" marker-end="url(#Da)"/>
<text x="583" y="84" font-size="12" fill="#475569" text-anchor="middle">queryFn</text>
<rect x="620" y="40" width="280" height="110" rx="10" fill="#fff4e6" stroke="#e85d04" stroke-width="2"/>
<text x="760" y="84" font-size="19" font-weight="700" fill="#e85d04" text-anchor="middle">通信関数 getTodo</text>
<text x="760" y="112" font-size="13.5" fill="#1a1a2e" text-anchor="middle">実際に HTTP リクエストを送る</text>
<line x1="900" y1="95" x2="966" y2="95" stroke="#475569" stroke-width="2" marker-end="url(#Da)"/>
<text x="933" y="84" font-size="12" fill="#475569" text-anchor="middle">HTTP</text>
<rect x="970" y="40" width="140" height="110" rx="10" fill="#fff" stroke="#64748b" stroke-width="2"/>
<text x="1040" y="100" font-size="20" font-weight="700" fill="#1a1a2e" text-anchor="middle">API</text>
<path d="M280 170 V180 H540 V170" fill="none" stroke="#0066cc" stroke-width="2"/>
<rect x="320" y="192" width="180" height="26" rx="13" fill="#0066cc"/>
<text x="410" y="210" font-size="13" font-weight="700" fill="#fff" text-anchor="middle" font-family="monospace">client: 'react-query'</text>
<text x="410" y="240" font-size="14" fill="#0066cc" text-anchor="middle">上の層：何を作るか（hooks）</text>
<path d="M630 170 V180 H890 V170" fill="none" stroke="#e85d04" stroke-width="2"/>
<rect x="625" y="192" width="270" height="26" rx="13" fill="#e85d04"/>
<text x="760" y="210" font-size="12.5" font-weight="700" fill="#fff" text-anchor="middle" font-family="monospace">httpClient: 'fetch' | 'axios'</text>
<text x="760" y="240" font-size="14" fill="#e85d04" text-anchor="middle">下の層：どう通信するか</text>
</svg>

<br>

Orvalの設定もこの2つに分かれている：`client` ＝ 上の層、`httpClient` ＝ 下の層

---

## 設定の違いは1行だけ

```typescript
// Fetch 版（v8 の既定）
output: {
  client: 'react-query',
  httpClient: 'fetch',     // 省略しても fetch
}
```

```typescript
// Axios 版
output: {
  client: 'react-query',
  httpClient: 'axios',     // ← ここだけ変える
}
```

<br>

- どちらも **hooksの名前・使い方（`useGetTodo(id)`）は同じ**
- 変わるのは **通信関数の中身** と **戻り値の形** と **エラーの扱い**
- Axios 版は `npm install axios` が必要

---

## Fetch 版の生成コード

```typescript
export const getTodo = async (todoId: number, options?: RequestInit)
  : Promise<getTodoResponse> => {
  const res = await fetch(getGetTodoUrl(todoId), { ...options, method: 'GET' });

  const body = [204, 205, 304].includes(res.status) ? null : await res.text();
  const data = body ? JSON.parse(body) : {};
  return { data, status: res.status, headers: res.headers };
};
```

```typescript
// 戻り値の型：ステータスごとに data の型が決まる
type getTodoResponse =
  | { data: Todo; status: 200; headers: Headers }
  | { data: void; status: 404; headers: Headers };
```

<br>

- ブラウザ標準の `fetch` を使う。**追加のライブラリは不要**
- 戻り値は **`{ data, status, headers }`**（中身・HTTPステータス・ヘッダーをまとめた箱）→ だから `data.data.title` になる

---

## Axios 版の生成コード

```typescript
import axios from 'axios';
import type { AxiosRequestConfig, AxiosResponse } from 'axios';

export const getTodo = (todoId: number, options?: AxiosRequestConfig)
  : Promise<AxiosResponse<Todo>> => {
  return axios.get(`/todos/${todoId}`, options);
};
```

<br>

- Axios の **`axios.get`** を使う
- 戻り値は **`AxiosResponse<Todo>`**（Axiosのレスポンスそのもの）→ これも `data.data.title`
- `import axios from 'axios'` ＝ **アプリ全体で共有のaxios**（何も設定していない標準のaxios）をそのまま使っている
  → BASE URL や認証ヘッダーをどう設定する？ → **次の章（custom instance）**

---

## 比べてみると

| 観点 | Fetch 版（既定） | Axios 版 |
|---|---|---|
| 使う通信の仕組み | ブラウザ標準の `fetch` | `axios` ライブラリ |
| 追加インストール | 不要 | `axios` が必要 |
| 戻り値 | `{ data, status, headers }` | `AxiosResponse<Todo>` |
| **404 / 500 のとき** | **例外にならない**（`status` 付きで返る） | **例外になる**（`AxiosError`） |
| hooksの `error` | ネットワーク断などだけが入る（型はOpenAPIのエラー定義から作られる） | 404・500も入る（`AxiosError<…>`） |
| 共通処理の入れ方 | 自作の通信関数（mutator） | interceptor ＋ mutator |

<br>

<div class="box">

一番の違いは **HTTPエラー（404・500）が「例外」になるかどうか**

</div>

---

## ⚠ エラーの扱いの違い

<span class="tag tag-green">第3回 TanStack Query</span>

第3回では、通信関数の中で **自分で例外を投げて** いた
（例外＝`throw` されたエラー。TanStack Query は例外を受け取ると `isError: true` にする）

```typescript
if (!res.ok) throw new Error('failed');   // ← これがあるから isError が true になる
```

<br>

| | 404 / 500 が返ってきたとき |
|---|---|
| **Fetch 版** | `throw` しない → `isError` は **false**。`data.status` が 404 になるだけ |
| **Axios 版** | Axiosが自動で `throw` → `isError` が **true**、`error` に `AxiosError` |

<div class="warning-box">

**Fetch 版で `isError` だけを見ていると、404 を見逃す。** 必ず `data.status !== 200` のように分岐する。
※仕様に書いていないステータス（500など）も返ってくる。本文がJSONでない（HTMLのエラーページ等）と、読み取りに失敗して `isError` になる
例外にしたい場合は `override.fetch.forceSuccessResponse: true` でも変えられる

</div>

---

## コンポーネントでの書き方の違い

<div class="cmp"><div><p class="cmp-h">Fetch 版</p><pre class="cmp-code"><span class="l"><span class="n"></span>const { data, isPending, isError } = useGetTodo(id);</span><span class="l"><span class="n"></span>if (isPending) return &lt;p&gt;読み込み中…&lt;/p&gt;;</span><span class="l"><span class="n"></span>if (isError) return &lt;p&gt;通信エラー&lt;/p&gt;;</span><span class="l hl"><span class="n">①</span>if (data.status !== 200) return &lt;p&gt;見つかりません&lt;/p&gt;;</span><span class="l"><span class="n"></span>return &lt;p&gt;{data.data.title}&lt;/p&gt;;</span></pre></div><div><p class="cmp-h">Axios 版</p><pre class="cmp-code"><span class="l hl"><span class="n">②</span>const { data, isPending, isError, error } = useGetTodo(id);</span><span class="l"><span class="n"></span>if (isPending) return &lt;p&gt;読み込み中…&lt;/p&gt;;</span><span class="l hl"><span class="n">①②</span>if (isError) return &lt;p&gt;エラー：{error.response?.status}&lt;/p&gt;;</span><span class="l ph"><span class="n"></span>（status の分岐は不要。404 も isError に入る）</span><span class="l"><span class="n"></span>return &lt;p&gt;{data.data.title}&lt;/p&gt;;</span></pre></div></div>

| | Fetch 版 | Axios 版 |
|---|---|---|
| **① 404 を受ける場所** | `data.status` で分岐する | `isError` に入る（分岐は不要） |
| **② `error` の中身** | ネットワーク断などだけ | `AxiosError`。`error.response?.status` が取れる |

<!-- どちらも Orval v8.52.0 の生成物に対して型チェック済み -->
---

## どちらを選ぶ？（目安）

| こんなとき | おすすめ |
|---|---|
| 既存プロジェクトに **axiosの共通設定**（interceptor等）がある | **Axios** |
| 認証・共通エラー処理を **interceptorでまとめて書きたい** | **Axios** |
| 依存ライブラリを **増やしたくない** | **Fetch** |
| ステータスごとの **型の分岐** を活かしたい | **Fetch** |

<br>

<div class="success-box">

どちらを選んでも大事なのは **「共通処理を1か所にまとめる」** こと
→ 実務ではそのために **custom instance（mutator）** を使う

</div>

---

<!-- _class: section-divider -->

# 4. Axios custom instance

BASE URL・認証・共通エラー処理を1か所にまとめる

---

## リクエストからレスポンスまでの流れ

<svg class="flow" viewBox="0 0 1120 515" xmlns="http://www.w3.org/2000/svg" font-family="'Hiragino Sans','Noto Sans JP','Yu Gothic',sans-serif">
<defs><marker id="Ga" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#475569"/></marker><marker id="Gb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#0066cc"/></marker><marker id="Go" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#e85d04"/></marker></defs>
<line x1="80" y1="58" x2="80" y2="468" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="5 5"/>
<rect x="0.0" y="0" width="160" height="58" rx="8" fill="#fff" stroke="#64748b" stroke-width="2"/>
<text x="80" y="26" font-size="14.5" font-weight="700" fill="#1a1a2e" text-anchor="middle">コンポーネント</text>
<text x="80" y="46" font-size="11.5" fill="#64748b" text-anchor="middle">画面</text>
<line x1="255" y1="58" x2="255" y2="468" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="5 5"/>
<rect x="175.0" y="0" width="160" height="58" rx="8" fill="#fff" stroke="#64748b" stroke-width="2"/>
<text x="255" y="26" font-size="14.5" font-weight="700" fill="#1a1a2e" text-anchor="middle">TanStack Query</text>
<text x="255" y="46" font-size="11.5" fill="#64748b" text-anchor="middle">ライブラリ</text>
<line x1="440" y1="58" x2="440" y2="468" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="5 5"/>
<rect x="360.0" y="0" width="160" height="58" rx="8" fill="#e2e8f0" stroke="#64748b" stroke-width="2"/>
<text x="440" y="26" font-size="14.5" font-weight="700" fill="#334155" text-anchor="middle">通信関数 getTodo</text>
<text x="440" y="46" font-size="11.5" fill="#64748b" text-anchor="middle">自動生成・触らない</text>
<line x1="640" y1="58" x2="640" y2="468" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="5 5"/>
<rect x="560.0" y="0" width="160" height="58" rx="8" fill="#fff4e6" stroke="#e85d04" stroke-width="2"/>
<text x="640" y="26" font-size="14.5" font-weight="700" fill="#e85d04" text-anchor="middle" font-family="monospace">customInstance</text>
<text x="640" y="46" font-size="11.5" fill="#64748b" text-anchor="middle">自分で書く</text>
<line x1="840" y1="58" x2="840" y2="468" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="5 5"/>
<rect x="760.0" y="0" width="160" height="58" rx="8" fill="#fff4e6" stroke="#e85d04" stroke-width="2"/>
<text x="840" y="26" font-size="14.5" font-weight="700" fill="#e85d04" text-anchor="middle" font-family="monospace">AXIOS_INSTANCE</text>
<text x="840" y="46" font-size="11.5" fill="#64748b" text-anchor="middle">自分で書く</text>
<line x1="1040" y1="58" x2="1040" y2="468" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="5 5"/>
<rect x="970.0" y="0" width="140" height="58" rx="8" fill="#fff" stroke="#64748b" stroke-width="2"/>
<text x="1040" y="26" font-size="14.5" font-weight="700" fill="#1a1a2e" text-anchor="middle">API</text>
<text x="1040" y="46" font-size="11.5" fill="#64748b" text-anchor="middle">サーバー</text>
<line x1="80" y1="92" x2="251" y2="92" stroke="#475569" stroke-width="2" marker-end="url(#Ga)"/><text x="167.5" y="85" font-size="12.5" fill="#1a1a2e" text-anchor="middle">useGetTodo(id)</text>
<line x1="255" y1="124" x2="436" y2="124" stroke="#475569" stroke-width="2" marker-end="url(#Ga)"/><text x="347.5" y="117" font-size="12.5" fill="#1a1a2e" text-anchor="middle">queryFn を呼ぶ（signal 付き）</text>
<line x1="440" y1="156" x2="636" y2="156" stroke="#475569" stroke-width="2" marker-end="url(#Ga)"/><text x="540.0" y="149" font-size="12.5" fill="#1a1a2e" text-anchor="middle">url・method を渡す</text>
<line x1="640" y1="188" x2="836" y2="188" stroke="#475569" stroke-width="2" marker-end="url(#Ga)"/><text x="740.0" y="181" font-size="12.5" fill="#1a1a2e" text-anchor="middle">送信を依頼</text>
<rect x="740" y="198" width="200" height="46" rx="8" fill="#e85d04"/><text x="840" y="218" font-size="13" font-weight="700" fill="#fff" text-anchor="middle">request interceptor</text><text x="840" y="236" font-size="11.5" fill="#fff" text-anchor="middle">BASE URL・トークンを付ける</text>
<line x1="840" y1="270" x2="1036" y2="270" stroke="#475569" stroke-width="2" marker-end="url(#Ga)"/><text x="940.0" y="263" font-size="12.5" fill="#1a1a2e" text-anchor="middle">GET /todos/1（トークン付き）</text>
<line x1="1040" y1="302" x2="844" y2="302" stroke="#475569" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#Ga)"/><text x="940.0" y="295" font-size="12.5" fill="#1a1a2e" text-anchor="middle">200 Todo ／ 401</text>
<rect x="740" y="312" width="200" height="46" rx="8" fill="#e85d04"/><text x="840" y="332" font-size="13" font-weight="700" fill="#fff" text-anchor="middle">response interceptor</text><text x="840" y="350" font-size="11.5" fill="#fff" text-anchor="middle">401 ならログイン画面へ</text>
<line x1="840" y1="384" x2="644" y2="384" stroke="#475569" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#Ga)"/><text x="740.0" y="377" font-size="12.5" fill="#1a1a2e" text-anchor="middle">レスポンス</text>
<line x1="640" y1="414" x2="444" y2="414" stroke="#475569" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#Ga)"/><text x="540.0" y="407" font-size="12.5" fill="#1a1a2e" text-anchor="middle">data（中身）だけ返す</text>
<line x1="440" y1="444" x2="259" y2="444" stroke="#475569" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#Ga)"/><text x="347.5" y="437" font-size="12.5" fill="#1a1a2e" text-anchor="middle">Todo</text>
<line x1="255" y1="474" x2="84" y2="474" stroke="#475569" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#Ga)"/><text x="167.5" y="467" font-size="12.5" fill="#1a1a2e" text-anchor="middle">data / isError / error</text>
<rect x="0" y="496" width="16" height="16" rx="3" fill="#e2e8f0" stroke="#64748b"/>
<text x="24" y="509" font-size="13" fill="#1a1a2e">Orval が自動生成</text>
<rect x="160" y="496" width="16" height="16" rx="3" fill="#fff4e6" stroke="#e85d04"/>
<text x="184" y="509" font-size="13" fill="#1a1a2e">自分で書く（custom-instance.ts の1ファイルだけ）</text>
<rect x="520" y="496" width="16" height="16" rx="3" fill="#e85d04"/>
<text x="544" y="509" font-size="13" fill="#1a1a2e">interceptor：全リクエスト・全レスポンスに共通の処理を挟む場所</text>
</svg>

---

## なぜ custom instance が必要か

<div class="box">

**custom instance とは：** `Axios.create()` で作った、**BASE URL などを設定済みのアプリ専用の axios** のこと。Orvalの生成コードにこれを使わせる

</div>

Axios 版の生成コードは **共有の `axios` をそのまま** 使っていた

```typescript
return axios.get(`/todos/${todoId}`, options);   // BASE URL は？ トークンは？
```

**実務で必ず出てくる要望**

- 環境ごとに **バックエンドのURL（BASE URL）** を切り替えたい（ローカル / 検証 / 本番）
- 全リクエストに **認証トークン** を付けたい
- 401（認証切れ）なら **ログイン画面へ戻す** など、**全APIで共通のエラー処理** をしたい

→ 生成コードは手で直せないので、**custom instance を Orval に使わせて** 1か所で設定する

---

## 設定：`orval.config.ts`

<div class="box">

**mutator とは：** Orvalの生成コードが通信するときに呼ぶ関数を、**自分で書いた関数に差し替える** 設定

</div>

```typescript
// orval.config.ts
export default defineConfig({
  todo: {
    input: { target: './openapi.yaml' },
    output: {
      target: './src/api/generated',
      client: 'react-query',
      httpClient: 'axios',
      override: {
        mutator: {
          path: './src/api/mutator/custom-instance.ts',  // 自作ファイルの場所
          name: 'customInstance',                        // 使う関数の名前
        },
      },
    },
  },
});
```

`mutator` を指定すると、生成される通信関数が **すべて `customInstance` 経由** になる

---

## `custom-instance.ts` ① BASE URL と本体

<span class="tag tag-orange">第11回 環境・ビルド</span>

```typescript
// src/api/mutator/custom-instance.ts
import Axios, { type AxiosRequestConfig, type AxiosError } from 'axios';

// アプリ専用の axios インスタンスを作る
export const AXIOS_INSTANCE = Axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,  // 環境変数から読む
});

// Orval の生成コードが呼ぶ関数
export const customInstance = <T>(
  config: AxiosRequestConfig,
  options?: AxiosRequestConfig,
): Promise<T> =>
  AXIOS_INSTANCE({ ...config, ...options }).then(({ data }) => data);
```

- **BASE URL は環境変数から**：`.env.development` / `.env.production` で切り替え
  （環境変数＝`.env` ファイルに書いた値をコードから読む仕組み。環境ごとにファイルを分けられる）
  - Vite：`import.meta.env.VITE_〜`　Next.js：`process.env.NEXT_PUBLIC_〜`
- `.then(({ data }) => data)` → **レスポンスの中身だけ** を返す

---

## `custom-instance.ts` ② リクエストの共通処理

<div class="box">

**interceptor とは：** axios で、**すべてのリクエスト（送る前）・レスポンス（受け取った後）に共通の処理を差し込む** 仕組み

</div>

**request interceptor：全リクエストの送信前に呼ばれる**

```typescript
AXIOS_INSTANCE.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

<br>

- 認証トークンを **全APIに自動で付ける**
- 画面側のコードでは、トークンのことを **意識しなくてよい**
- 他にも：共通ヘッダー、リクエストIDの付与など

---

## `custom-instance.ts` ③ 共通のエラー処理

**response interceptor：全レスポンスの受信後に呼ばれる**

```typescript
AXIOS_INSTANCE.interceptors.response.use(
  (response) => response,                 // 成功時はそのまま
  (error: AxiosError) => {
    if (error.response?.status === 401) {
      window.location.href = '/login';    // 認証切れ → ログイン画面へ
    }
    // 例：共通ログ送信、「サーバーエラーが発生しました」のトースト表示 など
    return Promise.reject(error);         // 画面側にもエラーを伝える
  },
);
```

- **全APIで共通** のエラー処理を1か所に書ける（＝広域エラーハンドリング：画面ごとに書かず、アプリ全体でまとめてエラーを処理すること）
- 最後に `Promise.reject(error)` → hooks の `isError` / `error` にも届く

---

## `custom-instance.ts` ④ 型の設定

```typescript
// hooks の error の型を決める
export type ErrorType<Error> = AxiosError<Error>;

// リクエストボディの型を決める（加工しないならそのまま）
export type BodyType<BodyData> = BodyData;
```

<br>

- この2つを export しておくと、Orval が生成コードの型として使ってくれる（生成された hooks の `error` やリクエストボディの型が、ここで決めた型になる）
- `ErrorType` → `useGetTodo` の `error` が **`AxiosError` 型** になる
  → `error.response?.status` などが型安全に書ける
- `BodyType` → 送信前にデータを加工する場合（キャメルケース変換など）に型を合わせられる

---

## 生成コードと使い方はこう変わる

```typescript
// 生成された通信関数（mutator あり）
export const getTodo = (todoId: number, options?: ..., signal?: AbortSignal) => {
  return customInstance<Todo>({ url: `/todos/${todoId}`, method: 'GET', signal }, options);
};
```

```tsx
// コンポーネント
const { data, isPending, isError, error } = useGetTodo(id);
if (isPending) return <p>読み込み中…</p>;
if (isError) return <p>エラー：{error.response?.status}</p>;
return <p>{data.title}</p>;        // ← data.data ではなく data で取れる
```

<br>

- `customInstance` が中身だけ返すので、**`data.data` → `data`** になる
- BASE URL・トークン・401処理は **画面側に一切出てこない**

<!-- このコードは Orval v8.52.0 の生成物に対して型チェック済み -->

---

## 共通処理と画面ごとの処理の分担

<span class="tag tag-orange">第10回 エラーバウンダリ</span>

| 処理 | どこに書く？ |
|---|---|
| BASE URL・認証トークン | **custom instance**（全APIで同じ） |
| 401 → ログイン画面へ | **custom instance**（全APIで同じ） |
| エラーログの送信 | **custom instance**（全APIで同じ） |
| 「このTodoは見つかりません」の表示 | **コンポーネント**（画面ごとに違う） |
| 入力エラーのフォーム表示 | **コンポーネント**（画面ごとに違う） |

<br>

- interceptor に **画面ごとの処理を書かない**。全APIに効いてしまう
- TanStack Query は失敗すると **既定で3回リトライ** する → Axios版は404もリトライされ、トーストが何度も出ることがある。4xxはリトライしない設定（`QueryClient` の `defaultOptions.queries.retry`）にしておく
- 画面全体が壊れたときの受け皿（エラーバウンダリ）は **第10回** で扱います

---

## Fetch 版でも同じことはできる

Fetch には interceptor がないので、**通信関数の中に直接書く**

```typescript
// src/api/mutator/custom-fetch.ts（イメージ）
const baseURL = import.meta.env.VITE_API_BASE_URL;

export const customFetch = async <T>(url: string, options: RequestInit): Promise<T> => {
  const res = await fetch(`${baseURL}${url}`, {
    ...options,
    headers: { ...options.headers, Authorization: `Bearer ${getToken()}` },
  });
  if (res.status === 401) window.location.href = '/login';
  // …{ data, status, headers } の形で返す（生成コードがこの形を期待している）
};
```

- 設定は同じく `override.mutator: { path, name: 'customFetch' }`
- 「共通処理を1か所に」の考え方は Axios と同じ
- 詳しくは公式ガイド：`orval.dev/docs/guides/custom-client`

---

<!-- _class: section-divider -->

# 5. AI時代のOrval活用

AIとOrvalの特性を踏まえて、PJに組み込む

---

## 生成AIとOrvalの特性

| | 生成AI（Copilot・Claude Code など） | Orval |
|---|---|---|
| <strong style="white-space:nowrap">役割</strong> | 与えられた情報（画面仕様・ルール・生成物など）をもとに **推論で生成** する（yaml、Orval生成物を組み込んだ画面の実装、テスト）。足りない情報も推論で補う | yaml を決まった形に **変換** する（型・hooks・Zod・MSWモック）。yaml に無いものは作らない |
| <strong style="white-space:nowrap">出力</strong> | 同じ指示でも毎回 **揺れる** | 仕様・設定・版が同じなら **毎回同じ**（冪等） |
| <strong style="white-space:nowrap">コスト</strong> | 生成のたびに **利用料（トークン）と待ち時間** がかかる。やり直すほど増える | **無料**（OSS）。手元で **数秒・何度でも** 再生成できる |

<br>

<div class="success-box">

**AIは「推論による生成」、Orvalは「仕様どおりの変換」。** その間を **yaml（SSoT）** と **チェックの仕組み** でつなぐ<br>決まった形に変換できるもの（型・hooks・モック）はOrvalに任せ、AIは推論が要る部分に使うと **正確で安い**

</div>

---

## 特性を踏まえた組み込みフロー

<svg class="flow" viewBox="0 0 1120 465" xmlns="http://www.w3.org/2000/svg" font-family="'Hiragino Sans','Noto Sans JP','Yu Gothic',sans-serif">
<defs><marker id="Wa" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#475569"/></marker><marker id="Wb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#0066cc"/></marker><marker id="Wo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#e85d04"/></marker></defs>
<rect x="0" y="0" width="1120" height="165" rx="10" fill="#f1f5f9"/>
<text x="16" y="28" font-size="15" font-weight="700" fill="#475569">PJで継続的にメンテする（土台）</text>
<rect x="140" y="42" width="320" height="104" rx="10" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="156" y="72" font-size="18" font-weight="700" fill="#0066cc">① yaml作成ルール（SSoT）</text>
<text x="156" y="100" font-size="14" fill="#1a1a2e">openapi-rules.md … 人とAIが読む</text>
<text x="156" y="124" font-size="14" fill="#1a1a2e">redocly.yaml … lintで機械チェック</text>
<rect x="490" y="42" width="320" height="104" rx="10" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="506" y="72" font-size="18" font-weight="700" fill="#0066cc">② custom instance（4章）</text>
<text x="506" y="100" font-size="14" fill="#1a1a2e">BASE URL・認証・共通エラー</text>
<text x="506" y="124" font-size="14" fill="#1a1a2e">orval.config.ts の mutator に登録</text>
<text x="845" y="62" font-size="14" font-weight="700" fill="#475569">役割</text>
<rect x="845" y="74" width="54" height="22" rx="11" fill="#7c3aed"/><text x="872.0" y="90" font-size="12.5" font-weight="700" fill="#fff" text-anchor="middle">AI</text><text x="909" y="90" font-size="13" fill="#1a1a2e">生成・修正・実装</text>
<rect x="845" y="102" width="54" height="22" rx="11" fill="#2d9a4e"/><text x="872.0" y="118" font-size="12.5" font-weight="700" fill="#fff" text-anchor="middle">機械</text><text x="909" y="118" font-size="13" fill="#1a1a2e">lint・生成・型・テスト</text>
<rect x="845" y="130" width="54" height="22" rx="11" fill="#e85d04"/><text x="872.0" y="146" font-size="12.5" font-weight="700" fill="#fff" text-anchor="middle">人</text><text x="909" y="146" font-size="13" fill="#1a1a2e">業務として正しいか</text>
<rect x="0" y="185" width="1120" height="285" rx="10" fill="#eef4ff"/>
<text x="16" y="213" font-size="15" font-weight="700" fill="#475569">APIを追加・変更するたびに回す</text>
<line x1="290" y1="146" x2="290" y2="230" stroke="#0066cc" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#Wb)"/>
<text x="282" y="180" font-size="13" fill="#0066cc" text-anchor="end">ルールに沿って書く・見る</text><line x1="420" y1="278" x2="420" y2="150" stroke="#e85d04" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#Wo)"/><text x="428" y="200" font-size="13" font-weight="700" fill="#e85d04">指摘をルールへ</text>
<line x1="575" y1="146" x2="575" y2="230" stroke="#0066cc" stroke-width="2" stroke-dasharray="6 5" marker-end="url(#Wb)"/>
<text x="585" y="200" font-size="13" fill="#0066cc">生成コードが呼ぶ</text>
<rect x="14" y="262" width="100" height="84" rx="6" fill="#fff" stroke="#94a3b8" stroke-width="1.5"/>
<text x="64" y="298" font-size="15" font-weight="700" fill="#1a1a2e" text-anchor="middle">画面仕様</text>
<text x="64" y="320" font-size="11" fill="#64748b" text-anchor="middle">項目定義など</text>
<line x1="114" y1="304" x2="138" y2="304" stroke="#475569" stroke-width="2" marker-end="url(#Wa)"/>
<rect x="140" y="232" width="300" height="150" rx="10" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="156" y="262" font-size="18" font-weight="700" fill="#0066cc">③ yamlを作る</text>
<rect x="156" y="280" width="82" height="28" rx="14" fill="#7c3aed"/><text x="197" y="299" font-size="13" font-weight="700" fill="#fff" text-anchor="middle">AIが生成</text>
<line x1="238" y1="294" x2="248" y2="294" stroke="#475569" stroke-width="1.5" marker-end="url(#Wa)"/>
<rect x="250" y="280" width="78" height="28" rx="14" fill="#2d9a4e"/><text x="289" y="299" font-size="13" font-weight="700" fill="#fff" text-anchor="middle">lintで確認</text>
<line x1="328" y1="294" x2="338" y2="294" stroke="#475569" stroke-width="1.5" marker-end="url(#Wa)"/>
<rect x="340" y="280" width="92" height="28" rx="14" fill="#e85d04"/><text x="386" y="299" font-size="13" font-weight="700" fill="#fff" text-anchor="middle">人がレビュー</text>
<rect x="156" y="326" width="140" height="34" rx="6" fill="#f8fafc" stroke="#0066cc" stroke-width="1.5"/>
<text x="226" y="348" font-size="14" font-weight="700" fill="#0066cc" text-anchor="middle" font-family="monospace">openapi.yaml</text>
<text x="306" y="348" font-size="12" fill="#64748b">← 唯一の情報源</text>
<line x1="440" y1="307" x2="478" y2="307" stroke="#475569" stroke-width="2" marker-end="url(#Wa)"/>
<rect x="480" y="232" width="190" height="150" rx="10" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="496" y="262" font-size="18" font-weight="700" fill="#0066cc">④ Orvalで生成</text>
<rect x="496" y="274" width="54" height="22" rx="11" fill="#2d9a4e"/><text x="523.0" y="290" font-size="12.5" font-weight="700" fill="#fff" text-anchor="middle">機械</text>
<text x="496" y="320" font-size="14" fill="#1a1a2e">型・hooks</text>
<text x="496" y="342" font-size="14" fill="#1a1a2e">Zodスキーマ</text>
<text x="496" y="364" font-size="14" fill="#1a1a2e">MSWモック</text>
<line x1="670" y1="307" x2="708" y2="307" stroke="#475569" stroke-width="2" marker-end="url(#Wa)"/>
<rect x="710" y="232" width="210" height="150" rx="10" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="726" y="262" font-size="18" font-weight="700" fill="#0066cc">⑤ 画面に組み込む</text>
<rect x="726" y="274" width="54" height="22" rx="11" fill="#7c3aed"/><text x="753.0" y="290" font-size="12.5" font-weight="700" fill="#fff" text-anchor="middle">AI</text><rect x="786" y="274" width="54" height="22" rx="11" fill="#e85d04"/><text x="813.0" y="290" font-size="12.5" font-weight="700" fill="#fff" text-anchor="middle">人</text>
<text x="726" y="320" font-size="14" fill="#1a1a2e">Orval生成物の</text>
<text x="726" y="342" font-size="14" fill="#1a1a2e">組み込み</text>
<text x="726" y="364" font-size="14" fill="#1a1a2e">MSWで先行開発</text>
<line x1="920" y1="307" x2="948" y2="307" stroke="#475569" stroke-width="2" marker-end="url(#Wa)"/>
<rect x="950" y="232" width="160" height="150" rx="10" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="966" y="262" font-size="18" font-weight="700" fill="#0066cc">⑥ CIで確認</text>
<rect x="966" y="274" width="54" height="22" rx="11" fill="#2d9a4e"/><text x="993.0" y="290" font-size="12.5" font-weight="700" fill="#fff" text-anchor="middle">機械</text>
<text x="966" y="320" font-size="14" fill="#1a1a2e">lint・生成物</text>
<text x="966" y="342" font-size="14" fill="#1a1a2e">型・テスト</text>
<text x="966" y="364" font-size="14" fill="#1a1a2e">→ 人が承認</text>
<path d="M1030 382 V428 H226 V364" fill="none" stroke="#e85d04" stroke-width="2.5" marker-end="url(#Wo)"/>
<text x="628" y="454" font-size="14" font-weight="700" fill="#e85d04" text-anchor="middle">仕様変更は必ず yaml から：直す → lint → 再生成 → 型エラーを潰す</text>
</svg>

<span class="small-note">②は4章で説明済み。この章では、AIが関わる③に組み込む仕組みを見ていく（次のスライド）</span>

---

## AIの「揺れ」を抑える 3つの仕組み

<p class="lead">AIは足りない情報を推論で補うので、出力が <strong>揺れる</strong>。フローの <strong>③ AIが yaml を作る</strong> ところに、次の3つを組み込む</p>

<svg class="flow" viewBox="0 0 1120 330" xmlns="http://www.w3.org/2000/svg" font-family="'Hiragino Sans','Noto Sans JP','Yu Gothic',sans-serif">
<defs><marker id="Ra" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#475569"/></marker><marker id="Ro" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#e85d04"/></marker></defs>
<rect x="20" y="40" width="300" height="190" rx="12" fill="#eff6ff" stroke="#0066cc" stroke-width="2"/>
<rect x="20" y="40" width="300" height="52" rx="12" fill="#0066cc"/>
<rect x="20" y="70" width="300" height="22" fill="#0066cc"/>
<text x="170" y="75" font-size="22" font-weight="700" fill="#fff" text-anchor="middle">決める</text>
<text x="170" y="128" font-size="17" font-weight="700" fill="#1a1a2e" text-anchor="middle">yaml作成ルール</text>
<text x="170" y="164" font-size="15" fill="#334155" text-anchor="middle">AIが推論で補う余地を</text>
<text x="170" y="188" font-size="15" fill="#334155" text-anchor="middle">先に減らしておく</text>
<text x="170" y="216" font-size="13" fill="#64748b" text-anchor="middle">フロー①</text>
<rect x="410" y="40" width="300" height="190" rx="12" fill="#f0fdf4" stroke="#2d9a4e" stroke-width="2"/>
<rect x="410" y="40" width="300" height="52" rx="12" fill="#2d9a4e"/>
<rect x="410" y="70" width="300" height="22" fill="#2d9a4e"/>
<text x="560" y="75" font-size="22" font-weight="700" fill="#fff" text-anchor="middle">確かめる</text>
<text x="560" y="128" font-size="17" font-weight="700" fill="#1a1a2e" text-anchor="middle">lint → テスト → 人のレビュー</text>
<text x="560" y="164" font-size="15" fill="#334155" text-anchor="middle">それでも仕様とずれたものを</text>
<text x="560" y="188" font-size="15" fill="#334155" text-anchor="middle">マージ前に止める</text>
<text x="560" y="216" font-size="13" fill="#64748b" text-anchor="middle">フロー③⑥</text>
<rect x="800" y="40" width="300" height="190" rx="12" fill="#f5f3ff" stroke="#7c3aed" stroke-width="2"/>
<rect x="800" y="40" width="300" height="52" rx="12" fill="#7c3aed"/>
<rect x="800" y="70" width="300" height="22" fill="#7c3aed"/>
<text x="950" y="75" font-size="22" font-weight="700" fill="#fff" text-anchor="middle">育てる</text>
<text x="950" y="128" font-size="17" font-weight="700" fill="#1a1a2e" text-anchor="middle">指摘をルールに戻す</text>
<text x="950" y="164" font-size="15" fill="#334155" text-anchor="middle">同じずれを、次の生成から</text>
<text x="950" y="188" font-size="15" fill="#334155" text-anchor="middle">起こさないようにする</text>
<text x="950" y="216" font-size="13" fill="#64748b" text-anchor="middle">フロー①へ戻す</text>
<line x1="326" y1="135" x2="404" y2="135" stroke="#475569" stroke-width="2.5" marker-end="url(#Ra)"/>
<line x1="716" y1="135" x2="794" y2="135" stroke="#475569" stroke-width="2.5" marker-end="url(#Ra)"/>
<path d="M950,236 L950,280 L170,280 L170,240" fill="none" stroke="#e85d04" stroke-width="2.5" marker-end="url(#Ro)"/>
<text x="560" y="304" font-size="15" font-weight="700" fill="#e85d04" text-anchor="middle">レビューの指摘でルールを更新し、次の生成に効かせる</text>
</svg>

<span class="small-note">このあと順に見ていく：決める（p.50）→ 確かめる（p.51・52）→ 育てる（p.53）</span>

---

## 決める：yaml作成ルールで決めておく項目

<div class="stepnav"><span class="on">決める</span><span class="arr">▶</span><span>確かめる</span><span class="arr">▶</span><span>育てる</span></div>

<p class="lead">AIは足りない情報を推論で補う。<strong>決めていないところほど揺れる</strong> ので、先にルールとして決めておく（フロー①）</p>

| # | 分類 | 決めておくこと | 例 |
|---|---|---|---|
| 1 | **エンドポイント・operationId** | パスの形（複数形・ケバブケース）、階層の深さ、パスパラメータ名、メソッドの使い分け、operationId の動詞 | `/todos/{todoId}`、`listTodos` |
| 2 | **項目名・型定義** | 命名（camelCase・既存DBとの対応表）、ID・日時・区分値・金額の型、型の名前の付け方 | `createdAt`（date-time）、`TodoCreateRequest` |
| 3 | **必須・任意・null** | レスポンス／作成／部分更新ごとの `required` と `null` の使い分け | レスポンスは全項目 `required`、空は `null` |
| 4 | **共通項目・説明** | エラーの形、ページング、監査項目、認証、`summary`・`description`・`example` | `ErrorResponse`、`〜Page` |

<br>

<div class="box">

**置き場所：** `docs/openapi-rules.md`（人とAIが読む）＋ `redocly.yaml`（機械で見られる部分を lint に）。AIには手順書から参照させる（AIへの渡し方は Appendix）
**ルールの具体例** は Appendix「yaml作成ルールの例」を参照

</div>

---

## 確かめる ①：機械で見られるルールは lint で止める

<div class="stepnav"><span>決める</span><span class="arr">▶</span><span class="on">確かめる</span><span class="arr">▶</span><span>育てる</span></div>

<p class="lead">ルールを渡しても、AIが守るとは限らない。機械で見られる部分は <strong>lint（<code>redocly.yaml</code>）</strong> にして、違反を必ず止める</p>

<div class="cols">

<div>

```yaml
extends:
  - recommended
rules:
  paths-kebab-case: error         # ルール1
  operation-singular-tag: error   # ルール1
  operation-4xx-response: error   # ルール4
  operation-description: error    # ルール4
  rule/operation-id-verb-noun:    # ルール1
    subject: { type: Operation, property: operationId }
    assertions:
      pattern: /^(list|get|create|update|delete)[A-Z]/
    severity: error
  rule/property-camel-case:       # ルール2
    subject: { type: SchemaProperties }
    assertions: { casing: camelCase }
    severity: error
```

</div>

<div>

**ポイント**

- `rule/〜` は **独自ルール**。規約の「機械で見られる部分」をここに書く
- 違反すると `operationIdは list/get/… ＋名詞` のように、**`message` に書いた文** がエラーとして出る
- 規約の番号を `message` に入れておけば、出力を渡すだけで **AIが自分で直せる**

</div>

</div>

---

## 確かめる ②：lint の外も含めて、誰が・何を・いつ見るか

<div class="stepnav"><span>決める</span><span class="arr">▶</span><span class="on">確かめる</span><span class="arr">▶</span><span>育てる</span></div>

<p class="lead">lint が見るのは <strong>書き方</strong> だけ。<strong>動き</strong> はテストで、<strong>業務として正しいか</strong> は人が見る</p>

| 段階 | 担当 | 何を確かめるか | 道具 |
|---|---|---|---|
| <strong style="white-space:nowrap">1. 書いた直後</strong> | AI自身 | lint・型チェックを自分で実行して直す | yaml作成の手順書 |
| <strong style="white-space:nowrap">2. 規約チェック</strong> | 機械 | 命名・4xx・説明の書き漏れなど、ルール違反 | Redocly lint（前のスライド） |
| <strong style="white-space:nowrap">3. テスト</strong> | 機械 | 生成された MSW モック（偽のAPI）を使って、**画面が期待どおりに動くか** | Vitest・React Testing Library（＋MSW） |
| <strong style="white-space:nowrap">4. 人のレビュー</strong> | <span style="white-space:nowrap">yamlのオーナー</span> | **業務として正しいか**（画面仕様との一致・業務用語・エラーケースなど） | レビュー観点のチェックリスト |

<br>

<span class="small-note">※ どこまで自動化（手順書化・フック化・CI化）するかは、一度に決めず、運用しながら様子を見て段階的に組み込む。CIへの組み込み例は Appendix 参照</span>

---

## 育てる：レビューの指摘をルールに戻す（SSoTの改善ループ）

<div class="stepnav"><span>決める</span><span class="arr">▶</span><span>確かめる</span><span class="arr">▶</span><span class="on">育てる</span></div>

<p class="lead">指摘を直して終わりにすると、AIは次も同じずれを生む。<strong>ルールに戻して、次の生成から防ぐ</strong></p>

<svg class="flow" viewBox="0 0 1120 335" xmlns="http://www.w3.org/2000/svg" font-family="'Hiragino Sans','Noto Sans JP','Yu Gothic',sans-serif">
<defs><marker id="La" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#475569"/></marker><marker id="Lb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#0066cc"/></marker><marker id="Lo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#e85d04"/></marker></defs>
<rect x="0" y="20" width="240" height="110" rx="12" fill="#0066cc"/>
<text x="120" y="58" font-size="18" font-weight="700" fill="#fff" text-anchor="middle">① ルール（SSoT）</text>
<text x="120" y="92" font-size="13" fill="#dbeafe" text-anchor="middle">ルール文書・lint 設定</text>
<line x1="240" y1="75" x2="289" y2="75" stroke="#475569" stroke-width="2.5" marker-end="url(#La)"/>
<rect x="293" y="20" width="240" height="110" rx="12" fill="#fff" stroke="#7c3aed" stroke-width="2"/>
<text x="413" y="64" font-size="18" font-weight="700" fill="#7c3aed" text-anchor="middle">AIが書く</text>
<text x="413" y="92" font-size="13" fill="#1a1a2e" text-anchor="middle">ルールに沿って</text>
<line x1="533" y1="75" x2="582" y2="75" stroke="#475569" stroke-width="2.5" marker-end="url(#La)"/>
<rect x="586" y="20" width="240" height="110" rx="12" fill="#fff" stroke="#2d9a4e" stroke-width="2"/>
<text x="706" y="64" font-size="18" font-weight="700" fill="#2d9a4e" text-anchor="middle">機械のチェック</text>
<text x="706" y="92" font-size="13" fill="#1a1a2e" text-anchor="middle">lint・生成物・型・CI</text>
<line x1="826" y1="75" x2="875" y2="75" stroke="#475569" stroke-width="2.5" marker-end="url(#La)"/>
<rect x="879" y="20" width="240" height="110" rx="12" fill="#fff4e6" stroke="#e85d04" stroke-width="2"/>
<text x="999" y="64" font-size="18" font-weight="700" fill="#e85d04" text-anchor="middle">人のレビュー</text>
<text x="999" y="92" font-size="13" fill="#1a1a2e" text-anchor="middle">業務として正しいか</text>
<path d="M999 130 V200 H120 V136" fill="none" stroke="#e85d04" stroke-width="3" marker-end="url(#Lo)"/>
<rect x="400" y="187" width="320" height="26" rx="4" fill="#fff"/>
<text x="560" y="206" font-size="15" font-weight="700" fill="#e85d04" text-anchor="middle">指摘を分類して、ルールに戻す</text>
<rect x="280" y="232" width="270" height="96" rx="10" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.5"/>
<text x="296" y="262" font-size="15" font-weight="700" fill="#1a1a2e">機械で見られる指摘</text>
<text x="296" y="286" font-size="13" fill="#64748b">例：命名・書き漏れ</text>
<text x="296" y="312" font-size="14" font-weight="700" fill="#2d9a4e">→ lint のルールに追加</text>
<rect x="570" y="232" width="270" height="96" rx="10" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.5"/>
<text x="586" y="262" font-size="15" font-weight="700" fill="#1a1a2e">判断の基準</text>
<text x="586" y="286" font-size="13" fill="#64748b">例：null を許す条件・項目名</text>
<text x="586" y="312" font-size="14" font-weight="700" fill="#0066cc">→ ルール文書に追記</text>
</svg>

- AIが **判断に迷った・仕様どおりに実装できなかった** 箇所は、ルールに **言語化できていない** 可能性がある → ルールに足して **もう一度生成し、結果に反映されるか確かめる**
- 同じ指摘が **2回出たら** ルール化を検討する
- ルールの変更も **PRで出してチームで合意** してから反映する。古くなったルール・矛盾するルールは定期的に見直す

---

<!-- _class: section-divider -->

# 6. まとめ

今日のポイントとディスカッション

---

## まとめ

<svg class="flow" viewBox="0 0 1120 275" xmlns="http://www.w3.org/2000/svg" font-family="'Hiragino Sans','Noto Sans JP','Yu Gothic',sans-serif">
<defs><marker id="Ea" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#475569"/></marker><marker id="Eb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#0066cc"/></marker><marker id="Eo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#e85d04"/></marker></defs>
<rect x="0" y="20" width="250" height="130" rx="12" fill="#0066cc" stroke="#0066cc" stroke-width="2"/>
<text x="125" y="66" font-size="20" font-weight="700" fill="#fff" text-anchor="middle" font-family="monospace">openapi.yaml</text>
<text x="125" y="100" font-size="14" fill="#dbeafe" text-anchor="middle">仕様の唯一の情報源</text>
<text x="125" y="122" font-size="14" fill="#dbeafe" text-anchor="middle">Single Source of Truth</text>
<line x1="250" y1="85" x2="284" y2="85" stroke="#475569" stroke-width="2.5" marker-end="url(#Ea)"/>
<rect x="288" y="20" width="250" height="130" rx="12" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="413" y="66" font-size="20" font-weight="700" fill="#0066cc" text-anchor="middle">Orval で生成</text>
<text x="413" y="100" font-size="14" fill="#1a1a2e" text-anchor="middle">型・hooks・Zod</text>
<text x="413" y="122" font-size="14" fill="#1a1a2e" text-anchor="middle">MSWモック</text>
<line x1="538" y1="85" x2="572" y2="85" stroke="#475569" stroke-width="2.5" marker-end="url(#Ea)"/>
<rect x="576" y="20" width="250" height="130" rx="12" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="701" y="66" font-size="20" font-weight="700" fill="#0066cc" text-anchor="middle" font-family="monospace">custom instance</text>
<text x="701" y="100" font-size="14" fill="#1a1a2e" text-anchor="middle">BASE URL・認証・</text>
<text x="701" y="122" font-size="14" fill="#1a1a2e" text-anchor="middle">共通エラーを1か所に</text>
<line x1="826" y1="85" x2="860" y2="85" stroke="#475569" stroke-width="2.5" marker-end="url(#Ea)"/>
<rect x="864" y="20" width="250" height="130" rx="12" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="989" y="66" font-size="20" font-weight="700" fill="#0066cc" text-anchor="middle">画面・AI が使う</text>
<text x="989" y="100" font-size="14" fill="#1a1a2e" text-anchor="middle">生成物を「地図」にして</text>
<text x="989" y="122" font-size="14" fill="#1a1a2e" text-anchor="middle">推測で書かない</text>
<line x1="125" y1="150" x2="125" y2="196" stroke="#475569" stroke-width="2" marker-end="url(#Ea)"/>
<rect x="0" y="200" width="250" height="70" rx="12" fill="#fff" stroke="#64748b" stroke-width="2"/>
<text x="125" y="230" font-size="17" font-weight="700" fill="#1a1a2e" text-anchor="middle">Swagger UI</text>
<text x="125" y="254" font-size="13.5" fill="#64748b" text-anchor="middle">APIドキュメント</text>
<rect x="288" y="200" width="826" height="70" rx="12" fill="#e8f5ec" stroke="#2d9a4e" stroke-width="2"/>
<text x="701" y="231" font-size="17" font-weight="700" fill="#2d9a4e" text-anchor="middle">仕様が変わったら：yaml を直して再生成するだけ</text>
<text x="701" y="255" font-size="14" fill="#1a1a2e" text-anchor="middle">仕様とのズレは、実行前に「型エラー」として見つかる</text>
</svg>

---

## 今日のポイント

1. **OpenAPI** はAPIを「YAML一枚」で管理する業界標準
2. **Orval** はそのYAMLから型・通信関数・hooks・モックを自動生成
3. **Fetch / Axios** で戻り値とエラーの扱いが違う。Fetch版は `status` で分岐する
4. **custom instance（mutator）** で BASE URL・認証・共通エラー処理を1か所にまとめる
5. **AI時代** は「AIは推論で生成、Orvalは仕様どおりに変換」。揺れるAIの出力は、ルールで **決めて**、lint・テスト・人で **確かめて**、指摘でルールを **育てる**

---

## ディスカッションのお題（例）

- 生成物（`src/api/generated/`）は **Gitにコミットする？** それとも毎回生成する？
- 自分たちのプロジェクトなら **Fetch と Axios** どちらを選ぶ？ 理由は？
- OpenAPI は **誰が管理する？** Design-first と Code-first、どちらが現実的？
- エラー処理は **どこまで共通（interceptor）** にして、どこから **画面ごと** にする？
- AIにAPIまわりのコードを書かせるとき、**どんなルール** を決めておきたい？

---

<!-- _class: cover -->

# このあとはデモです

## Orval を実際に動かしてみます

<br>

**次回：第5回 APIモック - MSW・Mockoon**
今日出てきた「Orvalが生成するMSWモック」の、MSWそのものの使い方を扱います

---

<!-- _class: section-divider -->

# Appendix
## よく使う設定・類似ツールの紹介（配布資料）

---

<!-- _class: appendix -->

## yaml作成ルールの例 1：エンドポイント・operationId

| 項目 | ルール | ○ よい例 | × 悪い例 | lint |
|---|---|---|---|---|
| パス | 名詞の複数形・小文字のケバブケース | `/todos`、`/todo-lists` | `/getTodos`、`/todo_list` | ○ |
| 階層 | 親子関係は2階層まで | `/projects/{projectId}/todos` | 3階層以上のネスト | |
| パスパラメータ | `xxxId` の形 | `{todoId}` | `{id}`、`{todo_id}` | ○ |
| メソッド | 取得 GET／作成 POST／部分更新 PATCH／削除 DELETE | `PATCH /todos/{todoId}` | `POST /todos/update` | |
| operationId | 「動詞＋名詞」。動詞は `list`・`get`・`create`・`update`・`delete` | `listTodos`、`getTodo` | `fetchTodo`、`todoGet` | ○ |
| tags | 業務単位で各operationに1つ | `todos` | 画面単位・複数付与 | ○ |

<br>

> operationId は **そのまま関数名・hooks名** になる（`listTodos` → `useListTodos`）。命名がぶれると、AIも人も呼ぶ名前を推測することになる

---

<!-- _class: appendix -->

## yaml作成ルールの例 2：項目名・型定義

| 項目 | ルール | 例 |
|---|---|---|
| 項目名 | camelCase。略語を勝手に作らず、**既存DB・既存APIとの対応表** を持つ | `departmentCode`（DB：`DEPT_CD`） |
| ID | 自分は `id`、参照先は `xxxId`。型（数値 or 文字列）はPJで統一 | `id`、`projectId` |
| 日時・日付 | 文字列 ＋ `format`。名前は日時 `〜At`、日付 `〜Date` | `createdAt`（date-time）、`dueDate`（date） |
| 区分値 | `enum` ＋ 各値の意味を `description` に | `status: [open, done]` |
| 金額・数量 | 整数（`integer`）。単位を `description` に書く | `price`（円・税込） |
| 型の置き場所 | `components/schemas` に切り出し `$ref` で参照 | `Todo`、`TodoCreateRequest` |
| 型の名前 | PascalCase。入力は `〜CreateRequest`・`〜UpdateRequest` | `TodoUpdateRequest` |

<br>

<div class="warning-box">

**項目名は「業務用語」。** ルール上は正しくても、DBや既存画面と名前がずれていないかは **人が見る**（AIには分からない）

</div>

---

<!-- _class: appendix -->

## yaml作成ルールの例 3：必須・任意・null の決め

<div class="cols">

<div>

| | null を許さない | null を許す |
|---|---|---|
| **必須**<br>（項目は必ずある） | `title: string`<br>常に値がある | `note: string \| null`<br>項目はあるが空のことがある |
| **任意**<br>（項目が無いことがある） | `title?: string`<br>送らない＝変更しない | `note?: string \| null`<br>**原則禁止**（意味が2通りになる） |

</div>

<div>

**PJのルール（例）**

- **レスポンス：** 全項目を `required` にする。値が無いことがある項目は **null を許す**（項目自体は必ず返す）
- **作成（POST）：** 入力が必須の項目だけ `required`
- **部分更新（PATCH）：** 全項目を任意に。**送らない＝変更しない、`null`＝空にする**
- null 許容は 3.1 の書き方 `type: [string, 'null']`

</div>

</div>

<div class="box">

**`required` を書き忘れると、全項目が `?` になる。** AIは `?.` だらけのコードを書き、本当に空のことがある項目が埋もれる

</div>

---

<!-- _class: appendix -->

## yaml作成ルールの例 4：共通項目・説明

| 項目 | ルール |
|---|---|
| **エラーレスポンス** | 4xx・5xx は共通の `ErrorResponse`（`code`・`message`）。各operationに4xxを最低1つ |
| **ページング** | クエリは `page`・`size`。レスポンスは `items`・`total` を持つ `〜Page` 型 |
| **監査項目** | `createdAt`・`updatedAt` は `readOnly: true`（入力には出さない） |
| **認証** | `securitySchemes` で定義し全体に適用。トークンの付与は custom instance 側 |
| **説明** | `summary`（何をするか1行）と `description`（並び順・権限などの業務ルール）を必ず書く |
| **例** | 各項目に `example`。MSWモックの値になり、AIも値の形を推測しなくて済む |

<br>

> `summary`・`description` は **JSDoc** になり、AIはそれを読んで呼び方を判断する。**yamlに書いた分だけ、AIの推測が減る**

---

<!-- _class: appendix -->

## AIへの渡し方：3つの置き場所を使い分ける

<svg class="flow" viewBox="0 0 1120 308" xmlns="http://www.w3.org/2000/svg" font-family="'Hiragino Sans','Noto Sans JP','Yu Gothic',sans-serif">
<defs><marker id="Pa" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#475569"/></marker><marker id="Pb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#0066cc"/></marker><marker id="Po" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#e85d04"/></marker></defs>
<rect x="0" y="0" width="740" height="306" rx="14" fill="#f1f5f9"/>
<text x="20" y="32" font-size="17" font-weight="700" fill="#1a1a2e">AIに守らせる（指示）</text>
<text x="20" y="56" font-size="13" fill="#64748b">AIが読んで従う。読まれなかったり、守られなかったりすることもある</text>
<rect x="20" y="72" width="340" height="218" rx="12" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<path d="M20 84 a12 12 0 0 1 12 -12 h316 a12 12 0 0 1 12 12 v34 h-340 z" fill="#0066cc"/>
<text x="190.0" y="102" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">常に読む指示ファイル</text>
<text x="36" y="146" font-size="12" fill="#64748b">適用範囲</text>
<text x="36" y="168" font-size="15" font-weight="700" fill="#0066cc">すべての作業（毎回読まれる）</text>
<text x="36" y="198" font-size="12" fill="#64748b">書くこと</text>
<text x="36" y="220" font-size="15" font-weight="700" fill="#1a1a2e">最小限の禁止事項（数行）</text>
<text x="36" y="250" font-size="12" fill="#64748b">ツールでの例</text>
<text x="36" y="272" font-size="13" fill="#1a1a2e">AGENTS.md・CLAUDE.md・copilot-instructions.md</text>
<rect x="380" y="72" width="340" height="218" rx="12" fill="#fff" stroke="#7c3aed" stroke-width="2"/>
<path d="M380 84 a12 12 0 0 1 12 -12 h316 a12 12 0 0 1 12 12 v34 h-340 z" fill="#7c3aed"/>
<text x="550.0" y="102" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">必要なときに読む手順書</text>
<text x="396" y="146" font-size="12" fill="#64748b">適用範囲</text>
<text x="396" y="168" font-size="15" font-weight="700" fill="#7c3aed">yamlを触る作業だけ（呼んだとき）</text>
<text x="396" y="198" font-size="12" fill="#64748b">書くこと</text>
<text x="396" y="220" font-size="15" font-weight="700" fill="#1a1a2e">yaml作成・修正の手順とルール</text>
<text x="396" y="250" font-size="12" fill="#64748b">ツールでの例</text>
<text x="396" y="272" font-size="13" fill="#1a1a2e">スキル・カスタムコマンド・プロンプトファイル</text>
<rect x="760" y="0" width="360" height="306" rx="14" fill="#e8f5ec"/>
<text x="780" y="32" font-size="17" font-weight="700" fill="#1a1a2e">仕組みで守る（強制）</text>
<text x="780" y="56" font-size="13" fill="#64748b">AIの判断に関係なく、必ず実行される</text>
<rect x="780" y="72" width="320" height="218" rx="12" fill="#fff" stroke="#2d9a4e" stroke-width="2"/>
<path d="M780 84 a12 12 0 0 1 12 -12 h296 a12 12 0 0 1 12 12 v34 h-320 z" fill="#2d9a4e"/>
<text x="940.0" y="102" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">仕組みで強制</text>
<text x="796" y="146" font-size="12" fill="#64748b">適用範囲</text>
<text x="796" y="168" font-size="15" font-weight="700" fill="#2d9a4e">すべてのPR・コミット</text>
<text x="796" y="198" font-size="12" fill="#64748b">書くこと</text>
<text x="796" y="220" font-size="15" font-weight="700" fill="#1a1a2e">lint・生成物・型のチェック</text>
<text x="796" y="250" font-size="12" fill="#64748b">ツールでの例</text>
<text x="796" y="272" font-size="13" fill="#1a1a2e">CI・pre-commit・フック</text>
</svg>

- 長いルールは **手順書へ**。ただし手順書は依頼と関係ないと読まれないので、画面作りでも守る禁止事項は **指示ファイルに残す**
- PJ運用：yamlを触る作業では手順書を **明示的に呼ぶ**（例：`/openapi-yaml`）。呼び忘れは **lint・CI で止める**

---

<!-- _class: appendix -->

## 例：常に読む指示ファイルと、yaml作成の手順書

<div class="cols">

<div>

**常に読む指示ファイル（例：`AGENTS.md`）**

```markdown
## API
- API 仕様の正は openapi.yaml。fetch や型を
  手書きせず、生成された hooks を使う
- src/api/generated/ は直接編集しない
- openapi.yaml を書く・直すときは、
  手順書 openapi-yaml を使う
```

<span class="small-note">数行だけ。画面作りでも効いてほしいことに絞る</span>

</div>

<div>

**手順書（例：スキル形式 `openapi-yaml/SKILL.md`）**

```markdown
---
name: openapi-yaml
description: openapi.yaml を作成・修正する
  とき（画面仕様から書く・lint修正・見直し）
---
# openapi.yaml の作成・修正
1. docs/openapi-rules.md のルールに従う
2. npm run api:lint が通るまで直す
3. npx orval → npx tsc --noEmit で確認
4. 人に見てほしい点を PR に書く
```

<span class="small-note">置き場所や呼び方はツールによる。Orval公式の Agent Skill もこの形式で配布されている（`npx skills add orval-labs/orval`）</span>

</div>

</div>

---

<!-- _class: appendix -->

## CIへの組み込み（フローチャート）

<svg class="flow" viewBox="0 0 1120 432" xmlns="http://www.w3.org/2000/svg" font-family="'Hiragino Sans','Noto Sans JP','Yu Gothic',sans-serif">
<defs><marker id="Ca" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#475569"/></marker><marker id="Cb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#0066cc"/></marker><marker id="Co" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#e85d04"/></marker><marker id="Cr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#c0392b"/></marker></defs>
<rect x="0" y="120" width="90" height="80" rx="40" fill="#fff" stroke="#475569" stroke-width="2"/>
<text x="45" y="156" font-size="14" font-weight="700" fill="#1a1a2e" text-anchor="middle">PR作成</text>
<text x="45" y="176" font-size="12" fill="#64748b" text-anchor="middle">push</text>
<line x1="90" y1="160" x2="110" y2="160" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<rect x="114" y="120" width="128" height="80" rx="10" fill="#fff" stroke="#2d9a4e" stroke-width="2"/>
<text x="178" y="154" font-size="14" font-weight="700" fill="#1a1a2e" text-anchor="middle">① 規約チェック</text>
<text x="178" y="178" font-size="12" fill="#64748b" text-anchor="middle" font-family="monospace">redocly lint</text>
<line x1="242" y1="160" x2="262" y2="160" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<line x1="178" y1="200" x2="178" y2="374" stroke="#c0392b" stroke-width="1.8" stroke-dasharray="5 4" marker-end="url(#Cr)"/>
<rect x="266" y="120" width="128" height="80" rx="10" fill="#fff" stroke="#2d9a4e" stroke-width="2"/>
<text x="330" y="154" font-size="14" font-weight="700" fill="#1a1a2e" text-anchor="middle">② 破壊的変更</text>
<text x="330" y="178" font-size="12" fill="#64748b" text-anchor="middle" font-family="monospace">oasdiff</text>
<line x1="394" y1="160" x2="414" y2="160" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<rect x="418" y="120" width="128" height="80" rx="10" fill="#fff" stroke="#2d9a4e" stroke-width="2"/>
<text x="482" y="154" font-size="14" font-weight="700" fill="#1a1a2e" text-anchor="middle">③ 生成物チェック</text>
<text x="482" y="178" font-size="12" fill="#64748b" text-anchor="middle" font-family="monospace">orval --outdated</text>
<line x1="546" y1="160" x2="566" y2="160" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<line x1="482" y1="200" x2="482" y2="374" stroke="#c0392b" stroke-width="1.8" stroke-dasharray="5 4" marker-end="url(#Cr)"/>
<rect x="570" y="120" width="128" height="80" rx="10" fill="#fff" stroke="#2d9a4e" stroke-width="2"/>
<text x="634" y="154" font-size="14" font-weight="700" fill="#1a1a2e" text-anchor="middle">④ 型チェック</text>
<text x="634" y="178" font-size="12" fill="#64748b" text-anchor="middle" font-family="monospace">tsc --noEmit</text>
<line x1="698" y1="160" x2="718" y2="160" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<line x1="634" y1="200" x2="634" y2="374" stroke="#c0392b" stroke-width="1.8" stroke-dasharray="5 4" marker-end="url(#Cr)"/>
<rect x="722" y="120" width="128" height="80" rx="10" fill="#fff" stroke="#2d9a4e" stroke-width="2"/>
<text x="786" y="154" font-size="14" font-weight="700" fill="#1a1a2e" text-anchor="middle">⑤ テスト</text>
<text x="786" y="178" font-size="12" fill="#64748b" text-anchor="middle" font-family="monospace">npm test（MSW）</text>
<line x1="850" y1="160" x2="870" y2="160" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<line x1="786" y1="200" x2="786" y2="374" stroke="#c0392b" stroke-width="1.8" stroke-dasharray="5 4" marker-end="url(#Cr)"/>
<rect x="874" y="120" width="128" height="80" rx="10" fill="#fff4e6" stroke="#e85d04" stroke-width="2"/>
<text x="938" y="154" font-size="14" font-weight="700" fill="#1a1a2e" text-anchor="middle">⑥ 人のレビュー</text>
<text x="938" y="178" font-size="12" fill="#64748b" text-anchor="middle" font-family="monospace">CODEOWNERS</text>
<line x1="1002" y1="160" x2="1022" y2="160" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<line x1="938" y1="200" x2="938" y2="374" stroke="#c0392b" stroke-width="1.8" stroke-dasharray="5 4" marker-end="url(#Cr)"/>
<rect x="1026" y="120" width="90" height="80" rx="40" fill="#0066cc"/>
<text x="1071" y="166" font-size="15" font-weight="700" fill="#fff" text-anchor="middle">マージ</text>
<path d="M118 104 V96 H390 V104" fill="none" stroke="#0066cc" stroke-width="2"/>
<text x="254" y="86" font-size="13" font-weight="700" fill="#0066cc" text-anchor="middle">openapi.yaml を変えた PR だけ</text>
<path d="M422 104 V96 H846 V104" fill="none" stroke="#2d9a4e" stroke-width="2"/>
<text x="634" y="86" font-size="13" font-weight="700" fill="#2d9a4e" text-anchor="middle">すべての PR</text>
<text x="938" y="100" font-size="13" font-weight="700" fill="#e85d04" text-anchor="middle">人</text>
<line x1="330" y1="200" x2="330" y2="236" stroke="#475569" stroke-width="2" marker-end="url(#Ca)"/>
<path d="M330 240 L392 270 L330 300 L268 270 Z" fill="#fff" stroke="#475569" stroke-width="2"/>
<text x="330" y="275" font-size="12.5" font-weight="700" fill="#1a1a2e" text-anchor="middle">破壊的変更？</text>
<path d="M392 270 H938 V204" fill="none" stroke="#e85d04" stroke-width="2" marker-end="url(#Co)"/>
<rect x="468" y="280" width="440" height="24" rx="4" fill="#fff" fill-opacity="0.95"/>
<text x="688" y="297" font-size="13" font-weight="700" fill="#e85d04" text-anchor="middle">あり：PRに警告を出し、⑥で yaml オーナーの承認を必須に</text>
<text x="250" y="320" font-size="12" fill="#64748b" text-anchor="middle">なし：そのまま次へ</text>
<rect x="0" y="378" width="1116" height="52" rx="10" fill="#fdecea" stroke="#c0392b" stroke-width="2"/>
<text x="140" y="410" font-size="14.5" font-weight="700" fill="#c0392b">✗ 失敗・差し戻し</text>
<text x="290" y="410" font-size="14" fill="#1a1a2e">CIのログやレビューコメントを AI に渡して修正 → 再 push（手順は手順書に書いておく）</text>
<line x1="45" y1="378" x2="45" y2="204" stroke="#c0392b" stroke-width="2" marker-end="url(#Cr)"/>
</svg>

---

<!-- _class: appendix -->

## CIの設定例①：yamlを変えたPR（①規約・②破壊的変更）

```yaml
# .github/workflows/api-spec.yml
on:
  pull_request:
    paths: [openapi.yaml, redocly.yaml]   # yaml を変えた PR だけ動く
jobs:
  spec:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: git fetch --depth=1 origin ${{ github.base_ref }}
      - run: npm ci
      - run: npx redocly lint openapi.yaml                 # ① 規約チェック
      - uses: oasdiff/oasdiff-action/breaking@v0            # ② 破壊的変更チェック
        with:
          base: 'origin/${{ github.base_ref }}:openapi.yaml'   # main の yaml と比べる
          revision: 'HEAD:openapi.yaml'
          github-token: ${{ github.token }}              # 結果を PR にコメント
```

<span class="small-note">②は `fail-on` を付けなければ止めずに警告だけ出す。止めたいときは `fail-on: ERR`</span>

---

<!-- _class: appendix -->

## CIの設定例②：すべてのPR（③〜⑤）と人のレビュー（⑥）

<div class="cols">

<div>

```yaml
# .github/workflows/app.yml
on: pull_request
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npx orval --outdated  # ③
      - run: npx tsc --noEmit      # ④
      - run: npm test              # ⑤
```

</div>

<div>

```
# .github/CODEOWNERS
/openapi.yaml  @api-owners
```

- **③** 生成物が yaml と合っているか（再生成漏れ・手編集を検出）
- **⑥** yaml を変えた PR は、`@api-owners` の承認が必須になる
- ブランチ保護で「①〜⑤の成功」と「CODEOWNERS の承認」をマージ条件にする

</div>

</div>

---

<!-- _class: appendix -->

## 業務ロジックは「ラッパー」に書く

```typescript
// src/api/generated/todos/todos.ts（自動生成 — 触らない）
export function useListTodos() { … }

// src/hooks/useOpenTodos.ts（手書き — ビジネスロジックはここ）
import { useListTodos } from '@/api/generated/todos/todos';

export const useOpenTodos = () => {
  const query = useListTodos();
  const todos = query.data?.status === 200 ? query.data.data : [];
  return {
    ...query,
    openTodos: todos.filter((t) => !t.done),   // 未完了だけに絞る
  };
};
```

<br>

<div class="box">

**ルール：** 自動生成ファイルは **絶対に手編集しない**。再生成で上書きされる。カスタムロジックはラッパーに書く。

</div>

---

<!-- _class: appendix -->

## よく使う設定・オプション

| やりたいこと | 設定 |
|---|---|
| **axios を使いたい** | `output.httpClient: 'axios'` |
| **自作の通信関数を差し込みたい** | `output.override.mutator: { path, name }` |
| **実 API の URL を付けたい** | `output.baseUrl: 'https://api.example.com'` |
| **一部のタグだけ生成したい** | `input.filters: { tags: ['todos'] }` |
| **生成後にフォーマットしたい** | `output.formatter: 'prettier'` |
| **古い生成物を消してから生成** | `orval --clean` |
| **TanStack Query v5 向けに確実に生成** | `output.override.query.version: 5` |
| **Fetch版でエラーレスポンスを例外にしたい** | `output.override.fetch.forceSuccessResponse: true` |
| **Fetch版で `data.data` を `data` にしたい** | `output.override.fetch.includeHttpResponseReturnType: false` |
| **レスポンスを実行時にも検証したい** | `schemas: { type: 'zod' }` ＋ `override.fetch.runtimeValidation: true` |

---

<!-- _class: appendix -->

## ハマりどころ

- **`client` を明示する**：省略すると hooks ではなく axios を使う関数になる
- **`operationId` と `tags` を付ける**：関数名・hook名とファイル分割の単位になる
- **TanStack Query を先にインストールする**：未インストールだと古い版（v4）向けに生成されることがある。`override.query.version: 5` でも指定できる
- **v8 の変更点**：ESM化・Node.js 22.18 以上・既定の `httpClient` が axios → fetch に変更
- **Orval のバージョンを固定する**：版で出力が変わることがある。lockfile をコミット
- **BASE URL を二重に設定しない**：`output.baseUrl` と custom instance の `baseURL` を両方設定すると URL が二重になる
- **mutator のファイルは生成先の外に置く**：`src/api/generated/` の中に置くと `--clean` で消える
- 生成物をコミットするか（.gitignore するか）は **チームで決める**

---

<!-- _class: appendix -->

## 類似ツール比較表

| ツール | 生成物 | 特徴 |
|---|---|---|
| **Orval** | 型・クライアント・各種Query hooks・MSW・Zod | 設定ファイル1つで一式。フロント向け機能が充実 |
| **Hey API** | SDK・型・スキーマ＋多数のプラグイン | プラグイン方式。HTTPクライアントの選択肢が広い |
| **Kubb** | 型・クライアント・Query hooks・Zod・MSW など | プラグイン方式。独自プラグインも作れる |
| **openapi-typescript** | 型のみ（＋軽量な `openapi-fetch`） | 生成物が小さい。型だけ欲しい場合に |
| **swagger-typescript-api** | TS型・クラスベースクライアント | テンプレートカスタマイズが柔軟 |
| **openapi-generator** | 多言語対応（Go, Java, Python等） | 多言語対応の老舗。Java製 |

---

<!-- _class: appendix -->

## openapi-generator

**コミュニティ主導の多言語対応コードジェネレーター（OpenAPI Initiative公式ではない）**

- **GitHub**: `OpenAPITools/openapi-generator`
- 50以上の言語・フレームワークに対応（Go、Java、Python、Swift、Ruby…）
- バックエンド側のSDKやサーバースタブ生成に特に有効
- Javaランタイムが必要（Dockerイメージも提供）

```bash
# Docker経由での実行例
docker run --rm -v "${PWD}:/local" openapitools/openapi-generator-cli generate \
  -i /local/openapi.yaml \
  -g typescript-axios \
  -o /local/src/api
```

<br>

**Orvalとの使い分け：** フロントエンドはOrval、バックエンドSDKはopenapi-generatorが補完関係

---

<!-- _class: appendix -->

## swagger-typescript-api

**テンプレートによるカスタマイズ性が高いTS生成ツール**

- **GitHub**: `acacode/swagger-typescript-api`
- テンプレートで生成コードを細かく制御できる
- クラスベース・関数ベース両方の出力に対応
- Fetch / Axios どちらのHTTPクライアントにも対応

- コマンドの書き方は版によって変わるため、公式READMEを参照

<br>

**Orvalとの使い分け：** React Queryなどのフレームワーク統合は不要で、生成物を細かく制御したい場合に有効

---

<!-- _class: appendix -->

## Hey API

**プラグインで出力を選ぶ、拡張性の高いツール**

- **GitHub**: `hey-api/openapi-ts`
- HTTPクライアントを選べる（Fetch / Axios / Angular / Next.js など）
- プラグインで TanStack Query / Zod / MSW などに対応
- 公式に「initial development」とあり、**バージョン固定** が推奨されている

```typescript
// openapi-ts.config.ts
import { defineConfig } from '@hey-api/openapi-ts';
export default defineConfig({
  input: './openapi.yaml',
  output: './src/client',
  plugins: ['@hey-api/client-fetch', '@tanstack/react-query'],
});
```

---

<!-- _class: appendix -->

## Kubb

**プラグインエコシステムで多様な出力が可能**

- **GitHub**: `kubb-labs/kubb`
- Zodスキーマ・MSWモック・TanStack Query・SWRなどをプラグインで組み合わせ可能
- 仕様を共通の構造に変換し、各プラグインが1種類ずつ生成する
- 独自プラグインを書いて、生成ロジック自体をカスタマイズできる

- 設定は `npx kubb init` で作成できる（書き方は版で変わるため公式ドキュメント `kubb.dev` を参照）

---

<!-- _class: appendix -->

## openapi-typescript ＋ openapi-fetch

**「型だけ」生成する軽量なツール**

- **公式サイト**: `openapi-ts.dev`
- OpenAPI 3.0 / 3.1 から **TypeScriptの型だけ** を生成（実行時のコードは出ない）
- `openapi-fetch`：生成した型を使う **約6kB** の型安全な fetch ラッパー
- TanStack Query 連携の `openapi-react-query` もある

```bash
npx openapi-typescript ./openapi.yaml -o ./src/api/schema.d.ts
```

<br>

**Orvalとの使い分け：** 生成コードを最小にしたい・hooksは自分で書きたい場合に

---

<!-- _class: appendix -->

## ツール選定ガイド

<svg class="flow" viewBox="0 0 1120 392" xmlns="http://www.w3.org/2000/svg" font-family="'Hiragino Sans','Noto Sans JP','Yu Gothic',sans-serif">
<defs><marker id="Fa" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#475569"/></marker><marker id="Fb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#0066cc"/></marker><marker id="Fo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#e85d04"/></marker></defs>
<rect x="0" y="120" width="240" height="96" rx="12" fill="#fff" stroke="#0066cc" stroke-width="2.5"/>
<text x="120" y="160" font-size="16" font-weight="700" fill="#0066cc" text-anchor="middle">フロントエンド</text>
<text x="120" y="186" font-size="16" font-weight="700" fill="#0066cc" text-anchor="middle">（TypeScript）？</text>
<line x1="240" y1="168" x2="300" y2="168" stroke="#475569" stroke-width="2"/>
<line x1="300" y1="32" x2="300" y2="362" stroke="#475569" stroke-width="2"/>
<text x="262" y="150" font-size="14" font-weight="700" fill="#2d9a4e">Yes</text>
<text x="262" y="356" font-size="14" font-weight="700" fill="#e85d04">No</text>
<line x1="300" y1="32" x2="326" y2="32" stroke="#475569" stroke-width="2" marker-end="url(#Fa)"/>
<rect x="330" y="8" width="470" height="48" rx="8" fill="#f8fafc" stroke="#c5d9f5" stroke-width="1.5"/>
<text x="348" y="38" font-size="15.5" fill="#1a1a2e">hooks・モックまで、設定1つで一式欲しい</text>
<line x1="800" y1="32" x2="846" y2="32" stroke="#475569" stroke-width="2" marker-end="url(#Fa)"/>
<rect x="850" y="8" width="260" height="48" rx="8" fill="#0066cc" stroke="#0066cc" stroke-width="2"/>
<text x="980" y="38" font-size="15.5" font-weight="700" fill="#fff" text-anchor="middle">Orval</text>
<line x1="300" y1="92" x2="326" y2="92" stroke="#475569" stroke-width="2" marker-end="url(#Fa)"/>
<rect x="330" y="68" width="470" height="48" rx="8" fill="#f8fafc" stroke="#c5d9f5" stroke-width="1.5"/>
<text x="348" y="98" font-size="15.5" fill="#1a1a2e">HTTPクライアントなどを細かく選びたい</text>
<line x1="800" y1="92" x2="846" y2="92" stroke="#475569" stroke-width="2" marker-end="url(#Fa)"/>
<rect x="850" y="68" width="260" height="48" rx="8" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="980" y="98" font-size="15.5" font-weight="700" fill="#0066cc" text-anchor="middle">Hey API</text>
<line x1="300" y1="152" x2="326" y2="152" stroke="#475569" stroke-width="2" marker-end="url(#Fa)"/>
<rect x="330" y="128" width="470" height="48" rx="8" fill="#f8fafc" stroke="#c5d9f5" stroke-width="1.5"/>
<text x="348" y="158" font-size="15.5" fill="#1a1a2e">生成ロジック自体をカスタマイズしたい</text>
<line x1="800" y1="152" x2="846" y2="152" stroke="#475569" stroke-width="2" marker-end="url(#Fa)"/>
<rect x="850" y="128" width="260" height="48" rx="8" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="980" y="158" font-size="15.5" font-weight="700" fill="#0066cc" text-anchor="middle">Kubb</text>
<line x1="300" y1="212" x2="326" y2="212" stroke="#475569" stroke-width="2" marker-end="url(#Fa)"/>
<rect x="330" y="188" width="470" height="48" rx="8" fill="#f8fafc" stroke="#c5d9f5" stroke-width="1.5"/>
<text x="348" y="218" font-size="15.5" fill="#1a1a2e">テンプレートで生成コードを制御したい</text>
<line x1="800" y1="212" x2="846" y2="212" stroke="#475569" stroke-width="2" marker-end="url(#Fa)"/>
<rect x="850" y="188" width="260" height="48" rx="8" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="980" y="218" font-size="15.5" font-weight="700" fill="#0066cc" text-anchor="middle">swagger-typescript-api</text>
<line x1="300" y1="272" x2="326" y2="272" stroke="#475569" stroke-width="2" marker-end="url(#Fa)"/>
<rect x="330" y="248" width="470" height="48" rx="8" fill="#f8fafc" stroke="#c5d9f5" stroke-width="1.5"/>
<text x="348" y="278" font-size="15.5" fill="#1a1a2e">型だけでいい</text>
<line x1="800" y1="272" x2="846" y2="272" stroke="#475569" stroke-width="2" marker-end="url(#Fa)"/>
<rect x="850" y="248" width="260" height="48" rx="8" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="980" y="278" font-size="15.5" font-weight="700" fill="#0066cc" text-anchor="middle">openapi-typescript</text>
<line x1="310" y1="317" x2="1110" y2="317" stroke="#cbd5e1" stroke-width="1.5" stroke-dasharray="6 5"/>
<line x1="300" y1="362" x2="326" y2="362" stroke="#475569" stroke-width="2" marker-end="url(#Fa)"/>
<rect x="330" y="338" width="470" height="48" rx="8" fill="#f8fafc" stroke="#c5d9f5" stroke-width="1.5"/>
<text x="348" y="368" font-size="15.5" fill="#1a1a2e">バックエンド・モバイルなど、多言語で使いたい</text>
<line x1="800" y1="362" x2="846" y2="362" stroke="#475569" stroke-width="2" marker-end="url(#Fa)"/>
<rect x="850" y="338" width="260" height="48" rx="8" fill="#fff" stroke="#0066cc" stroke-width="2"/>
<text x="980" y="368" font-size="15.5" font-weight="700" fill="#0066cc" text-anchor="middle">openapi-generator</text>
</svg>

---

<!-- _class: appendix -->

## 参考リンク

**OpenAPI**
- OpenAPI 仕様: `spec.openapis.org/oas/latest.html`
- Learn OpenAPI（入門・ベストプラクティス）: `learn.openapis.org`
- Swagger Editor（ブラウザで仕様を書いて確認）: `editor.swagger.io`

**Orval**
- 公式ドキュメント: `orval.dev/docs`　Playground: `orval.dev/playground`
- Custom Axios Instance: `orval.dev/docs/guides/custom-axios`
- Fetch Client: `orval.dev/docs/guides/fetch-client`
- Custom HTTP Client（mutator）: `orval.dev/docs/guides/custom-client`
- 設定オプション一覧: `orval.dev/docs/reference/configuration/output`
- LLM向けドキュメント: `orval.dev/llms.txt`

**類似ツール**
- Hey API: `heyapi.dev`　Kubb: `kubb.dev`　openapi-typescript: `openapi-ts.dev`
- openapi-generator: `openapi-generator.tech`　swagger-typescript-api: `github.com/acacode/swagger-typescript-api`
