# PR Dashboard

PR Dashboard 是給 GitHub reviewer 使用的審查工作區，讓你集中整理不同 GitHub 專案的 Pull Request，快速掌握待審項目，並查看程式變更、相關 issue 與 review 活動。

## 前言

在多個 repository 同時 review 時，真正耗時間的通常是反覆切換頁面、整理優先順序、補齊每個 Pull Request 的脈絡。這個專案的目標，是把這些分散的 review 工作收斂成一個可操作的 Dashboard。

想解決的問題：

- reviewer 很難快速知道「現在最該先看哪幾個 PR」
- PR 脈絡散落在程式變更、關聯 issue、review 活動與不同專案頁面之間
- GitHub 原生介面對 cross-repo daily triage 不夠集中

## 主要功能

- 集中查看登入者建立或被要求 review 的 Pull Request
- 依審查狀態分類，並搜尋 PR、作者或專案
- 在 PR 頁面查看程式變更、關聯 issue 與 review 活動

## 畫面預覽

![Dashboard 總覽](./docs/screenshots/dashboard-overview.png)

![PR 詳細頁面](./docs/screenshots/pr-detail-workspace.png)

## 架構流程

```mermaid
flowchart LR
    A["Reviewer"] --> B["/signin"]
    B --> C["GitHub App user authorization"]
    C --> D["NextAuth JWT session<br/>8-hour TTL"]
    D --> E["Server-side data layer<br/>App Router pages + Route Handlers"]
    E -->|Bearer token stays on server| F["GitHub REST / GraphQL APIs"]
    F --> E
    E --> G["Dashboard<br/>cross-repo triage queues"]
    E --> H["PR detail workspace<br/>diff + linked issues + review context"]
    G --> I["Client-side interactions<br/>filter, search, theme"]
    H --> I
```

GitHub access token 只在伺服器端使用；瀏覽器只會收到顯示頁面所需的資料。登入狀態最長為 8 小時。

## 目前使用方式

目前尚未提供線上版本，請依照下方步驟在自己的本機執行。

### 環境需求

- Node.js 20+
- npm
- GitHub App

### 1. 建立 GitHub App

到 GitHub **Settings → Developer settings → GitHub Apps → New GitHub App** 建立 App，設定：

```text
Homepage URL: http://localhost:3000
Callback URL: http://localhost:3000/api/auth/callback/github
```

開啟以下 repository 權限：

```text
Pull requests: Read-only
Issues: Read-only
Metadata: Read-only
```

建立後，將 App 安裝到要查看的 GitHub 專案，並記下 Client ID 和 Client Secret。

### 2. 設定並啟動

在專案資料夾執行：

```bash
npm install
cp .env.example .env.local
```

編輯 `.env.local`，填入 GitHub App 的 Client ID、Client Secret 和 `NEXTAUTH_SECRET`：

```text
GITHUB_APP_CLIENT_ID=your_github_app_client_id
GITHUB_APP_CLIENT_SECRET=your_github_app_client_secret
NEXTAUTH_SECRET=your_random_secret
NEXTAUTH_URL=http://localhost:3000
```

可用以下指令產生 `NEXTAUTH_SECRET`：

```bash
openssl rand -base64 32
```

啟動網站：

```bash
npm run dev
```

開啟 [http://localhost:3000](http://localhost:3000)，再用 GitHub 登入。