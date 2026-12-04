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

---

## 本日のアジェンダ

1. **OpenAPIとは** — APIを「仕様書」で管理する考え方
2. **Orvalとは** — OpenAPIからTypeScriptコードを自動生成
3. **AI時代のOrval活用** — Copilot・AIコーディングとの組み合わせ
4. **（Appendix）類似ツール紹介** — Orval以外の選択肢

<br>

> **前提知識の確認**
> REST APIの概念（エンドポイント・リクエスト・レスポンス）を知っていれば問題ありません。
> フロントエンド経験が少ない方向けに基礎から丁寧に解説します。

---

<!-- _class: section-divider -->

# 1. OpenAPIとは

API仕様を「機械が読める形式」で書く業界標準

---

## OpenAPIが解決する問題

**バックエンドとフロントエンドのあいだに起きがちなこと**

<br>

```
バックエンド：「/api/users を作りました！」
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

> **OpenAPI Specification（OAS）** は、RESTful APIを記述するための、言語非依存な標準フォーマットです。
> — OpenAPI Initiative

<br>

- 2015年にSwaggerとしてSmartBear社が公開
- 2016年にLinux Foundation傘下の **OpenAPI Initiative** に移管
- 現在の最新版は **OAS 3.1.0**（2021年リリース）
- **YAML** または **JSON** で記述

<br>

<div class="box">

**ひとことで言うと：** APIの「何ができるか」「どんなデータを送受信するか」を、人間もツールも読める形で定義するフォーマット。

</div>

---

## OpenAPI仕様の基本構造

```yaml
openapi: "3.1.0"
info:
  title: ユーザー管理API
  version: "1.0.0"
paths:
  /users/{id}:
    get:
      summary: ユーザー取得
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        "200":
          description: 成功
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/User"
components:
  schemas:
    User:
      type: object
      properties:
        id:   { type: integer }
        name: { type: string }
        email:{ type: string, format: email }
      required: [id, name, email]
```

---

## 主要な構成要素

| 要素 | 説明 |
|---|---|
| `info` | APIのタイトル・バージョン・説明 |
| `paths` | エンドポイント一覧（URL × HTTPメソッド） |
| `components/schemas` | 再利用可能なデータ型定義 |
| `components/parameters` | 再利用可能なパラメータ定義 |
| `components/securitySchemes` | 認証方式の定義（JWT・APIキー等） |
| `servers` | APIのベースURL |

<br>

**`$ref` によるスキーマ再利用が重要**

```yaml
# 一度定義すれば何度でも参照できる
schema:
  $ref: "#/components/schemas/User"
```

---

## OpenAPIがもたらすもの

```
openapi.yaml（単一の信頼できる情報源）
        │
        ├── Swagger UI ──────── API ドキュメント（HTML）
        ├── Orval / openapi-generator ── クライアントコード
        ├── Prism / Mockoon ──── モックサーバー
        └── oapi-codegen ──────── サーバースタブ（Go等）
```

<br>

<div class="success-box">

**メリット：** YAMLを1ファイル管理するだけで、ドキュメント・クライアント・モックが自動生成できる

</div>

---

<!-- _class: section-divider -->

# 2. Orvalとは

OpenAPI → TypeScript クライアントを自動生成するツール

---

## Orvalとは

> **Orval** は OpenAPI 仕様から TypeScript のクライアントコード・型定義・テスト用モックを生成するコードジェネレーターです。
> — orval.dev

<br>

- 2020年代初頭にオープンソースとして公開（MIT ライセンス）
- **React Query / SWR / Axios / Fetch** など主要ライブラリに対応
- 設定ファイル（`orval.config.ts`）で細かく制御可能
- **MSW（Mock Service Worker）** との統合でモック生成も可能

<br>

<div class="box">

**ひとことで言うと：** OpenAPIのYAMLから「型安全なAPIフック」を自動生成してくれるツール

</div>

---

## Orvalがなぜ必要か

> **React Queryとは：** APIのデータ取得・キャッシュ・ローディング状態を管理するReactライブラリ。
> `useQuery` を呼ぶだけでデータ取得・ローディング・エラー処理が揃う。

**手書きのAPIクライアントコードはこうなりがち**

```typescript
// よくある手書きコード ← これを毎回書かなくて済む
const fetchUser = async (id: number): Promise<User> => {
  const res = await axios.get<User>(`/api/users/${id}`);
  return res.data;
};
const useUser = (id: number) => {
  return useQuery({
    queryKey: ['user', id],  // キャッシュキー（React Queryのキャッシュ識別子）
    queryFn: () => fetchUser(id),
  });
};
```

**問題点：**
- APIが100本あれば100本書く必要がある
- 型定義の更新が仕様と乖離しやすい
- 書き方がメンバーごとにバラつく

---

## Orvalのセットアップ

**① インストール**

```bash
npm install -D orval
```

**② 設定ファイル（`orval.config.ts`）**

```typescript
import { defineConfig } from 'orval';

export default defineConfig({
  petstore: {
    input: {
      target: './openapi.yaml',   // OpenAPI仕様ファイル
    },
    output: {
      target: './src/api/petstore.ts',  // 出力先
      client: 'react-query',            // 生成するクライアント種別
      mode: 'tags-split',               // タグごとにファイルを分割
    },
  },
});
```

**③ 生成実行**

```bash
npx orval
```

---

## Orvalが生成するコード

**OpenAPI定義**

```yaml
paths:
  /users/{id}:
    get:
      operationId: getUser
      tags: [users]
      parameters:
        - { name: id, in: path, required: true, schema: { type: integer } }
      responses:
        "200":
          content:
            application/json:
              schema: { $ref: "#/components/schemas/User" }
```

---

## Orvalが生成するコード（続き）

**↑ このOpenAPI定義から以下が自動生成される**

```typescript
// src/api/users.ts（自動生成 — 編集不要）
// 型定義
export type User = { id: number; name: string; email: string };
// Axiosによる通信関数
export const getUser = (id: number): Promise<User> =>
  axios.get(`/users/${id}`).then(res => res.data);
// React Query フック（シグネチャは概念的な例示）
export const useGetUser = (
  id: number,
  options?: UseQueryOptions<User>  // 実際はOmit<...>等になることがある
) =>
  useQuery({ queryKey: ['getUser', id], queryFn: () => getUser(id), ...options });
```

---

## 対応クライアントとその選び方

| クライアント | 設定値 | 向いているケース |
|---|---|---|
| Axios | `axios` | シンプルな通信処理のみ |
| Fetch | `fetch` | ライブラリ依存をなくしたい |
| **React Query** | `react-query` | Reactでキャッシュ・状態管理も任せたい ★推奨 |
| SWR | `swr` | Reactで軽量な状態管理 |
| Vue Query | `vue-query` | Vueプロジェクト |

<br>

<div class="box">

Reactプロジェクトでは **`react-query`** を選ぶとローディング・エラー・キャッシュ制御まで自動生成される

</div>

---

## MSWモック生成機能

> **MSW（Mock Service Worker）とは：** Service Worker でHTTPリクエストをインターセプトし、バックエンドなしにフロントエンドを開発・テストできるライブラリ。

`orval.config.ts` に `mock: true` を追加するだけでMSWハンドラーが自動生成される。

```typescript
// orval.config.ts
output: { mock: true }

// src/api/users.msw.ts（自動生成）
export const getUserMockHandler = (overrideResponse?: User) =>
  http.get('*/users/:id', () =>
    HttpResponse.json(overrideResponse ?? getGetUserResponseMock())
  );

export const getUserMockHandlers = () => [getUserMockHandler()];
```

**ユニットテスト・Storybook** でAPIなしにフロントエンドを開発できる

```typescript
// テスト側での使い方
beforeAll(() => server.use(...getUserMockHandlers()));
```

---

## Orvalを使う前後の比較

| 観点 | 手書き | Orval導入後 |
|---|---|---|
| API追加コスト | 通信関数＋フック＋型を手書き | `npx orval` を実行するだけ |
| 仕様変更への追従 | 手動で型定義を更新 | 再生成で自動同期 |
| 型安全性 | 書き漏れ・ミスのリスク | スキーマから厳密に生成 |
| チームの統一感 | メンバーごとにバラつく | 自動生成で常に一様 |
| モック作成 | 別途手書き | MSWハンドラーも自動生成 |

<div class="warning-box">

**注意：** TypeScriptの型はコンパイル時チェックのみ。APIレスポンスが実際にその型かどうかの**実行時バリデーション**は別途 `zod` 等を使う必要がある。Orvalはコード生成ツールであり、ランタイムバリデーションは行わない。

</div>

---

<!-- _class: section-divider -->

# 3. AI時代のOrval活用

GitHub Copilot・AIコーディングとどう組み合わせるか

---

## AIコーディングが変えたもの

**GitHub CopilotやCursorによって**

- ボイラープレートコードの生成速度が劇的に向上
- コードレビューの重要性がむしろ増している
- **「AIが生成したコードが正しいか」の検証コストが課題**

<br>

<div class="warning-box">

**AIが苦手なこと：** AIはAPIの実際の仕様を知らない。
「`user.userId` なのか `user.id` なのか」「このエンドポイントは存在するのか」をAIは推測するしかない。

</div>

---

## AIとAPIの間に生まれるギャップ

```
❌ AIコーディングだけに頼るワークフロー

AIに「ユーザー一覧を表示するコンポーネントを書いて」と依頼
        ↓
AIが /api/user/list を呼ぶコードを生成
        ↓
実際のAPIは /api/users だった
        ↓
実行時エラー。型定義も微妙に違う。
```

<br>

**問題の本質：** AIはドキュメントではなく「推測」でコードを書く

---

## OpenAPI + Orvalがその橋渡しになる

```
✅ Orvalを組み込んだワークフロー

バックエンドが openapi.yaml を更新
        ↓
npx orval で型定義・フックを再生成（CI/CDに組み込み可能）
        ↓
AIがコードを書く際に生成済みの型・フックを参照する
        ↓
「`useGetUsers()`を使って」「`User`型は既に定義済み」
        ↓
型エラーがあればTypeScriptコンパイラが即座に検出
```

<br>

<div class="success-box">

**OpenAPI仕様 → Orval生成コード → AIが使う** という流れで、AIの「推測コード」を型で防げる

</div>

---

## 実際のAI活用例

**AIへの指示の質が変わる**

```
❌ 曖昧な依頼
「ユーザー一覧を取得してテーブルに表示するコンポーネントを作って」

✅ 型情報を活かした依頼
「src/api/users.ts の useGetUsers フックを使って User[] を
 テーブル表示するコンポーネントを作って。ローディング中は Skeleton を表示」
```

**AIは生成済みの型・フックを「地図」として使える**

- `import { useGetUsers, User } from '@/api/users'` を前提にできる
- 型エラーが出ればAIが自動で修正の方向性を判断できる
- テストもMSWモックが既にあるので「既存のモックを使ってテストを書いて」と依頼できる

---

## 開発フローに組み込む

```
① バックエンドが openapi.yaml を更新してPRを出す
         │
② CI（GitHub Actions等）で npx orval を自動実行
         │
③ 生成コードの差分がフロントエンドのリポジトリに反映
         │
④ TypeScript型チェックで破壊的変更を検出
         │
⑤ フロントエンド開発者（＋AI）が生成コードを使って機能開発
```

**GitHub Actionsの例**

```yaml
- name: Generate API client
  run: npx orval
- name: Type check
  run: npx tsc --noEmit
```

---

## Orvalとカスタマイズ

**生成コードへの追加ロジックは「ラッパー」で対応**

```typescript
// src/api/users.ts（自動生成 — 触らない）
export const useGetUsers = () => useQuery(...)

// src/hooks/useUsers.ts（手書き — ビジネスロジックはここ）
import { useGetUsers } from '@/api/users';

export const useActiveUsers = () => {
  const { data, ...rest } = useGetUsers();
  return {
    users: data?.filter(u => u.isActive) ?? [],
    ...rest,
  };
};
```

<br>

<div class="box">

**ルール：** 自動生成ファイルは **絶対に手編集しない**。再生成で上書きされる。カスタムロジックはラッパーに書く。

</div>

---

## まとめ：OpenAPI × Orvalの価値

```
API仕様の信頼できる唯一の情報源（Single Source of Truth）
                │
         openapi.yaml
                │
        ┌───────┴────────┐
     Orval生成           Swagger UI
        │                   │
   型安全なフック         APIドキュメント
   MSWモック              （常に最新）
        │
   AIコーディングの
   「地図」として機能
        │
   型エラーで仕様ズレを
   コンパイル時に検出
```

---

<!-- _class: section-divider -->

# Appendix
## 類似ツールの紹介

---

<!-- _class: appendix -->

## 類似ツール比較表

| ツール | 言語 | 生成物 | 特徴 |
|---|---|---|---|
| **Orval** | TypeScript | TS型・フック・MSWモック | React/Vueフレームワーク統合が充実 |
| **openapi-generator** | Java（CLI） | 多言語対応（Go, Java, Python等） | コミュニティOSS。バックエンドSDK生成にも |
| **swagger-typescript-api** | TypeScript | TS型・クラスベースクライアント | テンプレートカスタマイズが柔軟 |
| **Hey API** | TypeScript | TS型・フック | OAS 3.1対応が早い。軽量 |
| **Kubb** | TypeScript | TS型・Zodスキーマ・フック | プラグインで多様な出力が可能 |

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
- EJSテンプレートで生成コードを細かく制御できる
- クラスベース・関数ベース両方の出力に対応
- Fetch / Axios どちらのHTTPクライアントにも対応

```bash
npx swagger-typescript-api \
  -p ./openapi.yaml \
  -o ./src/api \
  --axios
```

<br>

**Orvalとの使い分け：** React Queryなどのフレームワーク統合は不要で、生成物を細かく制御したい場合に有効

---

<!-- _class: appendix -->

## Hey API

**OAS 3.1のフルサポートと軽量さが特徴**

- **GitHub**: `hey-api/openapi-ts`
- OpenAPI 3.1（JSON Schema完全対応）をいち早くサポート
- プラグインでTanStack Query / SWR に対応
- 設定がシンプルで小〜中規模プロジェクトに向く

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
- モノレポ構成でAPIクライアントとバリデーションを同時生成できる
- 新しいツールのため採用事例はまだ少ない

```typescript
// kubb.config.ts
export default defineConfig({
  input: { path: './openapi.yaml' },
  output: { path: './src/gen' },
  plugins: [
    pluginTs(),
    pluginZod(),
    pluginTanstackQuery({ framework: 'react' }),
  ],
});
```

---

<!-- _class: appendix -->

## ツール選定ガイド

```
フロントエンド（React/Vue）中心のプロジェクト？
        ├─ Yes ─→ Orval（フレームワーク統合が一番充実）
        └─ No
              │
              ├─ 多言語対応・バックエンドSDKも必要？
              │       └─ Yes ─→ openapi-generator
              │
              ├─ OAS 3.1（最新仕様）を使いたい？
              │       └─ Yes ─→ Hey API
              │
              ├─ Zod等のバリデーションも同時に生成したい？
              │       └─ Yes ─→ Kubb
              │
              └─ 生成コードを細かくカスタマイズしたい？
                      └─ Yes ─→ swagger-typescript-api
```

---

## 参考リンク

**OpenAPI**
- OpenAPI Initiative: `openapis.org`
- OAS 3.1 仕様: `spec.openapis.org/oas/latest.html`
- Swagger Editor（ブラウザで仕様を書いて確認）: `editor.swagger.io`

**Orval**
- 公式ドキュメント: `orval.dev`
- GitHub: `github.com/orval-labs/orval`
- 設定オプション一覧: `orval.dev/reference/configuration/overview`

**類似ツール**
- openapi-generator: `openapi-generator.tech`
- Hey API: `heyapi.dev`
- Kubb: `kubb.dev`
- swagger-typescript-api: `github.com/acacode/swagger-typescript-api`

---

<!-- _class: cover -->

# ご清聴ありがとうございました

## 質疑応答

<br>

**今日のポイント**

1. OpenAPIはAPIを「YAML一枚」で管理する業界標準
2. OrvalはそのYAMLから型安全なフックを自動生成
3. AI時代こそ「正確な型情報」がAIの推測ミスを防ぐ
