---
marp: true
theme: default
paginate: true
size: 16:9
footer: 'フロントエンド勉強会｜OpenAPIからの自動生成 - Orvalの利用'
style: |
  section {
    font-family: 'Meiryo', 'Noto Sans CJK JP', 'Hiragino Sans', sans-serif;
    font-size: 22px;
    padding: 40px 56px 56px;
    color: #1f2937;
    background: #ffffff;
    place-content: start stretch !important;
  }
  footer { font-size: 11px; color: #9ca3af; left: 56px; bottom: 16px; }
  section::after { font-size: 12px; color: #9ca3af; }
  h1 { font-size: 46px; color: #2e1065; }
  h2 { font-size: 32px; color: #2e1065; margin: 0 0 0.45em; }
  h3 { font-size: 21px; color: #6d28d9; margin: 0.35em 0 0.15em; }
  strong { color: #6d28d9; }
  ul, ol { margin: 0.1em 0; padding-left: 1.2em; }
  li { margin: 0.12em 0; }
  code { font-family: Consolas, 'Liberation Mono', monospace; font-size: 0.9em; background: transparent; color: #be185d; }
  pre { font-size: 15px; line-height: 1.35; border-radius: 8px; background: #f1f5f9 !important; border: 1px solid #e2e8f0; margin: 0.3em 0; padding: 10px 14px; }
  pre code { color: #1f2937; }
  table { font-size: 17px; border-collapse: collapse; width: 100%; display: table; }
  th { background: #ede9fe; color: #2e1065; text-align: left; }
  th, td { padding: 4px 10px; border: 1px solid #e5e7eb; }
  .src { position: absolute; bottom: 34px; left: 56px; right: 100px; font-size: 11px; color: #6b7280; }
  .tag { position: absolute; top: 44px; right: 56px; font-size: 14px; font-weight: bold; padding: 3px 14px; border-radius: 999px; background: #ede9fe; color: #6d28d9; }
  .tag.p { background: #fef3c7; color: #b45309; }
  .tag.p2 { right: 140px; }
  .itag { display: inline-block; font-size: 14px; font-weight: bold; padding: 1px 12px; border-radius: 999px; background: #ede9fe; color: #6d28d9; margin-right: 8px; }
  .itag.p { background: #fef3c7; color: #b45309; }
  .cols { display: grid; grid-template-columns: minmax(0,1fr) minmax(0,1fr); gap: 24px; }
  .cols.l { grid-template-columns: minmax(0,0.42fr) minmax(0,0.58fr); }
  .cols.r { grid-template-columns: minmax(0,0.6fr) minmax(0,0.4fr); }
  .cols.three { grid-template-columns: repeat(3, minmax(0,1fr)); }
  .card code { word-break: break-all; }
  .card { background: #f5f3ff; border-radius: 10px; padding: 10px 16px; }
  .card.g { background: #f1f5f9; }
  .card.w { background: #fef3c7; }
  .card.y { background: #fffbeb; }
  .card h3 { margin-top: 0; }
  .note { font-size: 17px; color: #4b5563; }
  .flow { display: flex; align-items: stretch; gap: 10px; margin: 6px 0 14px; }
  .flow .n { flex: 1; border: 2px solid #6d28d9; border-radius: 10px; padding: 8px; text-align: center; background: #faf5ff; font-size: 15px; display: flex; flex-direction: column; justify-content: center; }
  .flow .n b { color: #6d28d9; font-size: 17px; }
  .flow .n.gen { border-color: #047857; background: #ecfdf5; } .flow .n.gen b { color: #047857; }
  .flow .n.ai { border-color: #b45309; background: #fffbeb; } .flow .n.ai b { color: #b45309; }
  .flow .a { align-self: center; color: #a78bfa; font-size: 26px; }
  section.small { font-size: 19px; }
  section.small table { font-size: 15px; }
  section.small pre { font-size: 13.5px; }
  section.lead { background: #2e1065; color: #ede9fe; place-content: safe center center !important; }
  section.lead h1 { color: #fff; font-size: 52px; margin-bottom: 0.1em; }
  section.lead h2 { color: #fff; }
  section.lead footer, section.lead::after { display: none; }
  section.chapter { background: #f5f3ff; place-content: safe center center !important; }
  section.chapter h1 { font-size: 44px; color: #2e1065; line-height: 1.3; margin: 0; }
  section.chapter footer { display: none; }
---

<!-- _class: lead -->
<!-- _paginate: false -->

# OpenAPIからの自動生成
## 〜 Orval の利用 〜

社内フロントエンド勉強会
対象：入社2年目以上（フロントエンド開発経験は少なめでOK）
<span style="font-size:18px">情報は2026年12月時点（Orval v8.51.0 で動作確認）</span>

<!-- 所要時間の目安：本編約30分。Part1 約7分、Part2 約12分、Part3 約10分。Appendix は時間があれば紹介し、なければ配布資料として案内する。 -->

---

## 今日のゴールとアジェンダ

<div class="cols">
<div class="card">

### 今日のゴール
- **OpenAPI** が「フロントとバックの約束事を、機械が読める形で書いたもの」だと説明できる
- **Orval** で OpenAPI から型・通信関数・hooks・モックを生成する流れがわかる
- **AI にコードを書かせる開発** の中で、Orval をどこに置くと効くかを考えられる

</div>
<div class="card g">

### アジェンダ（目安）
1. OpenAPI とは（7分）
2. Orval とは（12分）
3. AI でコードを実装する時代に、Orval をどこに組み込むか（10分）
4. （Appendix）類似ツールの紹介

</div>
</div>

### スライド内の表記
<span class="itag">公式</span> 公式ドキュメント・仕様書・公式リポジトリに書かれていること
<span class="itag p">提案</span> 公式情報をもとに、本資料が「こう使うとよい」と提案していること
<span class="note">各スライド下部に出典 URL を記載しています</span>

<!-- 冒頭1分。表記ルール（公式／提案）を説明しておく。 -->

---

<!-- _class: chapter -->

# Part 1
# OpenAPI とは

---

## まず「困りごと」から

フロントエンドは API を呼んで画面を作ります。よくある書き方：

```ts
// 手書きの型と fetch
type Todo = { id: number; title: string; isDone: boolean }; // ← 本当は done ?

const res = await fetch(`/api/todos/${id}`);
const todo: Todo = await res.json(); // 型は「そうであってほしい」という願望
```

- バックエンドの項目名・型が変わっても **フロントのコンパイルは通ってしまう**
- 実行して初めて `undefined` に気づく
- API ドキュメント（Wiki・Excel 等）と実装が **だんだんズレる**

<div class="card">

「フロントとバックの約束事」を、人ではなく **機械が読める形** で1か所にまとめたい　→　それが **OpenAPI**

</div>

<!-- 1分半。手書きの型が願望でしかないことを強調。 -->

---

## OpenAPI とは
<span class="tag">公式</span>

### 定義
- **HTTP API を記述するための標準仕様**（OpenAPI Specification / OAS）
- 仕様に沿って書いたファイルを **OpenAPI Description（OAD）** と呼ぶ
- YAML / JSON のテキストなので、人も読めるし **ツールも読める**
- ベンダー中立：Linux Foundation 配下の **OpenAPI Initiative（OAI）** が策定

### 歴史をひとことで
- 元は **Swagger 2.0**。2015年に SmartBear が寄贈し、同年11月に OAI が発足
- 2016年に **OpenAPI Specification** として独立したプロジェクトになった

<div class="src">出典: https://learn.openapis.org/ ／ https://www.openapis.org/faq</div>

<!-- 1分。歴史は軽く流してよい。 -->

---

<!-- _class: small -->

## 最小の OpenAPI を読んでみる
<span class="tag">公式</span>

<div class="cols l">
<div>

```yaml
openapi: 3.1.0
info: { title: Todo API, version: 1.0.0 }
paths:
  /todos/{todoId}:
    get:
      operationId: getTodo
      tags: [todos]
      parameters:
        - name: todoId
          in: path
          required: true
          schema: { type: integer }
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Todo'
components:
  schemas:
    Todo:
      type: object
      required: [id, title, done]
      properties:
        id:    { type: integer }
        title: { type: string }
        done:  { type: boolean }
```

</div>
<div>

| フィールド | 役割 |
|---|---|
| `openapi` | 使っている仕様のバージョン |
| `info` | API のタイトル・バージョンなどのメタ情報 |
| `servers` | API の接続先 URL |
| `paths` | URL と HTTP メソッドごとの操作の定義 |
| `operationId` | 操作の名前（**Orval が生成する関数名の元**） |
| `tags`（操作内） | 操作のグループ分け（**Orval のファイル分割単位**）。トップレベルの `tags` はタグの説明 |
| `components` | 再利用するスキーマ・パラメータ等 |
| `$ref` | 別の場所の定義を参照 |
| `security` / `webhooks` | 認証方式の適用 / API 側から呼び出すコールバック（3.1〜） |

</div>
</div>

<div class="src">出典: https://spec.openapis.org/oas/latest.html</div>

<!-- 2分。operationId と tags が Orval の生成に効くことだけ押さえる。右の表は詳細なので流してよい。 -->

---

<!-- _class: small -->

## OpenAPI で何ができる？ と バージョンの流れ
<span class="tag">公式</span>

<div class="cols">
<div>

### 1つの定義から作れるもの

| 用途 | 内容 |
|---|---|
| ドキュメント生成 | 定義から読みやすい API ドキュメントを生成 |
| **コード生成** | クライアント・サーバーのコードを生成（**今日の主役**） |
| モックサーバー | 実装前にサンプルレスポンスでテスト |
| バリデーション / Lint | 定義の正しさ・社内ルール準拠をチェック |
| データ検証 | 実際のリクエスト / レスポンスが定義どおりか確認 |
| セキュリティ分析 | 設計段階で脆弱性の可能性を見つける |

</div>
<div>

### バージョン

| 版 | 時期 | ポイント |
|---|---|---|
| Swagger 2.0 | 〜2015 | OpenAPI の前身（Orval も読み込める） |
| OpenAPI 3.0 | 2017 | 構造を大きく整理（`components` など） |
| OpenAPI 3.1 | 2021 | JSON Schema 2020-12 と整合 |
| **OpenAPI 3.2** | **2025年9月** | 階層タグ・ストリーミング等を追加。**3.1 から破壊的変更なし**（2026年9月にパッチ版 3.2.1） |

- 3.1 → 3.2 はバージョン番号を書き換えるだけで既存の定義がそのまま有効
- ツール側の対応は個別に確認。Orval 公式の記載は「OpenAPI v3 / Swagger v2」

</div>
</div>

<div class="src">出典: https://learn.openapis.org/ ／ https://spec.openapis.org/oas/ ／ https://github.com/OAI/OpenAPI-Specification/releases/tag/3.2.0 ／ https://learn.openapis.org/upgrading/v3.1-to-v3.2</div>

<!-- 1分。コード生成が今日の主役であることと、3.2 は互換性ありだけ伝える。 -->

---

## Design-first と Code-first
<span class="tag">公式</span>

<div class="cols">
<div class="card g">

### Code-first
先に API を実装し、あとからコメントやアノテーションで OpenAPI を出力する

</div>
<div class="card">

### Design-first
先に OpenAPI を書き、それに合わせてコードを書く

</div>
</div>

- OpenAPI 公式のベストプラクティスは **Design-first を強く推奨**
  - OpenAPI で表現しきれない API を後から作ってしまうのを防げる
- どちらの方式でも **情報を1か所にする**（重複させると片方だけ更新されてズレる）
- OpenAPI の定義は **ソースコードと同じくバージョン管理し、CI に組み込む**

<span class="itag p">提案</span> Code-first のチームでも Orval は使える：バックエンドのコードから出力した OpenAPI を取り込んで生成する

<div class="src">出典: https://learn.openapis.org/best-practices.html</div>

<!-- 1分半。Design-first と単一の情報源。 -->

---

<!-- _class: chapter -->

# Part 2
# Orval とは

---

## Orval とは
<span class="tag">公式</span>

<div class="card">

OpenAPI v3 / Swagger v2（YAML・JSON）から **型安全な TypeScript クライアント** を生成するツール（MIT ライセンス）

</div>

### 公式が掲げる3つの目的
1. **TypeScript の型（モデル）** を生成
2. **型付きの HTTP リクエスト関数** を生成
3. **MSW のモック** を生成し、バックエンドなしでテスト

### 通信部分の既定値に注意
- React Query などのクエリ系クライアントの通信は **Fetch API が既定**（`httpClient: 'fetch'`）。axios にも変えられる
- `client` を省略した場合の既定は `axios-functions`（**axios を使う関数**）→ `client` は **明示するのがおすすめ**
- GitHub：`orval-labs/orval`　Playground（ブラウザで試せる）：https://orval.dev/playground

<div class="src">出典: https://orval.dev/docs ／ https://orval.dev/docs/reference/configuration/output ／ https://github.com/orval-labs/orval</div>

<!-- 1分半。client 省略時は axios になる点に注意を促す。 -->

---

<!-- _class: small -->

## この先に出てくる用語ミニ辞典

| 用語 | ひとことで |
|---|---|
| **hooks** | React のコンポーネントから状態やデータ取得を使うための関数（`useXxx` という名前） |
| **TanStack Query（旧称 React Query）** | サーバーからのデータ取得とキャッシュを管理するライブラリ。Vue / Svelte 版もある |
| **queryKey** | TanStack Query がキャッシュを見分けるためのキー |
| **MSW（Mock Service Worker）** | ブラウザやテストで API リクエストを横取りして、偽のレスポンスを返すライブラリ |
| **Faker** | それらしいダミーデータ（名前・数値など）を作るライブラリ |
| **Zod** | 実行時に値の形（型）をチェックするライブラリ |
| **mutator** | Orval が生成した通信処理を、自作の関数に差し替える仕組み（認証ヘッダー付与など） |
| **ESM** | JavaScript の標準モジュール形式（`import` / `export`） |
| **`tsc --noEmit`** | TypeScript の型チェックだけを実行するコマンド |
| **MCP（Model Context Protocol）** | AI エージェントが外部のツールや API を呼ぶための共通の仕組み（Part 3 で解説） |

<!-- 1分。必要なところだけ読み上げ、あとは参照用。 -->

---

<!-- _class: small -->

## Orval が作るものと、対応クライアント
<span class="tag">公式</span>

<div class="flow">
  <div class="n"><b>openapi.yaml</b>約束事（仕様）</div>
  <div class="a">➜</div>
  <div class="n"><b>npx orval</b>orval.config.ts を読んで生成</div>
  <div class="a">➜</div>
  <div class="n gen"><b>生成物</b>型・通信関数・hooks<br>MSW モック・Faker データ・Zod スキーマ</div>
</div>

`output.client` で生成するコードの種類を、`httpClient`（`fetch` / `axios` / `angular`）で通信の実装を選ぶ

| 分類 | client に指定できる値 |
|---|---|
| **データ取得（hooks）** | `react-query` `vue-query` `svelte-query` `solid-query` `angular-query` `swr` `pinia-colada` |
| **HTTP クライアント** | `fetch` `axios` `axios-functions`（client 省略時の既定） `angular` |
| **フレームワーク** | `solid-start` `hono`（サーバー側） |
| **スキーマ / バリデーション** | `zod` `valibot` `effect`（Effect Schema） |
| **AI 連携** | `mcp`（MCP サーバーを生成。Part 3 で紹介） |

例：`client: 'react-query'` ＋ `httpClient: 'fetch'` ＝ Fetch API で動く React Query の hooks

<div class="src">出典: https://orval.dev/docs/guides/basics ／ https://orval.dev/docs/reference/configuration/output</div>

<!-- 1分。 -->

---

<!-- _class: small -->

## 導入と設定ファイル
<span class="tag">公式</span>

<div class="cols l">
<div>

### ① インストール（開発依存）
`npm install orval -D`

### ② `orval.config.ts` を作る（右）

### ③ 実行
`npx orval`　設定ファイルを自動で探して生成
`npx orval --watch`　仕様の変更を監視して再生成

### 注意
- v8 は **Node.js 22.18 以上** が必要（古い Node なら公式 Docker イメージも可）
- 設定なしでも `orval --input ./petstore.yaml --output ./src/petstore.ts` で動くが、この場合は **axios を使うコード** が出る（axios のインストールが必要）

</div>
<div>

```ts
// orval.config.ts
import { defineConfig } from 'orval';

export default defineConfig({
  todo: {
    input: { target: './openapi.yaml' },  // 読み込む仕様
    output: {
      mode: 'tags-split',      // タグごとに分割
      target: './src/api/generated',
      schemas: './src/api/generated/model',
      client: 'react-query',   // hooks を生成
      mock: true,              // MSW モックも生成
    },
  },
});
```

- `mode`：`single`（1ファイル・既定）／`split`／`tags`／`tags-split` ほか、1操作1ファイルの `tags-operations` 系もある

</div>
</div>

<div class="src">出典: https://orval.dev/docs/installation ／ https://orval.dev/docs/quick-start ／ https://orval.dev/docs/guides/react-query ／ https://orval.dev/docs/reference/configuration/output</div>

<!-- 1分半。 -->

---

<!-- _class: small -->

## 実行すると…（実際の生成結果）

<div class="cols r">
<div>

```text
$ npx orval
🍻 orval v8.51.0 - A swagger client generator for typescript
todo - 🎉 Todo API - Your OpenAPI spec has been converted
       into ready to use orval!

src/api/generated/
├── index.ts
├── model/
│   ├── index.ts
│   └── todo.ts          ← 型
└── todos/               ← OpenAPI の tag 単位
    ├── todos.ts         ← 通信関数 + hooks
    ├── todos.msw.ts     ← MSW ハンドラー
    └── todos.faker.ts   ← ダミーデータ生成
```

</div>
<div>

```ts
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

</div>
</div>

- 前のスライドの設定と Todo API の定義で、本資料作成時に実際に生成した結果
- OpenAPI で `required` に書いた項目は必須、それ以外は `?`（任意）になる
- 先頭に **「Do not edit manually.」** → 生成物は **手で直さない**。直したいときは **OpenAPI か設定を直して再生成** する

<!-- 1分。生成物は手で直さない。 -->

---

## 生成コード：通信関数と hooks（抜粋）

```ts
export const getTodo = async (todoId: number, options?: RequestInit)
  : Promise<getTodoResponse> => {
  const res = await fetch(getGetTodoUrl(todoId), { ...options, method: 'GET' });
  // …レスポンスを解析して { data, status, headers } で返す
};

export const getGetTodoQueryKey = (todoId: number) => [`/todos/${todoId}`] as const;

export function useGetTodo(todoId: number, options?: { /* query / fetch の設定 */ }) {
  // useQuery に queryKey・queryFn・enabled を組み立てて渡している
}
```

- `operationId: getTodo` → 通信関数 `getTodo`、hook `useGetTodo` が生成される
- TanStack Query の **queryKey も自動生成**（キャッシュのキー管理を手書きしなくてよい）
- 引数 `todoId` は OpenAPI で `integer` → `number` **型が強制される**

<!-- 1分。 -->

---

<!-- _class: small -->

## コンポーネントから使う

<div class="cols r">
<div>

```tsx
import { useGetTodo } from '@/api/generated/todos/todos';

export function TodoDetail({ id }: { id: number }) {
  const { data, isLoading, error } = useGetTodo(id);

  if (isLoading) return <p>読み込み中…</p>;
  if (error) return <p>通信エラー</p>;  // ※右の注意を参照

  // 既定の戻り値は { data, status, headers }
  if (data?.status !== 200) return <p>取得できませんでした</p>;
  return <p>{data.data.title}</p>;  // title は string 型
}
```

</div>
<div class="card w">

### ⚠ エラーの扱いに注意
- 既定の fetch クライアントは **4xx/5xx でも例外にならず**、`status` 付きで値を返す → `error` に入るのは通信失敗などだけ
- エラーとして受けたいなら `override.fetch.forceSuccessResponse: true`
- `override.fetch.includeHttpResponseReturnType: false` で `data.data` → `data` にできる

</div>
</div>

- 自分で書くのは **画面のロジックだけ**。URL・型・キャッシュキーは書かない
- `QueryClientProvider` の設定は通常の TanStack Query と同じ。`@/` は tsconfig の paths 設定が前提
- 生成される URL は `/todos/1` のような相対パス。実 API に向けるには `output.baseUrl` か開発サーバーのプロキシを設定する

<div class="src">出典: https://orval.dev/docs/guides/fetch-client ／ https://orval.dev/docs/reference/configuration/output</div>

<!-- 2分。エラーの扱い（4xx/5xx が error に入らない）は必ず伝える。 -->

---

<!-- _class: small -->

## MSW モックでバックエンドなしに開発・テスト
<span class="tag">公式</span>

`mock: true` で **MSW のハンドラー** と **Faker のダミーデータ** が生成される

<div class="cols">
<div>

### ブラウザで動かす

```ts
// src/mocks/browser.ts
import { setupWorker } from 'msw/browser';
import { getTodosMock }
  from '@/api/generated/todos/todos.msw';

export const worker = setupWorker(...getTodosMock());

// アプリ起動時（開発時だけ）
await worker.start();
```

事前に `npx msw init public/` で Service Worker のスクリプトを配置する

</div>
<div>

### テストで使う（Node）

```ts
// src/mocks/server.ts
import { setupServer } from 'msw/node';
import { getTodosMock, getGetTodoMockHandler }
  from '@/api/generated/todos/todos.msw';
export const server = setupServer(...getTodosMock());

// テストの中：レスポンスを差し替える
server.use(getGetTodoMockHandler(
  { id: 1, title: '牛乳を買う', done: false },
));
```

</div>
</div>

- API が完成していなくても **画面を作り始められる**。モックも OpenAPI から生成されるので仕様とズレにくい
- テストでは `beforeAll` で `server.listen()`、`afterEach` で `server.resetHandlers()`、`afterAll` で `server.close()` を呼ぶ

<div class="src">出典: https://orval.dev/docs/guides/msw ／ https://mswjs.io/</div>

<!-- 1分半。 -->

---

<!-- _class: small -->

## よく使う設定・オプション
<span class="tag">公式</span>

| やりたいこと | 設定 |
|---|---|
| **axios を使いたい** | `output.httpClient: 'axios'` |
| **認証ヘッダー等を共通で付けたい** | `output.override.mutator`（自作の通信関数を差し込む） |
| **実 API の URL を付けたい** | `output.baseUrl: 'https://api.example.com'` |
| **一部のタグだけ生成したい** | `input.filters: { tags: ['todos'] }` |
| **生成後にフォーマットしたい** | `output.formatter: 'prettier'`（または `hooks.afterAllFilesWrite`） |
| **古い生成物を消してから生成** | `orval --clean` |
| **React Query v5 向けに確実に生成** | `output.override.query.version: 5`（未指定ならインストール済みの版を検出） |
| **エラーレスポンスを例外にしたい** | `output.override.fetch.forceSuccessResponse: true` |
| **レスポンスを実行時にも検証したい** | `schemas: { type: 'zod' }` ＋ `override.fetch.runtimeValidation: true`（既定は検証しない） |

<div class="src">出典: https://orval.dev/docs/reference/configuration ／ https://orval.dev/docs/reference/configuration/output ／ https://orval.dev/docs/guides/custom-client ／ https://orval.dev/docs/reference/cli</div>

<!-- 1分。表は参照用。 -->

---

<!-- _class: small -->

## ハマりどころ・Tips

<div class="cols">
<div class="card g">

### 生成物を手で編集しない
再生成で消える。修正は OpenAPI か設定で

</div>
<div class="card g">

### `client` を明示する
省略すると axios を使うコード（`axios-functions`）になる

</div>
<div class="card g">

### `operationId` と `tags` を付ける
関数名・hook 名と、`tags-split` のファイル分割単位になる

</div>
<div class="card g">

### TanStack Query を先にインストール
未インストールだと v4 向けで生成され警告が出た（実測）。`override.query.version: 5` でも指定できる

</div>
<div class="card g">

### v8 の変更点
ESM 化・Node.js 22.18 以上・既定の **httpClient** が axios → fetch

</div>
<div class="card g">

### Orval のバージョンを固定
依存の版によって出力が変わることがある。lockfile をコミットする

</div>
</div>

<span class="note">生成物をコミットするか（.gitignore するか）はチームで決める</span>

<div class="src">出典: https://orval.dev/docs/versions/v8 ／ https://orval.dev/docs/reference/configuration/output ／ 本資料作成時の実行ログ</div>

<!-- 1分。 -->

---

<!-- _class: chapter -->

# Part 3
# AI でコードを実装する時代に
# Orval をどこに組み込むか

---

<!-- _class: small -->

## AI が書けるなら、生成ツールは要らない？
<span class="tag p">提案</span>

- AI に「この API を呼ぶ hooks を書いて」と頼めば、それらしいコードは書いてくれる。ただし…
  - 仕様を **推測で補って** 書くことがある（項目名・null 許容・エラー形式など）
  - 頼むたびに **書き方が少しずつ違う** → レビューの負担が増える
  - API が変わったとき、**どこを直すべきか** 人も AI も見落としやすい

| | Orval（コード生成ツール） | AI（コーディングエージェント） |
|---|---|---|
| **性質** | 仕様・設定・Orval と依存の版が同じなら **同じ出力** | 同じ指示でも出力が揺れる |
| **得意** | 型・通信関数・hooks・モック | 画面・状態管理・UX・テスト |
| **正しさの根拠** | **型** が OpenAPI と一致（実行時の検証は別途設定） | レビュー・テストで確認 |
| **仕様変更時** | 再生成すれば追従 | 指示し直し・修正が必要 |

<div class="card">

**決まった形のコードは Orval、判断が要るコードは AI**。AI は生成された型・hooks を **使う側** に回すと、使い方を間違えたら型エラーで止まる

</div>

<!-- 1分半。 -->

---

## 組み込みの全体像
<span class="tag p">提案</span>

<div class="flow">
  <div class="n"><b>① OpenAPI</b>仕様を確定<br>（人がレビュー）</div>
  <div class="a">➜</div>
  <div class="n gen"><b>② Orval</b>型・hooks・モック<br>（AI は編集しない）</div>
  <div class="a">➜</div>
  <div class="n ai"><b>③ AI が実装</b>生成物を使って<br>画面・ロジック</div>
  <div class="a">➜</div>
  <div class="n"><b>④ 検証</b>tsc / テスト<br>MSW モック</div>
  <div class="a">➜</div>
  <div class="n"><b>⑤ CI</b>再生成漏れ・<br>型チェック</div>
</div>

| | ポイント | 内容 |
|---|---|---|
| 1 | **仕様を単一の情報源にする** | OpenAPI を正とし、変更は仕様から |
| 2 | **AI へのルールを書く** | AGENTS.md / CLAUDE.md などに明記 |
| 3 | **AI に Orval の知識を渡す** | 公式 Agent Skill・llms.txt |
| 4 | **MSW で確認ループを回す** | AI が自分で動かして確かめる |
| 5 | **CI でガードする** | `orval --outdated`・型チェック |

<!-- 1分。ここから5つのポイントを順に説明。 -->

---

## ① 仕様を単一の情報源にする

<span class="itag">公式</span> **OpenAPI のベストプラクティス**
- Design-first を強く推奨。情報は1か所に（重複させるとズレる）
- OpenAPI の定義は第一級のソースとしてバージョン管理し、CI に組み込む

<span class="itag p">提案</span> **AI 時代の運用**
- 同じ考え方を Orval の生成物にも当てはめる：フロントの「API の型を直して」は **生成物ではなく OpenAPI へ**
- **仕様の持ち主はたいていバックエンド**。仕様の変更はバックエンドと合意してから
  - フロントの AI に頼むのは「仕様変更 PR の **下書き**」まで（例：「`Todo` に `dueDate`（任意）を追加する案を書いて」）。確定は人
- Code-first のチーム：バックエンドから出力された OpenAPI を取り込み → `npx orval` を実行する流れにする
- AI は生成された型・hooks を **使って** 画面を実装する役に専念させる

<div class="src">出典: https://learn.openapis.org/best-practices.html</div>

<!-- 1分半。仕様の持ち主がバックエンドであることが多い点を強調。 -->

---

## ② AI へのルールを書いておく
<span class="tag p">提案</span>

リポジトリの AI 向け指示ファイル（`AGENTS.md`・`CLAUDE.md` など）に明記する

```markdown
## API 通信のルール
- API 仕様の正は openapi.yaml。型や fetch 処理を手書きしない
- src/api/generated/ は Orval の生成物。直接編集しない
- API を変えるとき: openapi.yaml の変更案を作る → 人のレビューとバックエンドの合意
  → npx orval → 生成物を使って実装
- 画面からのデータ取得は生成された useXxx hooks を使う
- テストの API モックは生成された *.msw.ts のハンドラーを使う
- 作業の最後に npx tsc --noEmit とテストを実行する
```

- AI が独自の fetch や型を書き始めるのを **減らす効果が期待できる**（ルールがない状態よりも迷いにくい）
- 生成物の冒頭にある `Do not edit manually.` も、AI にとって編集しないヒントになる

<!-- 1分。 -->

---

<!-- _class: small -->

## ③ Orval の知識を渡す ／ ④ MSW で確認ループ

<div class="cols">
<div>

<span class="itag">公式</span> **③ 公式の Agent Skill と LLM 向けドキュメント**

```bash
# Claude Code
/plugin marketplace add orval-labs/orval
/plugin install orval@orval

# その他のエージェント（skills.sh）
npx skills add orval-labs/orval
```

- Orval リポジトリ同梱のスキル。全クライアント・Zod・MSW・mutator / 認証・Hono などの設定ノウハウ
- `https://orval.dev/llms.txt` ／ `llms-full.txt`：ドキュメントを AI が読みやすい形で提供

</div>
<div>

<span class="itag p">提案</span> **④ AI が自分で動かして確かめる**

- バックエンドが未完成でも、**生成された MSW ハンドラー** で画面を動かせる
- テストで正常系・エラー系・空データを作り分け、AI に検証させる

```ts
server.use(
  getGetTodoMockHandler({ id: 1, title: '', done: true }),
);
```

- モックも OpenAPI から生成されるので、AI が独自に作ったモックで仕様とズレるのを防げる

</div>
</div>

<span class="itag p">提案</span> `orval.config.ts` の設定変更は AI に任せやすい作業。ただし生成結果の差分は人が確認する

<div class="src">出典: https://github.com/orval-labs/orval/tree/master/skills ／ https://orval.dev/llms.txt ／ https://orval.dev/docs/guides/msw</div>

<!-- 1分半。 -->

---

<!-- _class: small -->

## ⑤ CI でガードする
<span class="tag p">提案</span><span class="tag p2">公式</span>

```yaml
# 例：GitHub Actions の一部
- run: npm ci
- run: npx orval --outdated --fail-on-warnings  # 再生成漏れ・手編集を検出
- run: npx tsc --noEmit                          # 型の整合性チェック
- run: npm test
```

### 公式オプション
- `orval --outdated`：生成すると変わるファイルを **書き込まずに一覧表示**、差分があれば exit 1（仕様や設定の変更後の再生成漏れも、生成物の手編集も検出）
- `--fail-on-warnings`：生成時の警告（React Query の版を検出できない等）でも失敗させる
- 注意：`hooks.afterAllFilesWrite` や biome / oxfmt のフォーマッタを使う設定では `--outdated` が使えない → フォーマットは `output.formatter: 'prettier'` にする

### この CI で止まるもの
- 人でも AI でも、**生成物を直接いじった変更**
- OpenAPI が変わったのに、フロントのコードが追従していない変更（**型エラー**）

<div class="src">出典: https://orval.dev/docs/reference/cli ／ https://learn.openapis.org/best-practices.html</div>

<!-- 1分。 -->

---

<!-- _class: small -->

## 逆方向の活用：API を AI のツールにする
<span class="tag">公式</span>

`client: 'mcp'` で OpenAPI から **MCP サーバー** を生成できる

<div class="cols">
<div>

```ts
output: {
  mode: 'single',      // mcp は single モードのみ
  client: 'mcp',
  baseUrl: 'https://petstore3.swagger.io/api/v3',
  target: 'src/handlers.ts',
  schemas: 'src/http-schemas',
}
```

</div>
<div>

- 必要なもの：`@modelcontextprotocol/server` 2.x、`zod` 4.2 以上（SDK は Node.js 20 以上）
- 生成物：`server.ts`（MCP ツールの定義）、`handlers.ts`、`http-client.ts` など
- Docker イメージにして、Claude や Cline などの AI エージェントから呼び出す

</div>
</div>

<span class="itag p">提案</span>

- 社内 API を、**AI エージェントから呼べる道具** にできる（例：開発中に AI が検証環境の API でデータを確認）
- ⚠ **更新系の API（POST / DELETE など）も AI から呼べるようになる**。検証環境・最小権限のトークンで使い、本番には向けない

<div class="src">出典: https://orval.dev/docs/guides/mcp</div>

<!-- 1分。更新系 API の権限に注意。 -->

---

## 限界と注意点
<span class="tag p">提案</span>

| 注意点 | 内容 |
|---|---|
| **型は守れるが、実行時は別** | 生成される型は仕様どおりでも、実際のレスポンスの検証は既定でオフ（`runtimeValidation` で有効化） |
| **エラー時の型** | 既定の fetch クライアントは 4xx/5xx でも例外にならない。`status` での分岐か `forceSuccessResponse` を |
| **仕様の持ち主** | フロント側だけで OpenAPI を書き換えると、バックエンドとの単一の情報源が壊れる |
| **出力の再現性** | Orval や TanStack Query などの版が違うと出力が変わる。バージョン固定と lockfile のコミット |
| **AI の出力はレビュー前提** | ルール・スキル・CI は失敗を減らす仕組みで、保証ではない |

<div class="src">出典: https://orval.dev/docs/reference/configuration/output（runtimeValidation・forceSuccessResponse・override.query.version）</div>

<!-- 1分。 -->

---

## まとめ

<div class="cols three">
<div class="card">

### OpenAPI
フロントとバックの約束事を機械可読で書いた標準。Design-first で、情報を1か所に

</div>
<div class="card">

### Orval
OpenAPI から型・通信関数・hooks・MSW モックを生成。仕様変更は再生成で追従

</div>
<div class="card y">

### AI 時代の組み込み方
決まった形のコードは Orval、判断が要るコードは AI。AI には生成物を「使わせ」、ルール・公式スキル・MSW・CI で検証のレールを敷く

</div>
</div>

### 次の一歩
- https://orval.dev/playground でブラウザから試す、または手元で `npx orval` を実行してみる
- 自分のチームの API に OpenAPI の定義があるか、誰が管理しているかを確認してみる

<!-- 1分。Appendix は時間があれば紹介、なければ配布資料として案内。 -->

---

<!-- _class: chapter -->

# Appendix
# 類似ツールの紹介

---

## OpenAPI → TypeScript 生成ツールの比較

| ツール | 生成するもの | 特徴 |
|---|---|---|
| **Orval** | 型・クライアント・各種 Query hooks・MSW・Zod・Hono・MCP | 設定ファイル1つで一式。フロント向け機能が充実 |
| **Hey API**（`@hey-api/openapi-ts`） | SDK・型・スキーマ＋多数のプラグイン | プラグイン方式。HTTP クライアント・検証ライブラリの選択肢が広い |
| **Kubb** | 型・クライアント・Query hooks・Zod・MSW・Faker・MCP など | プラグイン方式（公式16個）。独自プラグインも作れる |
| **openapi-typescript** ＋ **openapi-fetch** | 型のみ（実行時コードなし）＋ 軽量 fetch クライアント | 生成物が小さい。型だけ欲しい場合に |
| **OpenAPI Generator** | 50以上のクライアントジェネレーター・40以上のサーバースタブ・ドキュメント | 多言語対応の老舗。Java 製（npm ラッパーあり） |

<div class="src">出典: https://orval.dev ／ https://heyapi.dev ／ https://kubb.dev ／ https://openapi-ts.dev ／ https://openapi-generator.tech</div>

---

<!-- _class: small -->

## 各ツールのポイント
<span class="tag">公式</span>

<div class="cols">
<div class="card g">

### Hey API（@hey-api/openapi-ts）
- プラグインで出力を選ぶ。HTTP：Fetch / Axios / Angular / Ky / Next.js / Nuxt など
- Zod・Valibot、TanStack Query・SWR・Pinia Colada、MSW・Faker など
- `npx @hey-api/openapi-ts -i <仕様> -o src/client`
- 公式に「initial development」とあり、**バージョン固定**（`-E`）を推奨

</div>
<div class="card g">

### Kubb
- OpenAPI 2.0 / 3.0 / 3.1 / **3.2** に対応（MIT）
- 仕様を共通の AST に変換し、各プラグインが1種類ずつ生成
- TS 型、fetch / Axios / Ky、TanStack Query・SWR、Zod・Valibot、MSW・Faker、MCP など
- `npx kubb init` で設定ファイルを作成。独自プラグインも書ける

</div>
<div class="card g">

### openapi-typescript ＋ openapi-fetch
- OpenAPI 3.0 / 3.1 から **型だけ** を生成（実行時コードなし）
- openapi-fetch：生成した `paths` 型を使う **約6kB** の型安全 fetch
- React Query 連携の `openapi-react-query` もある
- 公式サイトに **「maintenance mode（保守モード）」** の表示あり

</div>
<div class="card g">

### OpenAPI Generator
- OpenAPI 2.0 / 3.x からクライアント・サーバー・ドキュメントを生成
- クライアント50種類以上・サーバースタブ40種類以上（Java・Kotlin・Go・PHP など）
- Mustache テンプレートで出力をカスタマイズ
- 本体は Java 製。npm パッケージは .jar のラッパー、Docker でも実行可

</div>
</div>

<div class="src">出典: https://heyapi.dev/openapi-ts/get-started ／ https://kubb.dev/ ／ https://openapi-ts.dev/introduction ／ https://openapi-ts.dev/openapi-fetch/ ／ https://openapi-generator.tech/</div>

---

## 選び方の目安
<span class="tag p">提案</span>

| こんなとき | 候補 |
|---|---|
| React / Vue で、hooks・モックまで **設定1つで一式** 欲しい | **Orval** |
| HTTP クライアントや検証ライブラリを **細かく選びたい** | Hey API（バージョン固定前提） |
| 社内規約に合わせて **生成ロジック自体をカスタマイズ** したい | Kubb |
| **型だけ** 欲しい・生成コードを最小にしたい | openapi-typescript（保守モードに注意） |
| **多言語**（バックエンド・モバイル含む）で共通化したい | OpenAPI Generator |

- どれを選んでも **「OpenAPI を正にする」考え方は共通**
- 導入前に Playground や小さなサンプルで **生成物を実際に見て比較** するのがおすすめ

---

## 参考資料（公式）

### OpenAPI
- OpenAPI Specification：https://spec.openapis.org/oas/latest.html
- Learn OpenAPI（入門・ベストプラクティス）：https://learn.openapis.org/
- OpenAPI Initiative FAQ：https://www.openapis.org/faq

### Orval
- 公式ドキュメント：https://orval.dev/docs　Playground：https://orval.dev/playground
- GitHub：https://github.com/orval-labs/orval（Agent Skill は `skills/` ディレクトリ）
- LLM 向けドキュメント：https://orval.dev/llms.txt

### 類似ツール
- Hey API：https://heyapi.dev　Kubb：https://kubb.dev
- openapi-typescript：https://openapi-ts.dev　OpenAPI Generator：https://openapi-generator.tech
