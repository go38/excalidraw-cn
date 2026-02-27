# CLAUDE.md — Excalidraw-CN 專案指南

本文件提供 AI 助理（Claude）在此程式碼庫中工作時所需的完整背景知識、開發規範與工作流程。

---

## 目錄

1. [專案概覽](#專案概覽)
2. [目錄結構](#目錄結構)
3. [技術棧](#技術棧)
4. [開發環境設置](#開發環境設置)
5. [常用指令](#常用指令)
6. [原始碼架構](#原始碼架構)
7. [核心模組說明](#核心模組說明)
8. [測試規範](#測試規範)
9. [程式碼規範](#程式碼規範)
10. [國際化與多語系](#國際化與多語系)
11. [CI/CD 流程](#cicd-流程)
12. [環境變數](#環境變數)
13. [協作功能](#協作功能)
14. [貢獻指南](#貢獻指南)
15. [常見注意事項](#常見注意事項)

---

## 專案概覽

**Excalidraw-CN** 是基於 [Excalidraw](https://excalidraw.com) 的中文化分支，專為中文使用者優化的開源白板繪圖工具。

主要特色：
- 支援中文手寫字型（楊任東竹石體、夜自公場倉南手寂）
- Windows/macOS 系統字型偵測
- 多畫布（Multiple Canvas）支援
- Obsidian 外掛整合
- 即時協作（WebSocket + Firebase）
- PWA 離線支援
- 社群贊助計畫

---

## 目錄結構

```
excalidraw-cn/
├── .github/                    # GitHub Actions 工作流程
│   └── workflows/              # CI/CD 設定檔
├── .husky/                     # Git hooks 設定
├── dev-docs/                   # 開發者文件（Docusaurus）
│   ├── docs/                   # 文件 Markdown 檔案
│   └── src/                    # 文件網站原始碼
├── firebase-project/           # Firebase 設定
├── public/                     # 靜態資源
│   ├── fonts/                  # 字型檔案（含中文字型）
│   └── manifest.json           # PWA 清單
├── scripts/                    # 建置與發布腳本
│   ├── autorelease.js          # 自動發布
│   ├── build-node.js           # Node.js 建置工具
│   ├── build-version.js        # 版本標記
│   ├── locales-coverage.js     # 翻譯覆蓋率追蹤
│   ├── prerelease.js           # 預發布任務
│   ├── release.js              # 發布管理
│   └── updateChangelog.js      # 更新日誌生成
├── src/                        # 主要原始碼
│   ├── actions/                # 使用者互動動作處理（31 個檔案）
│   ├── components/             # React 元件（83 個 tsx/ts 檔案）
│   ├── css/                    # 樣式定義
│   ├── data/                   # 資料處理層（11 個檔案）
│   ├── element/                # 元素操作（25 個檔案）
│   ├── excalidraw-app/         # 主應用程式入口
│   │   ├── collab/             # 協作功能
│   │   ├── components/         # 應用程式層元件
│   │   ├── data/               # 應用資料處理
│   │   └── pwa/                # PWA 相關
│   ├── hooks/                  # 自訂 React Hooks
│   ├── locales/                # 多語系翻譯
│   ├── packages/               # Monorepo 套件
│   │   ├── excalidraw/         # @excalidraw/excalidraw 套件
│   │   └── utils/              # @excalidraw/utils 套件
│   ├── renderer/               # Canvas 渲染器（3 個檔案）
│   ├── scene/                  # 場景管理（10 個檔案）
│   └── tests/                  # 測試檔案（50+ 個）
│       ├── fixtures/           # 測試資料
│       └── helpers/            # 測試工具函式
├── .editorconfig               # 編輯器設定
├── .env.development            # 開發環境變數
├── .env.production             # 生產環境變數
├── .eslintrc.json              # ESLint 設定
├── .lintstagedrc.js            # Lint-staged 設定
├── docker-compose.yml          # Docker Compose 設定
├── Dockerfile                  # Docker 建置設定
├── package.json                # 專案相依套件與腳本
├── tsconfig.json               # TypeScript 設定
└── yarn.lock                   # Yarn 鎖定檔案
```

---

## 技術棧

| 類別 | 技術 |
|------|------|
| **前端框架** | React 18.2.0 |
| **程式語言** | TypeScript 4.9.4 |
| **建置工具** | React Scripts 5.0.1（Webpack 5 底層） |
| **套件管理** | Yarn（支援 v1 和 v2.4.2+） |
| **測試** | Jest + React Testing Library |
| **程式碼品質** | ESLint、Prettier、TypeScript 嚴格模式 |
| **Git Hooks** | Husky 7、Lint-staged |
| **UI 元件** | Ant Design 5.4.2 |
| **狀態管理** | Jotai 1.6.4 |
| **繪圖引擎** | Rough.js 4.5.2、Perfect Freehand 1.2.0 |
| **協作** | Socket.io-client 2.3.1、Firebase 8.3.3 |
| **PWA** | Workbox 6.5.4+ |
| **樣式** | SCSS/CSS |
| **CI/CD** | GitHub Actions |
| **部署** | Vercel（主要）、Docker（備選） |

---

## 開發環境設置

### 前置需求
- Node.js >= 14.0.0
- Yarn（建議版本 2.4.2+）

### 安裝步驟

```bash
# 1. 複製並進入專案目錄
git clone <repo-url>
cd excalidraw-cn

# 2. 安裝相依套件
yarn

# 3. 啟動開發伺服器
yarn start
```

開發伺服器預設在 `http://localhost:3000` 執行。

### Docker 啟動（備選）

```bash
docker-compose up
```

服務會在 `http://localhost:3000` 可訪問（映射至容器 port 80）。

### CodeSandbox

可直接在 CodeSandbox 中開啟進行開發，無需本地設置。

---

## 常用指令

### 開發

```bash
yarn start                  # 啟動開發伺服器
yarn build                  # 建置生產版本
```

### 測試

```bash
yarn test                   # 執行測試套件（互動模式）
yarn test:app               # 執行 React Scripts 測試
yarn test:code              # ESLint 檢查
yarn test:typecheck         # TypeScript 型別檢查
yarn test:other             # Prettier 格式檢查
yarn test:all               # 完整驗證（型別、Lint、測試）
```

### 程式碼品質

```bash
yarn fix                    # 自動修正 Prettier 和 ESLint 問題
yarn locales-coverage       # 管理翻譯覆蓋率
```

### 套件開發（Monorepo）

```bash
# 進入 excalidraw 套件目錄
cd src/packages/excalidraw
yarn build                  # 建置套件
```

---

## 原始碼架構

### 應用程式入口

- **`src/index.tsx`** — React 18 根節點渲染，初始化 PWA 和 Sentry，擷取 Git SHA 版本
- **`src/excalidraw-app/`** — 主應用程式，整合協作、PWA 和資料持久化

### 核心架構分層

```
使用者互動
    ↓
src/actions/         (動作處理器，31 個檔案)
    ↓
src/components/      (React UI 元件，83 個檔案)
    ↓
src/element/         (元素操作邏輯，25 個檔案)
    ↓
src/scene/           (場景管理，10 個檔案)
    ↓
src/renderer/        (Canvas 渲染，3 個檔案)
```

---

## 核心模組說明

### `src/components/`

最重要的元件：

| 檔案 | 說明 |
|------|------|
| `App.tsx` | **主應用程式元件**（~200KB，核心邏輯） |
| `Actions.tsx` | UI 動作列和工具列 |
| `ColorPicker.tsx` | 顏色選擇介面 |
| `ContextMenu.tsx` | 右鍵選單 |
| `Dialog.tsx` | 模態對話框框架 |
| `ErrorDialog.tsx` | 錯誤訊息顯示 |

子目錄：
- `components/context/` — React Context 提供者
- `components/Sidebar/` — 側邊欄 UI
- `components/live-collaboration/` — 即時協作元件
- `components/main-menu/` — 主選單 UI
- `components/welcome-screen/` — 歡迎/引導頁面
- `components/hoc/` — 高階元件（Higher-Order Components）

### `src/element/`

元素操作核心：

| 檔案 | 說明 |
|------|------|
| `binding.ts` | 箭頭/連接器綁定邏輯 |
| `bounds.ts` | 元素邊界框計算 |
| `collision.ts` | 碰撞偵測 |
| `linearElementEditor.ts` | 線段/箭頭編輯 |
| `newElement.ts` | 元素建立工廠 |
| `resizeElements.ts` | 調整大小邏輯 |
| `textElement.ts` | 文字元素處理 |
| `textWysiwyg.tsx` | 富文字即時編輯 |
| `transformHandles.ts` | 變形控制點邏輯 |

### `src/scene/`

場景管理：
- `fonts.ts` — 字型載入與管理（含中文字型）
- `selection.ts` — 選取邏輯
- 渲染排程與場景狀態

### `src/renderer/`

Canvas 渲染引擎：
- `renderElement.ts` — 單一元素渲染
- `renderScene.ts` — 整個場景渲染

### `src/data/`

資料持久化與處理：

| 檔案 | 說明 |
|------|------|
| `blob.ts` | Blob 檔案處理 |
| `encode.ts` | 資料編碼（含壓縮） |
| `restore.ts` | 場景資料還原 |
| `library.ts` | 圖形庫管理 |
| `json.ts` | JSON 匯入/匯出 |
| `filesystem.ts` | 檔案系統存取 API |
| `image.ts` | 圖片處理 |
| `encryption.ts` | 端對端加密工具 |

### `src/actions/`

動作處理器模式 — 每個使用者操作（如複製、貼上、對齊）都是獨立的動作物件，包含：
- `name` — 動作識別碼
- `perform` — 執行函式
- `keyTest` — 快捷鍵對應
- `PanelComponent` — （可選）UI 元件

### 關鍵工具檔案

| 檔案 | 說明 |
|------|------|
| `src/types.ts` | 全域 TypeScript 型別定義 |
| `src/constants.ts` | 應用程式常數 |
| `src/utils.ts` | 通用工具函式 |
| `src/math.ts` | 數學運算工具 |
| `src/appState.ts` | 應用程式狀態定義與初始化 |
| `src/history.ts` | 復原/重做功能 |
| `src/clipboard.ts` | 剪貼簿操作 |
| `src/align.ts` | 元素對齊邏輯 |
| `src/distribute.ts` | 元素分佈邏輯 |
| `src/groups.ts` | 元素群組管理 |
| `src/zindex.ts` | 圖層順序（Z 軸）管理 |
| `src/charts.ts` | 圖表視覺化 |

### Monorepo 套件

**`src/packages/excalidraw/`** (`@excalidraw/excalidraw` v0.14.2)
- 將 Excalidraw 封裝為可重用的 React 元件套件
- UMD 格式發布，含型別定義
- 有獨立的 Webpack 設定（`webpack.prod.config.js`、`webpack.dev-server.config.js`）

**`src/packages/utils/`** (`@excalidraw/utils` v0.1.2)
- 工具函式庫
- UMD 最小化格式發布

---

## 測試規範

### 測試框架
- **Jest**（透過 React Scripts 整合）
- **React Testing Library** — 元件測試
- **@testing-library/jest-dom** — DOM 斷言擴充

### 測試組織

```
src/tests/
├── fixtures/           # 測試固定資料
├── helpers/            # 測試工具函式
├── *.test.ts(x)        # 測試檔案（50+ 個）
└── __snapshots__/      # 快照測試檔案
```

### 測試類別

| 類別 | 範例 |
|------|------|
| **單元測試** | `align.test.ts`、`math.test.ts`、`binding.test.ts` |
| **整合測試** | `dragCreate.test.tsx`、`resize.test.tsx`、`move.test.tsx` |
| **回歸測試** | `regressionTests.test.tsx`（大型回歸測試套件） |
| **元件測試** | `contextmenu.test.tsx`、`linearElementEditor.test.tsx` |

### Jest 設定

在 `package.json` 中定義：
```json
{
  "jest": {
    "transformIgnorePatterns": [
      "node_modules/(?!(roughjs|points-on-curve|path-data-parser|points-on-path|browser-fs-access)/)"
    ],
    "resetMocks": false
  }
}
```

> **注意**：部分 ESM 套件（roughjs 等）需要透過 Babel 轉換，不可加入 transform ignore 清單。

### 撰寫測試原則
1. 測試行為，不測試實作細節
2. 整合測試優先於單元測試（元件測試）
3. 使用 `src/tests/helpers/` 中的共用工具函式
4. 回歸測試放置於 `regressionTests.test.tsx`

---

## 程式碼規範

### TypeScript

- **嚴格模式**：`tsconfig.json` 中啟用 `strict: true`
- **目標**：ES6
- **模組解析**：`node` 模式
- 禁止 `any` 型別（除非有充分理由並加上註解）

### ESLint

設定位於 `.eslintrc.json`：
- 繼承 `@excalidraw/eslint-config` 和 `react-app`
- **最大警告數：0**（任何警告都視為錯誤）
- 停用的規則：`import/no-anonymous-default-export`、部分 `no-restricted-globals`、`no-console`

### Prettier

使用 `@excalidraw/prettier-config`，執行於：
- `.css`、`.scss`、`.json`、`.md`、`.html`、`.yml` 檔案

### EditorConfig

```ini
charset = utf-8
indent_style = space
indent_size = 2
end_of_line = lf
insert_final_newline = true
```

### Lint-Staged（Pre-commit Hooks）

提交前自動執行：
- ESLint：`.js`、`.ts`、`.tsx` 檔案
- Prettier：`.css`、`.scss`、`.json`、`.md`、`.html`、`.yml` 檔案

### PR 標題規範（語意化）

PR 標題必須符合以下格式（由 `semantic-pr-title.yml` 強制執行）：

```
<type>: <description>
```

有效的 `type` 值：
- `feat` — 新功能
- `fix` — 錯誤修正
- `docs` — 文件更新
- `style` — 程式碼格式（不影響邏輯）
- `refactor` — 重構
- `perf` — 效能優化
- `test` — 新增或修改測試
- `build` — 建置系統變更
- `ci` — CI 設定變更
- `chore` — 其他維護工作
- `revert` — 還原提交

---

## 國際化與多語系

### 翻譯管理

- 翻譯檔案位於 `src/locales/`
- 透過 **Crowdin** 平台管理，**不接受直接 PR 修改翻譯**
- `src/locales/percentages.json` — 各語言完成度追蹤
- 語言需達到一定完成度閾值才會啟用

### 中文字型

`public/fonts/` 目錄中包含中文字型：
- `YangRenDongZhuShiTi-Light`（楊任東竹石體，~4.3MB）— 主要中文手寫字型
- `YeZiGongChangCangNanShouJi`（夜自公場倉南手寫，~11MB）— 備用手寫字型
- `Virgil.woff2`、`Cascadia` — 原版英文字型

字型載入邏輯在 `src/scene/fonts.ts`，需注意中文字型因體積較大，初次載入可能需要等待。

---

## CI/CD 流程

### GitHub Actions 工作流程

| 工作流程 | 觸發時機 | 執行內容 |
|----------|----------|----------|
| `test.yml` | Pull Request | `yarn install` + `yarn test:app` |
| `lint.yml` | Pull Request | Prettier 檢查 + ESLint + TypeScript 型別檢查 |
| `locales-coverage.yml` | Pull Request | 生成語言覆蓋率報告 |
| `autorelease-preview.yml` | 推送至 master | 建置預覽版本 |
| `autorelease-excalidraw.yml` | 手動觸發 | 發布 excalidraw 套件 |
| `sentry-production.yml` | 生產部署 | 傳送 Source Maps 至 Sentry |
| `build-docker.yml` | 按需 | 建置 Docker 映像 |
| `publish-docker.yml` | 按需 | 發布至 Docker Registry |
| `semantic-pr-title.yml` | Pull Request | 驗證 PR 標題格式 |
| `cancel.yml` | 工作流程 | 取消舊的建置任務 |

### 合併前必須通過

1. 所有 CI 測試（`yarn test:all`）
2. PR 標題符合語意化格式
3. Changelog 更新（`src/packages/excalidraw/CHANGELOG.md`）
4. 在測試環境驗證功能

---

## 環境變數

### 開發環境（`.env.development`）

```env
REACT_APP_BACKEND_V2_GET_URL=https://json-dev.excalidraw.com/api/v2/
REACT_APP_BACKEND_V2_POST_URL=https://json-dev.excalidraw.com/api/v2/post/
REACT_APP_LIBRARY_URL=https://libraries.excalidraw.com
REACT_APP_LIBRARY_BACKEND=https://us-central1-excalidraw-room-persistence.cloudfunctions.net/libraries
REACT_APP_WS_SERVER_URL=http://localhost:3002
REACT_APP_DEV_ENABLE_SW=           # 設為 true 啟用 Service Worker
REACT_APP_DEV_DISABLE_LIVE_RELOAD= # 設為 true 停用 Hot Reload
FAST_REFRESH=false
```

### 生產環境（`.env.production`）

```env
REACT_APP_BACKEND_V2_GET_URL=https://json.excalidraw.com/api/v2/
REACT_APP_BACKEND_V2_POST_URL=https://json.excalidraw.com/api/v2/post/
REACT_APP_LIBRARY_URL=https://libraries.excalidraw.com
REACT_APP_PORTAL_URL=https://portal.excalidraw.com
REACT_APP_FIREBASE_CONFIG={...Firebase 設定 JSON...}
REACT_APP_GOOGLE_ANALYTICS_ID=UA-387204-13
REACT_APP_PLUS_APP=https://app.excalidraw.com
```

### Docker 環境

Docker 建置時自動設定：
- `REACT_APP_DISABLE_SENTRY=true` — 停用 Sentry 錯誤追蹤
- `REACT_APP_DISABLE_TRACKING=true` — 停用分析追蹤

---

## 協作功能

### 技術架構

- **WebSocket**：Socket.io-client 2.3.1 實現即時同步
- **資料持久化**：Firebase 8.3.3
- **Portal 認證**：可選的使用者認證整合

### 相關程式碼位置

```
src/excalidraw-app/collab/
├── Collab.tsx          # 主要協作元件
├── Portal.ts           # WebSocket 連接管理
└── roomDialog.tsx      # 協作房間對話框
```

### 協作伺服器

開發時預設使用 `REACT_APP_WS_SERVER_URL=http://localhost:3002`，需另外啟動協作伺服器。

---

## 貢獻指南

### 工作流程

1. **Fork** 此 Repository
2. 建立功能分支：`git checkout -b feat/my-feature`
3. 進行開發
4. 確保通過所有測試：`yarn test:all`
5. 提交符合語意化格式的 PR

### 修改 Changelog

新增功能或修正 Bug 時，必須更新：
```
src/packages/excalidraw/CHANGELOG.md
```

### 翻譯貢獻

- 翻譯請透過 **Crowdin** 平台提交
- **不接受** 直接修改 `src/locales/` 的 PR

### 測試與驗證

提交 PR 前，確保：
```bash
yarn test:all   # 型別檢查 + ESLint + 測試
```

---

## 常見注意事項

### 處理大型元件

`src/components/App.tsx` 約 200KB，是最複雜的元件。修改時：
- 仔細理解現有邏輯再修改
- 避免破壞現有的事件處理鏈
- 注意效能影響（此元件重新渲染代價高）

### 中文字型載入

中文字型體積大（4-11MB），注意：
- 不要在非必要情況下強制預載入全部字型
- 字型載入狀態由 `src/scene/fonts.ts` 管理
- 字型載入失敗時應有合理的降級處理

### Canvas 渲染效能

- 避免在渲染循環中進行不必要的計算
- `src/renderer/renderScene.ts` 是效能敏感路徑
- 使用 `React.memo`、`useMemo`、`useCallback` 避免不必要的重新渲染

### ESM 套件轉換

以下套件需透過 Babel 轉換（已在 Jest 設定中處理）：
- `roughjs`
- `points-on-curve`
- `path-data-parser`
- `points-on-path`
- `browser-fs-access`

新增 ESM only 套件時，需更新 `package.json` 中的 `jest.transformIgnorePatterns`。

### 型別安全

- 優先使用 `src/types.ts` 中定義的型別
- 避免使用 `as unknown as T` 型別斷言
- 新增功能時補充完整的 TypeScript 型別

### 狀態管理

- 全域狀態使用 **Jotai** (`jotai` 1.6.4)
- 元件狀態優先使用 `useState`/`useReducer`
- 避免過度依賴全域狀態

### 安全性

- 剪貼簿操作：參考 `src/clipboard.ts` 的既有模式
- 檔案處理：透過 `src/data/filesystem.ts` 抽象層處理
- 協作資料：透過 `src/data/encryption.ts` 加密敏感資料

---

*本文件由 Claude AI 根據 2026-02-27 時的程式碼庫狀態自動生成，若程式碼庫有重大變更，請同步更新此文件。*
