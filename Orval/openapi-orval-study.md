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
5. **AI時代のOrval活用** — AIコーディングとの組み合わせ
6. **（Appendix）よく使う設定・類似ツール**（配布資料）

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

```
openapi.yaml（単一の信頼できる情報源）
        │
        ├── Swagger UI ──────────────── API ドキュメント（HTML）
        ├── Orval / openapi-generator ── クライアントコード
        ├── Prism / Mockoon ─────────── モックサーバー
        └── oapi-codegen ────────────── サーバースタブ（Go等）
```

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

```
openapi.yaml ──→ npx orval ──→ 生成物
（約束事）      （orval.config.ts     ・型（Todo など）
                 を読んで生成）       ・通信関数（getTodo など）
                                      ・hooks（useGetTodo など）
                                      ・MSWモック・ダミーデータ
```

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

<br>

- `client: 'react-query'` だけ書くと → **Fetch API で動く TanStack Query の hooks** が出る
- `client` を書き忘れると → hooksは出ず、**axios が必要な関数** が出る

<div class="warning-box">

**`client` は必ず明示する。** `httpClient` の違いは「3. FetchとAxios」の章で詳しく見ます。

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

## 生成コード ① 型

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

## 生成コード ② 通信関数と hooks（抜粋・既定の fetch 版）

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

## コンポーネントから使う（fetch 版）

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

## MSWモック生成機能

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

## Orvalを使う前後の比較

| 観点 | 手書き | Orval導入後 |
|---|---|---|
| API追加コスト | 通信関数＋hooks＋型を手書き | 仕様を更新して `npx orval` |
| 仕様変更への追従 | 手動で型定義を更新 | 再生成で追従。ズレは **型エラーで検出** |
| 型安全性 | 書き漏れ・ミスのリスク | スキーマから厳密に生成 |
| チームの統一感 | メンバーごとにバラつく | 生成物は毎回同じ形 |
| モック作成 | 別途手書き | MSWハンドラーも自動生成 |

---

## 注意：型は「実行時のチェック」ではない

<span class="tag tag-green">第2回 Zod</span>

<div class="warning-box">

TypeScriptの型は **コンパイル時** のチェックだけ。APIが実際に返したデータが型どおりかは、**実行時には確認されない**。

</div>

<br>

- 第2回では `z.infer` で「静的な型」と「実行時の検証」をつなげた。APIのレスポンスにも同じ考え方が使える
- Orvalは **Zodスキーマも生成できる**（`schemas: { type: 'zod' }`）
- fetch版なら、生成したZodでレスポンスを実行時に検証することもできる
  （`override.fetch.runtimeValidation: true`。mutator を使う場合は対象外。設定は Appendix 参照）

<br>

> 第2回で手書きした `z.object({...})` のようなスキーマも、OpenAPIから作れるということ

---

<!-- _class: section-divider -->

# 3. FetchとAxiosで生成結果はどう違う？

`httpClient` の設定1つで、生成コードと使い方が変わる

---

## hooks と 通信 は役割が別

<span class="tag tag-green">第1回 Roadmap</span>

第1回の「API Calls」：**Axiosは通信だけを担当。キャッシュ管理は TanStack Query と組み合わせる**

<br>

```
コンポーネント
    │  useGetTodo(id)
    ▼
TanStack Query（client: 'react-query'）   … キャッシュ・ローディング状態の管理
    │  queryFn として呼ぶ
    ▼
通信関数 getTodo（httpClient: 'fetch' or 'axios'）   … 実際にHTTPリクエストを送る
    │
    ▼
  API
```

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

```tsx
// Fetch 版：status で分岐する
const { data, isPending, isError } = useGetTodo(id);
if (isPending) return <p>読み込み中…</p>;
if (isError) return <p>通信エラー</p>;                 // ネットワーク断など
if (data.status !== 200) return <p>見つかりませんでした</p>;  // 404 はここ
return <p>{data.data.title}</p>;
```

```tsx
// Axios 版：404 も error に入る
const { data, isPending, isError, error } = useGetTodo(id);
if (isPending) return <p>読み込み中…</p>;
if (isError) return <p>エラー：{error.response?.status}</p>;  // 404 もここ
return <p>{data.data.title}</p>;
```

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

## 全体像

```
コンポーネント
    │  useGetTodo(id)
    ▼
生成された通信関数 getTodo（自動生成・触らない）
    │  customInstance({ url: '/todos/1', method: 'GET' })
    ▼
customInstance（mutator・自分で書く）
    │
    ▼
AXIOS_INSTANCE（自分で書く）
    ├─ baseURL ………………… 環境ごとのバックエンドURL
    ├─ request interceptor …… 認証トークンを付ける
    └─ response interceptor … 共通のエラー処理
    │
    ▼
  API
```

**自分で書くのは1ファイル（`custom-instance.ts`）だけ**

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

GitHub Copilot・AIコーディングとどう組み合わせるか

---

## AIコーディングが変えたもの

**GitHub Copilot・Cursor・Claude Code などによって**

- ボイラープレートコードの生成速度が劇的に向上
- コードレビューの重要性がむしろ増している
- **「AIが生成したコードが正しいか」の検証コストが課題**

<br>

<div class="warning-box">

**AIが苦手なこと：** AIはAPIの実際の仕様を知らない。
「`todo.isDone` なのか `todo.done` なのか」「このエンドポイントは存在するのか」をAIは推測するしかない。

</div>

---

## AIとAPIの間に生まれるギャップ

```
❌ AIコーディングだけに頼るワークフロー

AIに「Todo一覧を表示するコンポーネントを書いて」と依頼
        ↓
AIが /api/todo/list を呼ぶコードを生成
        ↓
実際のAPIは /api/todos だった
        ↓
実行時エラー。型定義も微妙に違う。
```

<br>

**問題の本質：** AIはドキュメントではなく「推測」でコードを書く

---

## 役割分担：Orval と AI

| | Orval（コード生成ツール） | AI（コーディングエージェント） |
|---|---|---|
| **性質** | 仕様・設定・版が同じなら **同じ出力** | 同じ指示でも出力が揺れる |
| **得意** | 型・通信関数・hooks・モック | 画面・状態管理・UX・テスト |
| **正しさの根拠** | **型** が OpenAPI と一致 | レビュー・テストで確認 |
| **仕様変更時** | 再生成すれば追従 | 指示し直し・修正が必要 |

<br>

<div class="success-box">

**決まった形のコードは Orval、判断が要るコードは AI**
AIは生成された型・hooksを **使う側** に回すと、間違えたら型エラーで止まる

</div>

---

## OpenAPI + Orvalがその橋渡しになる

```
✅ Orvalを組み込んだワークフロー

バックエンドが openapi.yaml を更新
        ↓
npx orval で型定義・hooksを再生成（CIに組み込み可能）
        ↓
AIがコードを書く際に生成済みの型・hooksを参照する
        ↓
「useGetTodo() を使って」「Todo 型は既に定義済み」
        ↓
型エラーがあればTypeScriptコンパイラが即座に検出
```

<br>

<div class="success-box">

**OpenAPI仕様 → Orval生成コード → AIが使う** という流れで、AIの「推測コード」を型で防げる

</div>

---

## AIへの頼み方が変わる

```
❌ 曖昧な依頼
「Todoの詳細をAPIから取ってきて表示するコンポーネントを作って」
→ AIが URL や型を推測して書く

✅ 生成物を指定した依頼
「src/api/generated/todos/todos.ts の useGetTodo を使って Todo の詳細を表示して。
 エラー時はエラーメッセージを表示。テストは todos.msw.ts のハンドラーを使って」
→ AIは既にある型・hooks・モックの上に書く
```

**AIは生成済みの型・hooksを「地図」として使える**

- `import { useGetTodo } from '@/api/generated/todos/todos'` を前提にできる
- 型エラーが出ればAIが自動で修正の方向性を判断できる
- テストもMSWモックが既にあるので「既存のモックを使って」と依頼できる

---

## AIへのルールを書いておく

リポジトリの AI 向け指示ファイル（`AGENTS.md`・`CLAUDE.md` など）に明記する

```markdown
## API 通信のルール
- API 仕様の正は openapi.yaml。型や fetch 処理を手書きしない
- src/api/generated/ は Orval の生成物。直接編集しない
- 共通処理（BASE URL・認証・共通エラー）は src/api/mutator/ に書く
- 画面のデータ取得は生成された useXxx hooks を使う
- テストの API モックは生成された *.msw.ts を使う
- 作業の最後に npx tsc --noEmit とテストを実行する
```

<br>

AIが独自の fetch や型を書き始めるのを **減らす効果が期待できる**

---

## AIに Orval の知識を渡す

**Orval公式の Agent Skill**（Orvalリポジトリに同梱）

```bash
# Claude Code
/plugin marketplace add orval-labs/orval
/plugin install orval@orval

# その他のエージェント
npx skills add orval-labs/orval
```

<br>

- 各クライアント・Zod・MSW・mutatorなどの設定ノウハウが入っている
- **LLM向けドキュメント**：`orval.dev/llms.txt`（AIに読ませる用の要約）
- 「Orvalの設定を書いて」とAIに頼むとき、**最新の正しい情報** を元にしてもらえる

---

## 開発フローに組み込む

```
① バックエンドが openapi.yaml を更新してPRを出す
         │
② CI（GitHub Actions等）で Orval の生成結果をチェック
         │
③ TypeScript 型チェックで破壊的変更を検出
         │
④ フロントエンド開発者（＋AI）が生成コードを使って機能開発
```

**GitHub Actionsの例**

```yaml
- run: npm ci
- run: npx orval --outdated     # 再生成漏れ・生成物の手編集を検出（差分があれば失敗）
- run: npx tsc --noEmit         # 型の整合性チェック
- run: npm test
```

- `--outdated`：ファイルを書き換えずに比較だけする。人でもAIでも **生成物を直接いじった変更** は止まる

---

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

## 限界と注意点

| 注意点 | 内容 |
|---|---|
| **型と実行時は別** | 実際のレスポンスの検証は既定でオフ（Zodと組み合わせれば可能。mutator使用時は対象外） |
| **エラーの扱い** | Fetch版は 404 / 500 でも例外にならない。`status` で分岐を |
| **仕様の持ち主** | フロントだけで OpenAPI を書き換えると、単一の情報源が壊れる |
| **出力の再現性** | Orval や TanStack Query の版で出力が変わる。版を固定する |
| **AIの出力** | ルール・スキル・CIは失敗を減らす仕組みで、保証ではない |

---

## まとめ

```
API仕様の信頼できる唯一の情報源（Single Source of Truth）
                │
         openapi.yaml
                │
        ┌───────┴────────┐
     Orval生成           Swagger UI
        │                   │
   型・hooks・MSWモック   APIドキュメント
        │
   custom instance で BASE URL・認証・共通エラーを1か所に
        │
   AIコーディングの「地図」として機能
        │
   型エラーで仕様ズレをコンパイル時に検出
```

---

## 今日のポイント

1. **OpenAPI** はAPIを「YAML一枚」で管理する業界標準
2. **Orval** はそのYAMLから型・通信関数・hooks・モックを自動生成
3. **Fetch / Axios** で戻り値とエラーの扱いが違う。Fetch版は `status` で分岐する
4. **custom instance（mutator）** で BASE URL・認証・共通エラー処理を1か所にまとめる
5. **AI時代** こそ「正確な型情報」がAIの推測ミスを防ぐ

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

```
フロントエンド（TypeScript）のプロジェクト？
        ├─ Yes
        │     ├─ hooks・モックまで設定1つで一式欲しい ─→ Orval
        │     ├─ HTTPクライアント等を細かく選びたい ──→ Hey API
        │     ├─ 生成ロジック自体をカスタマイズしたい ─→ Kubb
        │     ├─ テンプレートで生成コードを制御したい ─→ swagger-typescript-api
        │     └─ 型だけでいい ───────────────────→ openapi-typescript
        │
        └─ No（バックエンド・モバイルなど多言語で使いたい）
                                              ─→ openapi-generator
```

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
