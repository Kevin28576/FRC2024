# Radar

**基於 [engine.io](https://github.com/socketio/engine.io) 的高階即時 API**

此倉庫包含 Radar 伺服器實作，用於構建即時應用程式。它最初由
Zendesk 創建，提供簡單的發佈/訂閱介面（使用 WebSocket / engine.io），
並具有在線狀態、串流和訊息持久化等功能。

## 功能

- 發佈/訂閱訊息模式
- 在線狀態追蹤與管理
- 支援背壓的串流訂閱
- 內建速率限制與額度支援
- 可用的客戶端程式庫（見 npm 上的 `radar_client`）
- 適用於 Node.js >= 10

## 快速開始

### 需求

- Node.js (10 以上版本)
- npm 或 yarn

### 安裝

```sh
# 複製專案
git clone https://github.com/Kevin28576/FRC2024.git
cd radar

# 安裝依賴
npm install
# 或
# yarn install
```

### 啟動伺服器

CLI 入口為 `bin/server.js`，使用以下指令啟動：

```sh
npm start
```

更多命令列選項請參閱 `bin/server.js`。

## 開發

### 執行測試

專案使用 [Mocha](https://mochajs.org) 和 [Chai](https://www.chaijs.com)
做單元與整合測試。使用以下指令運行完整測試：

```sh
npm test
```

整合測試需要執行中的 sentinel 實例；詳情見 `test` 資料夾。

### 程式碼檢查

程式碼使用 [standard](https://standardjs.com/) 檢查：

```sh
npm run lint
```

### 貢獻

請在 GitHub 倉庫開新的 issue 或 pull request。此專案採用 Apache-2.0
授權，詳情請見 `LICENSE`。

## 授權

本專案採用 [Apache-2.0 授權](LICENSE)。
