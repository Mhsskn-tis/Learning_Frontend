---
marp: true
theme: default
paginate: true
size: 16:9
footer: 'フロントエンド勉強会｜OpenAPIからの自動生成 - Orvalの利用'
style: |
  section {
    font-family: 'Meiryo', 'Noto Sans CJK JP', 'Hiragino Sans', sans-serif;
    font-size: 26px;
    line-height: 1.55;
    padding: 48px 64px 64px;
    color: #1f2937;
    background: #ffffff;
    place-content: start stretch !important;
  }
  footer { font-size: 13px; color: #9ca3af; left: 64px; bottom: 18px; }
  section::after { font-size: 14px; color: #9ca3af; }
  h1 { font-size: 48px; color: #2e1065; }
  h2 { font-size: 36px; color: #2e1065; margin: 0 0 0.5em; }
  h3 { font-size: 26px; color: #6d28d9; margin: 0.4em 0 0.15em; }
  strong { color: #6d28d9; }
  ul, ol { margin: 0.15em 0; padding-left: 1.2em; }
  li { margin: 0.2em 0; }
  code { font-family: Consolas, 'Liberation Mono', monospace; font-size: 0.88em; background: transparent; color: #be185d; }
  pre { font-size: 19px; line-height: 1.45; border-radius: 10px; background: #f1f5f9 !important; border: 1px solid #e2e8f0; margin: 0.35em 0; padding: 14px 18px; }
  pre code { color: #1f2937; }
  table { font-size: 21px; border-collapse: collapse; width: 100%; display: table; }
  th { background: #ede9fe; color: #2e1065; text-align: left; }
  th, td { padding: 6px 12px; border: 1px solid #e5e7eb; }
  .src { position: absolute; bottom: 40px; left: 64px; right: 110px; font-size: 13px; color: #6b7280; }
  .tag { position: absolute; top: 52px; right: 64px; font-size: 16px; font-weight: bold; padding: 3px 16px; border-radius: 999px; background: #ede9fe; color: #6d28d9; }
  .tag.p { background: #fef3c7; color: #b45309; }
  .tag.p2 { right: 158px; }
  .itag { display: inline-block; font-size: 16px; font-weight: bold; padding: 1px 12px; border-radius: 999px; background: #ede9fe; color: #6d28d9; margin-right: 8px; vertical-align: middle; }
  .itag.p { background: #fef3c7; color: #b45309; }
  .cols { display: grid; grid-template-columns: minmax(0,1fr) minmax(0,1fr); gap: 28px; }
  .card { background: #f5f3ff; border-radius: 12px; padding: 14px 22px; margin: 0.3em 0; }
  .card.g { background: #f1f5f9; }
  .card.w { background: #fef3c7; }
  .card.y { background: #fffbeb; }
  .card h3 { margin-top: 0; }
  .card code { word-break: break-all; }
  .big { font-size: 30px; }
  .note { font-size: 20px; color: #4b5563; }
  .talk { background: #f8fafc; border: 1px solid #e2e8f0; border-radius: 12px; padding: 14px 24px; font-size: 25px; line-height: 1.8; margin-bottom: 0.5em; }
  .talk b { display: inline-block; width: 5.5em; }
  .flow { display: flex; align-items: stretch; gap: 12px; margin: 10px 0 18px; }
  .flow .n { flex: 1; border: 2px solid #6d28d9; border-radius: 12px; padding: 12px 8px; text-align: center; background: #faf5ff; font-size: 19px; display: flex; flex-direction: column; justify-content: center; line-height: 1.4; }
  .flow .n b { color: #6d28d9; font-size: 22px; }
  .flow .n.gen { border-color: #047857; background: #ecfdf5; } .flow .n.gen b { color: #047857; }
  .flow .n.ai { border-color: #b45309; background: #fffbeb; } .flow .n.ai b { color: #b45309; }
  .flow .a { align-self: center; color: #a78bfa; font-size: 30px; }
  section.appx { font-size: 22px; }
  section.appx table { font-size: 18px; }
  section.appx pre { font-size: 16px; }
  section.lead { background: #2e1065; color: #ede9fe; place-content: safe center center !important; }
  section.lead h1 { color: #fff; font-size: 56px; margin-bottom: 0.1em; }
  section.lead h2 { color: #fff; }
  section.lead footer, section.lead::after { display: none; }
  section.chapter { background: #f5f3ff; place-content: safe center center !important; }
  section.chapter h1 { font-size: 50px; color: #2e1065; line-height: 1.3; margin: 0; }
  section.chapter p { font-size: 26px; color: #4b5563; }
  section.chapter footer { display: none; }
---

<!-- _class: lead -->
<!-- _paginate: false -->

# OpenAPIからの自動生成
## 〜 Orval の利用 〜

社内フロントエンド勉強会
対象：入社2年目以上（フロントエンド開発経験は少なめでOK）
<span style="font-size:20px">情報は2026年12月時点（Orval v8.51.0 で動作確認）</span>

<!-- 本編は約30分。1枚あたり30〜50秒のテンポで進める。Appendix は配布資料として案内する。 -->

---

## 今日のゴール

- **OpenAPI** が「フロントとバックの約束事を、機械が読める形で書いたもの」だと説明できる
- **Orval** で OpenAPI から型・通信関数・hooks・モックを生成する流れがわかる
- **AI にコードを書かせる開発** の中で、Orval をどこに置くと効くかを考えられる

---

## アジェンダとスライドの見方

1. OpenAPI とは（約7分）
2. Orval とは（約12分）
3. AI でコードを実装する時代に、Orval をどこに組み込むか（約10分）
4. Appendix：よく使う設定・類似ツールの紹介（配布資料）

### スライド右上のラベル
<span class="itag">公式</span> 公式ドキュメント・仕様書・公式リポジトリに書かれていること
<span class="itag p">提案</span> 公式情報をもとに、本資料が「こう使うとよい」と提案していること

<span class="note">各スライド下部に出典 URL を記載しています</span>

---

<!-- _class: chapter -->

# Part 1
# OpenAPI とは

API の仕様を「機械が読める形」で書く標準

---

## よくある会話

<div class="talk">

<b>バック：</b>「`/todos/{id}` の API できました！」
<b>フロント：</b>「レスポンスの型はどうなってますか？」
<b>バック：</b>「前に Slack に貼ったやつを見てください」
<b>フロント：</b>（3か月前の投稿…項目名が変わってる…）

</div>

- 仕様が **人の頭の中や Slack** にしかないと、認識のズレは必ず起きる
- ズレに気づくのは、たいてい **画面を動かしてから**

---

## 手書きの型は「願望」でしかない

```ts
// 手書きの型と fetch
type Todo = { id: number; title: string; isDone: boolean }; // ← 本当は done ?

const res = await fetch(`/api/todos/${id}`);
const todo: Todo = await res.json(); // 型は「そうであってほしい」という願望
```

- バックエンドの項目名・型が変わっても **フロントのコンパイルは通ってしまう**
- 実行して初めて `undefined` に気づく

<div class="card">

約束事を、人ではなく **機械が読める形** で1か所にまとめたい　→　それが **OpenAPI**

</div>

---

## OpenAPI とは
<span class="tag">公式</span>

- **HTTP API を記述するための標準仕様**（OpenAPI Specification / OAS）
- 仕様に沿って書いたファイルを **OpenAPI Description（OAD）** と呼ぶ
- YAML / JSON のテキストなので、人も読めるし **ツールも読める**
- ベンダー中立：Linux Foundation 配下の **OpenAPI Initiative（OAI）** が策定

### 歴史をひとことで
- 元は **Swagger 2.0**。2015年に SmartBear が寄贈し、同年11月に OAI が発足
- 2016年に **OpenAPI Specification** として独立したプロジェクトになった

<div class="src">出典: https://learn.openapis.org/ ／ https://www.openapis.org/faq</div>

---

## 最小の OpenAPI を読んでみる
<span class="tag">公式</span>

<div class="cols">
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
```

</div>
<div>

```yaml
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

- `paths`：URL × HTTP メソッド
- `operationId`：**生成される関数名の元**
- `tags`：**生成ファイルの分割単位**
- `$ref`：別の場所の定義を参照

</div>
</div>

<div class="src">出典: https://spec.openapis.org/oas/latest.html</div>

---

## OpenAPI があると何ができる？
<span class="tag">公式</span>

1つの定義から、いろいろなものを作れる

| 用途 | 内容 |
|---|---|
| ドキュメント生成 | 定義から読みやすい API ドキュメントを生成 |
| **コード生成** | クライアント・サーバーのコードを生成（**今日の主役**） |
| モックサーバー | 実装前にサンプルレスポンスでテスト |
| バリデーション / Lint | 定義の正しさ・社内ルール準拠をチェック |
| データ検証 | 実際のリクエスト / レスポンスが定義どおりか確認 |
| セキュリティ分析 | 設計段階で脆弱性の可能性を見つける |

<div class="src">出典: https://learn.openapis.org/</div>

---

## バージョンの流れ
<span class="tag">公式</span>

| 版 | 時期 | ポイント |
|---|---|---|
| Swagger 2.0 | 〜2015 | OpenAPI の前身（Orval も読み込める） |
| OpenAPI 3.0 | 2017 | 構造を大きく整理（`components` など） |
| OpenAPI 3.1 | 2021 | JSON Schema 2020-12 と整合 |
| **OpenAPI 3.2** | **2025年9月** | 階層タグ・ストリーミング等を追加（2026年9月にパッチ版 3.2.1） |

- 3.1 → 3.2 は **破壊的変更なし**。バージョン番号を書き換えるだけで既存の定義が有効
- ツール側の対応は個別に確認。Orval 公式の記載は「OpenAPI v3 / Swagger v2」

<div class="src">出典: https://spec.openapis.org/oas/ ／ https://github.com/OAI/OpenAPI-Specification/releases/tag/3.2.0 ／ https://learn.openapis.org/upgrading/v3.1-to-v3.2</div>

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
- どちらでも **情報を1か所にする**（重複させると片方だけ更新されてズレる）
- OpenAPI の定義は **ソースコードと同じくバージョン管理し、CI に組み込む**

<div class="src">出典: https://learn.openapis.org/best-practices.html</div>

---

<!-- _class: chapter -->

# Part 2
# Orval とは

OpenAPI から TypeScript のコードを自動生成するツール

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

<span class="note">ブラウザで試せる Playground：https://orval.dev/playground</span>

<div class="src">出典: https://orval.dev/docs ／ https://github.com/orval-labs/orval</div>

---

## この先に出てくる用語

| 用語 | ひとことで |
|---|---|
| **hooks** | React のコンポーネントからデータ取得などを使うための関数（`useXxx`） |
| **TanStack Query** | サーバーのデータ取得とキャッシュを管理するライブラリ（旧称 React Query） |
| **queryKey** | TanStack Query がキャッシュを見分けるためのキー |
| **MSW** | API リクエストを横取りして、偽のレスポンスを返すライブラリ |
| **Faker** | それらしいダミーデータを作るライブラリ |
| **Zod** | 実行時に値の形（型）をチェックするライブラリ |
| **MCP** | AI エージェントが外部のツールや API を呼ぶための共通の仕組み |

---

## Orval が作るもの
<span class="tag">公式</span>

<div class="flow">
  <div class="n"><b>openapi.yaml</b>約束事（仕様）</div>
  <div class="a">➜</div>
  <div class="n"><b>npx orval</b>orval.config.ts<br>を読んで生成</div>
  <div class="a">➜</div>
  <div class="n gen"><b>生成物</b>型・通信関数・hooks<br>MSW モック・ダミーデータ<br>Zod スキーマ など</div>
</div>

- 1つの定義から、画面実装に必要な部品が **まとめて** 出てくる
- 仕様が変わったら **再生成するだけ**
- 型が変われば **コンパイルエラーで気づける**

<div class="src">出典: https://orval.dev/docs</div>

---

## 対応クライアント
<span class="tag">公式</span>

`client` で生成するコードの種類を選ぶ

| 分類 | `client` に指定できる値 |
|---|---|
| **データ取得（hooks）** | `react-query` `vue-query` `svelte-query` `solid-query` `angular-query` `swr` `pinia-colada` |
| **HTTP クライアント** | `fetch` `axios` `axios-functions` `angular` |
| **フレームワーク** | `solid-start` `hono`（サーバー側） |
| **スキーマ** | `zod` `valibot` `effect` |
| **AI 連携** | `mcp`（MCP サーバーを生成。Part 3 で紹介） |

<div class="src">出典: https://orval.dev/docs/guides/basics ／ https://orval.dev/docs/reference/configuration/output</div>

---

## 注意：`client` は明示する
<span class="tag">公式</span>

| 設定 | 既定値 | 意味 |
|---|---|---|
| `httpClient` | **`fetch`** | React Query などが使う通信の実装（axios にも変えられる） |
| `client` | **`axios-functions`** | 生成するコードの種類。省略すると **axios を使う関数** が出る |

- 例：`client: 'react-query'` ＋ `httpClient: 'fetch'`（既定）＝ Fetch API で動く React Query の hooks
- `client` を書き忘れると、axios のインストールが必要なコードになる

<div class="card w">

→ **`client` は必ず明示する** のがおすすめ

</div>

<div class="src">出典: https://orval.dev/docs/reference/configuration/output ／ https://orval.dev/docs/versions/v8</div>

---

## 導入は3ステップ
<span class="tag">公式</span>

**① インストール**（開発用の依存として）
```bash
npm install orval -D
```

**② 設定ファイル `orval.config.ts` をプロジェクト直下に作る**（次のスライド）

**③ 実行**
```bash
npx orval            # 設定ファイルを自動で探して生成
npx orval --watch    # 仕様の変更を監視して再生成
```

- v8 は **Node.js 22.18 以上** が必要（古い Node なら公式 Docker イメージも可）

<div class="src">出典: https://orval.dev/docs/installation ／ https://orval.dev/docs/quick-start</div>

---

## 設定ファイルの例
<span class="tag">公式</span>

```ts
// orval.config.ts
import { defineConfig } from 'orval';

export default defineConfig({
  todo: {
    input: { target: './openapi.yaml' },       // 読み込む仕様
    output: {
      mode: 'tags-split',                      // タグごとに分割
      target: './src/api/generated',           // 生成先
      schemas: './src/api/generated/model',    // 型の生成先
      client: 'react-query',                   // hooks を生成
      mock: true,                              // MSW モックも生成
    },
  },
});
```

`mode`：`single`（1ファイル・既定）／`split`／`tags`／`tags-split` など

<div class="src">出典: https://orval.dev/docs/guides/react-query ／ https://orval.dev/docs/reference/configuration/output</div>

---

## 実行すると…（実際の出力）

```text
$ npx orval
🍻 orval v8.51.0 - A swagger client generator for typescript
todo - 🎉 Todo API - Your OpenAPI spec has been converted into ready to use orval!

src/api/generated/
├── index.ts
├── model/
│   ├── index.ts
│   └── todo.ts           ← 型
└── todos/                ← OpenAPI の tag 単位
    ├── todos.ts          ← 通信関数 + hooks
    ├── todos.msw.ts      ← MSW ハンドラー
    └── todos.faker.ts    ← ダミーデータ生成
```

<span class="note">前のスライドの設定と Todo API の定義で、本資料作成時に実際に生成した結果</span>

---

## 生成コード ① 型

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

- OpenAPI で `required` に書いた項目は必須、それ以外は `?`（任意）になる
- 先頭に **「Do not edit manually.」** → 生成物は **手で直さない**
  直したいときは **OpenAPI か設定を直して再生成**

---

## 生成コード ② 通信関数と hooks（抜粋）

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

- `operationId: getTodo` → 関数 `getTodo`、hook `useGetTodo`
- TanStack Query の **queryKey も自動生成**
- `todoId` は OpenAPI で `integer` → `number` **型が強制される**

---

## コンポーネントから使う

```tsx
import { useGetTodo } from '@/api/generated/todos/todos';

export function TodoDetail({ id }: { id: number }) {
  const { data, isLoading, error } = useGetTodo(id);

  if (isLoading) return <p>読み込み中…</p>;
  if (error) return <p>通信エラー</p>;
  if (data?.status !== 200) return <p>取得できませんでした</p>;
  return <p>{data.data.title}</p>;   // title は string 型
}
```

- 自分で書くのは **画面のロジックだけ**。URL・型・キャッシュキーは書かない
- `QueryClientProvider` の設定は通常の TanStack Query と同じ
- `@/` は tsconfig の paths 設定が前提

<!-- このコードは Orval v8.51.0 の生成物に対して型チェック済み -->

---

## ⚠ エラーの扱いに注意
<span class="tag">公式</span>

<div class="card w big">

既定の fetch クライアントは **404 や 500 でも例外にならない**

</div>

- 戻り値は `{ data, status, headers }`。HTTP エラーも **`status` 付きで普通に返る**
- `error` に入るのは、通信失敗などだけ → **`status` で分岐する**（前のスライドのコード）
- エラーを例外として扱いたい：`override.fetch.forceSuccessResponse: true`
- `data.data` を `data` にしたい：`override.fetch.includeHttpResponseReturnType: false`

<div class="src">出典: https://orval.dev/docs/guides/fetch-client ／ https://orval.dev/docs/reference/configuration/output</div>

---

## MSW モック ① ブラウザで動かす
<span class="tag">公式</span>

`mock: true` で **MSW のハンドラー** と **ダミーデータ** が生成される

```ts
// src/mocks/browser.ts
import { setupWorker } from 'msw/browser';
import { getTodosMock } from '@/api/generated/todos/todos.msw';

export const worker = setupWorker(...getTodosMock());

// アプリ起動時（開発時だけ）
await worker.start();
```

- 事前に `npx msw init public/` で Service Worker のスクリプトを置く
- バックエンドが未完成でも **画面を作り始められる**

<div class="src">出典: https://orval.dev/docs/guides/msw ／ https://mswjs.io/</div>

---

## MSW モック ② テストで使う
<span class="tag">公式</span>

```ts
// src/mocks/server.ts
import { setupServer } from 'msw/node';
import { getTodosMock, getGetTodoMockHandler }
  from '@/api/generated/todos/todos.msw';

export const server = setupServer(...getTodosMock());

// テストの中：このテストだけレスポンスを差し替える
server.use(
  getGetTodoMockHandler({ id: 1, title: '牛乳を買う', done: false }),
);
```

- `beforeAll` で `server.listen()`、`afterEach` で `server.resetHandlers()`、`afterAll` で `server.close()`
- モックも OpenAPI から生成されるので **仕様とズレにくい**

<div class="src">出典: https://orval.dev/docs/guides/msw</div>

---

## Orval を使う前と後
<span class="tag p">提案</span>

| 観点 | 手書き | Orval 導入後 |
|---|---|---|
| API の追加 | 型＋通信関数＋hooks を毎回手書き | 仕様を更新して `npx orval` |
| 仕様変更への追従 | 手で型を直す（漏れやすい） | 再生成で追従。ズレは **型エラーで検出** |
| 型の正しさ | 書き手次第 | 仕様から生成（実行時の検証は設定で任意） |
| 書き方の統一 | 人によってバラつく | 生成物は毎回同じ形 |
| モック | 別途手書き | MSW ハンドラー・ダミーデータも生成 |

---

## 業務ロジックは「ラッパー」に書く
<span class="tag p">提案</span>

```ts
// src/hooks/useTodoTitle.ts（手書き）
import { useGetTodo } from '@/api/generated/todos/todos';   // 生成物は触らない

export const useTodoTitle = (id: number) => {
  const query = useGetTodo(id);
  const title = query.data?.status === 200 ? query.data.data.title : undefined;
  return { ...query, title };
};
```

- 生成物（`src/api/generated/`）は **再生成で上書きされる** → 手で編集しない
- 加工・絞り込みなどの業務ロジックは、**別ファイルのラッパー** に書く

<!-- このコードは Orval v8.51.0 の生成物に対して型チェック済み -->

---

## ハマりどころ

- **`client` を明示する**：省略すると axios を使うコードになる
- **`operationId` と `tags` を付ける**：関数名・hook 名とファイル分割の単位になる
- **TanStack Query を先にインストール**：未インストールだと v4 向けで生成され、警告が出た（実測）。`override.query.version: 5` でも指定できる
- **v8 の変更点**：ESM 化・Node.js 22.18 以上・既定の **httpClient** が axios → fetch
- **Orval のバージョンを固定**：依存の版で出力が変わることがある。lockfile をコミット
- 生成物をコミットするか（.gitignore するか）は **チームで決める**

<div class="src">出典: https://orval.dev/docs/versions/v8 ／ https://orval.dev/docs/reference/configuration/output ／ 本資料作成時の実行ログ</div>

---

<!-- _class: chapter -->

# Part 3
# AI でコードを実装する時代に
# Orval をどこに組み込むか

---

## AI が書けるなら、生成ツールは要らない？
<span class="tag p">提案</span>

AI に「この API を呼ぶ hooks を書いて」と頼めば、それらしいコードは書いてくれる。
ただし…

- 仕様を **推測で補って** 書くことがある（項目名・null 許容・エラー形式など）
- 頼むたびに **書き方が少しずつ違う** → レビューの負担が増える
- API が変わったとき、**どこを直すべきか** 人も AI も見落としやすい

---

## 役割分担：Orval と AI
<span class="tag p">提案</span>

| | Orval（コード生成ツール） | AI（コーディングエージェント） |
|---|---|---|
| **性質** | 仕様・設定・版が同じなら **同じ出力** | 同じ指示でも出力が揺れる |
| **得意** | 型・通信関数・hooks・モック | 画面・状態管理・UX・テスト |
| **正しさの根拠** | **型** が OpenAPI と一致 | レビュー・テストで確認 |
| **仕様変更時** | 再生成すれば追従 | 指示し直し・修正が必要 |

<div class="card">

**決まった形のコードは Orval、判断が要るコードは AI**
AI は生成された型・hooks を **使う側** に回すと、間違えたら型エラーで止まる

</div>

---

## AI への頼み方が変わる
<span class="tag p">提案</span>

<div class="card g">

### ✕ 曖昧な頼み方
「Todo の詳細を API から取ってきて表示するコンポーネントを作って」
→ AI が URL や型を **推測** して書く

</div>

<div class="card">

### ○ 生成物を指定した頼み方
「`src/api/generated/todos/todos.ts` の `useGetTodo` を使って Todo の詳細を表示して。`status` が 200 以外ならエラー表示。テストは `todos.msw.ts` のハンドラーを使って」
→ AI は **既にある型・hooks・モックの上** に書く

</div>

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

1. **仕様を単一の情報源にする**
2. **AI へのルールを書く**
3. **AI に Orval の知識を渡す**
4. **MSW で確認ループを回す**
5. **CI でガードする**

---

## ① 仕様を単一の情報源にする

<span class="itag">公式</span> OpenAPI のベストプラクティス：情報は1か所に。定義はバージョン管理し、CI に組み込む

<span class="itag p">提案</span> AI 時代の運用
- 「API の型を直して」は **生成物ではなく OpenAPI へ**
- **仕様の持ち主はたいていバックエンド**。変更はバックエンドと合意してから
  - フロントの AI に頼むのは「仕様変更 PR の **下書き**」まで。確定は人
- Code-first のチーム：バックエンドが出力した OpenAPI を取り込み → `npx orval`
- AI は生成された型・hooks を **使って** 画面を実装する役に専念させる

<div class="src">出典: https://learn.openapis.org/best-practices.html</div>

---

## ② AI へのルールを書いておく
<span class="tag p">提案</span>

リポジトリの AI 向け指示ファイル（`AGENTS.md`・`CLAUDE.md` など）に明記する

```markdown
## API 通信のルール
- API 仕様の正は openapi.yaml。型や fetch 処理を手書きしない
- src/api/generated/ は Orval の生成物。直接編集しない
- API を変えるとき: openapi.yaml の変更案 → 人のレビューとバックエンドの合意
  → npx orval → 生成物を使って実装
- 画面のデータ取得は生成された useXxx hooks を使う
- テストの API モックは生成された *.msw.ts を使う
- 作業の最後に npx tsc --noEmit とテストを実行する
```

AI が独自の fetch や型を書き始めるのを **減らす効果が期待できる**

---

## ③ AI に Orval の知識を渡す
<span class="tag">公式</span>

**公式の Agent Skill**（Orval リポジトリに同梱）

```bash
# Claude Code
/plugin marketplace add orval-labs/orval
/plugin install orval@orval

# その他のエージェント（skills.sh）
npx skills add orval-labs/orval
```

- 全クライアント・Zod・MSW・認証（mutator）・Hono などの設定ノウハウを含む
- **LLM 向けドキュメント**：`https://orval.dev/llms.txt` ／ `llms-full.txt`

<div class="src">出典: https://github.com/orval-labs/orval/tree/master/skills ／ https://orval.dev/llms.txt</div>

---

## ④ MSW で確認ループを回す
<span class="tag p">提案</span>

AI は **自分で動かして確かめられる** と、手戻りが減る

- バックエンドが未完成でも、**生成された MSW ハンドラー** で画面を動かせる
- 正常系・エラー系・空データをテストで作り分け、AI に検証させる

```ts
server.use(
  getGetTodoMockHandler({ id: 1, title: '', done: true }),
);
```

- モックも OpenAPI から生成 → AI が独自に作ったモックで **仕様とズレない**

<div class="src">出典（MSW 生成機能）: https://orval.dev/docs/guides/msw</div>

---

## ⑤ CI でガードする
<span class="tag p">提案</span><span class="tag p2">公式</span>

```yaml
# 例：GitHub Actions の一部
- run: npm ci
- run: npx orval --outdated --fail-on-warnings   # 再生成漏れ・手編集を検出
- run: npx tsc --noEmit                           # 型の整合性チェック
- run: npm test
```

- `--outdated`（公式）：**書き込まずに** 差分を確認し、あれば exit 1
- 人でも AI でも、**生成物を直接いじった変更** は止まる
- 仕様の変更にフロントが追従していなければ **型エラーで止まる**
- 注意：`hooks.afterAllFilesWrite` 等を使う設定では `--outdated` が使えない → `output.formatter` を使う

<div class="src">出典: https://orval.dev/docs/reference/cli</div>

---

## 逆方向の活用：API を AI のツールにする
<span class="tag">公式</span>

`client: 'mcp'` で OpenAPI から **MCP サーバー** を生成できる

```ts
output: {
  mode: 'single',      // mcp は single モードのみ
  client: 'mcp',
  baseUrl: 'https://petstore3.swagger.io/api/v3',
  target: 'src/handlers.ts',
  schemas: 'src/http-schemas',
}
```

- 必要なもの：`@modelcontextprotocol/server` 2.x、`zod` 4.2 以上
- <span class="itag p">提案</span> 社内 API を AI エージェントから呼べる道具にできる
- ⚠ **更新系の API（POST / DELETE など）も AI から呼べる** → 検証環境・最小権限で使う

<div class="src">出典: https://orval.dev/docs/guides/mcp</div>

---

## 限界と注意点
<span class="tag p">提案</span>

| 注意点 | 内容 |
|---|---|
| **型と実行時は別** | 実際のレスポンスの検証は既定でオフ（`runtimeValidation` で有効化） |
| **エラー時の扱い** | 404 / 500 でも例外にならない。`status` で分岐を |
| **仕様の持ち主** | フロントだけで OpenAPI を書き換えると、単一の情報源が壊れる |
| **出力の再現性** | Orval や TanStack Query の版で出力が変わる。版を固定する |
| **AI の出力** | ルール・スキル・CI は失敗を減らす仕組みで、保証ではない |

<div class="src">出典: https://orval.dev/docs/reference/configuration/output</div>

---

## まとめ

<div class="card">

**OpenAPI**：フロントとバックの約束事を、機械が読める形で書いた標準

</div>

<div class="card">

**Orval**：OpenAPI から型・通信関数・hooks・モックを生成。仕様変更は再生成で追従

</div>

<div class="card y">

**AI 時代**：決まった形は Orval、判断は AI。AI には生成物を **使わせ**、ルール・公式スキル・MSW・CI で検証のレールを敷く

</div>

### 次の一歩
- https://orval.dev/playground で試す、または手元で `npx orval` を実行してみる
- 自分のチームの API に OpenAPI があるか、誰が管理しているかを確認してみる

---

<!-- _class: chapter -->

# Appendix

よく使う設定・類似ツールの紹介（配布資料）

---

<!-- _class: appx -->

## よく使う設定・オプション
<span class="tag">公式</span>

| やりたいこと | 設定 |
|---|---|
| **axios を使いたい** | `output.httpClient: 'axios'` |
| **認証ヘッダー等を共通で付けたい** | `output.override.mutator`（自作の通信関数を差し込む） |
| **実 API の URL を付けたい** | `output.baseUrl: 'https://api.example.com'` |
| **一部のタグだけ生成したい** | `input.filters: { tags: ['todos'] }` |
| **生成後にフォーマットしたい** | `output.formatter: 'prettier'` |
| **古い生成物を消してから生成** | `orval --clean` |
| **React Query v5 向けに確実に生成** | `output.override.query.version: 5` |
| **エラーレスポンスを例外にしたい** | `output.override.fetch.forceSuccessResponse: true` |
| **レスポンスを実行時にも検証したい** | `schemas: { type: 'zod' }` ＋ `override.fetch.runtimeValidation: true` |
| **1操作1ファイルに分割したい** | `mode: 'tags-operations'` 系 |

<div class="src">出典: https://orval.dev/docs/reference/configuration ／ https://orval.dev/docs/reference/configuration/output ／ https://orval.dev/docs/guides/custom-client ／ https://orval.dev/docs/reference/cli</div>

---

<!-- _class: appx -->

## OpenAPI の主な構成要素
<span class="tag">公式</span>

| フィールド | 役割 |
|---|---|
| `openapi` | 使っている仕様のバージョン |
| `info` | API のタイトル・バージョンなどのメタ情報 |
| `servers` | API の接続先 URL |
| `paths` | URL と HTTP メソッドごとの操作の定義 |
| `components` | 再利用するスキーマ・パラメータ・レスポンス等 |
| `security` | 認証方式の適用 |
| `tags` | タグの説明（各操作の `tags` でグループ分け。Orval はこれでファイルを分割） |
| `webhooks` | API 側から呼び出すコールバックの定義（3.1〜） |

<div class="src">出典: https://spec.openapis.org/oas/latest.html</div>

---

<!-- _class: appx -->

## OpenAPI → TypeScript 生成ツールの比較

| ツール | 生成するもの | 特徴 |
|---|---|---|
| **Orval** | 型・クライアント・各種 Query hooks・MSW・Zod・Hono・MCP | 設定ファイル1つで一式。フロント向け機能が充実 |
| **Hey API**（`@hey-api/openapi-ts`） | SDK・型・スキーマ＋多数のプラグイン | プラグイン方式。HTTP クライアント・検証ライブラリの選択肢が広い |
| **Kubb** | 型・クライアント・Query hooks・Zod・MSW・Faker・MCP など | プラグイン方式（公式16個）。独自プラグインも作れる |
| **openapi-typescript** ＋ **openapi-fetch** | 型のみ（実行時コードなし）＋ 軽量 fetch | 生成物が小さい。型だけ欲しい場合に |
| **OpenAPI Generator** | 50以上のクライアントジェネレーター・40以上のサーバースタブ・ドキュメント | 多言語対応の老舗。Java 製（npm ラッパーあり） |

<div class="src">出典: https://orval.dev ／ https://heyapi.dev ／ https://kubb.dev ／ https://openapi-ts.dev ／ https://openapi-generator.tech</div>

---

<!-- _class: appx -->

## Hey API と Kubb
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
</div>

<div class="src">出典: https://heyapi.dev/openapi-ts/get-started ／ https://kubb.dev/</div>

---

<!-- _class: appx -->

## openapi-typescript と OpenAPI Generator
<span class="tag">公式</span>

<div class="cols">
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

<div class="src">出典: https://openapi-ts.dev/introduction ／ https://openapi-ts.dev/openapi-fetch/ ／ https://openapi-generator.tech/</div>

---

<!-- _class: appx -->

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

<!-- _class: appx -->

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
