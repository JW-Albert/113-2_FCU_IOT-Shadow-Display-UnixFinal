# IoT Shadow Display

為想了解裝置影子（Device Shadow）的人，用 Flask、網頁與 ESP32 重現 AWS IoT Shadow 的狀態同步方式，從瀏覽器遠端控制一個繼電器。

這是 Unix 課程的期末團隊專題。

## 為什麼做這個

遠端控制裝置時，操作者想要的狀態和裝置目前的狀態常常不同，例如裝置離線，或現場有人正在操作。
AWS IoT Shadow 的做法是分開保存「期望狀態」與「回報狀態」，再讓裝置處理兩者的差異。
本專題不使用雲端服務，自己實作這個機制，並加入現場開關可以優先接管的情境。

## 程式放在哪裡

各元件的程式在獨立分支，`main` 只有文件、影片與簡報。

| 分支 | 內容 |
|---|---|
| [`Shadow`](https://github.com/JW-Albert/113-2_FCU_IOT-Shadow-Display-UnixFinal/tree/Shadow) | 保存狀態並計算差異的 Flask API，連接埠 5000 |
| [`auth`](https://github.com/JW-Albert/113-2_FCU_IOT-Shadow-Display-UnixFinal/tree/auth) | 登入與伺服器時間的 Flask API，連接埠 6000 |
| [`frontend`](https://github.com/JW-Albert/113-2_FCU_IOT-Shadow-Display-UnixFinal/tree/frontend) | 登入頁、控制頁與 Apache 設定 |
| [`LocalGateway_ESP-32S`](https://github.com/JW-Albert/113-2_FCU_IOT-Shadow-Display-UnixFinal/tree/LocalGateway_ESP-32S) | ESP32 韌體，讀取實體開關並控制繼電器 |
| [`local_gateway_simulater`](https://github.com/JW-Albert/113-2_FCU_IOT-Shadow-Display-UnixFinal/tree/local_gateway_simulater) | 沒有 ESP32 時使用的 Python 模擬裝置 |

## 快速開始

以下步驟只啟動 Shadow API，不需要硬體。需要 Python 3 與 `git`。

```bash
git clone -b Shadow --single-branch https://github.com/JW-Albert/113-2_FCU_IOT-Shadow-Display-UnixFinal.git shadow
cd shadow
pip install flask
python src/main.py
```

啟動前先在 `src/main.py` 的 `TOKENS` 設定自己的 token。接著在另一個終端機設定期望狀態，把 `<token>` 換成你設定的值：

```bash
curl -b "token=<token>" -H "Content-Type: application/json" \
  -d '{"type":"desired","data":{"status":1}}' \
  http://localhost:5000/shadow/update
```

回應的 `delta` 會列出裝置還沒完成的變更。完整系統的安裝方式見 [部署](docs/deployment.md)。

## 架構

```mermaid
flowchart LR
    B[瀏覽器] --> W[Apache]
    W -->|/api/| S[Shadow API]
    W -->|/authapi/| A[Auth API]
    S --- J[(shadow.json)]
    E[ESP32] -->|每 1.5 秒讀取 delta| W
    E --> R[繼電器]
    K[現場開關] --> E
```

1. 使用者在網頁切換開關，網頁更新 `desired`。
2. Shadow API 比較 `desired` 與 `reported`，不同的欄位寫入 `delta`。
3. ESP32 讀取 `delta`，切換繼電器，再更新 `reported`。
4. 兩者一致後，該欄位會從 `delta` 移除。

## 關鍵設計決策

- **裝置只讀取差異。** 裝置不需要自己比較完整狀態，斷線後重新連上也能取得尚未完成的變更。代價是裝置要持續輪詢，最長約有 1.5 秒延遲。
- **用一個 JSON 檔保存狀態。** 不需要資料庫，也方便直接觀察內容。代價是寫入沒有鎖定，同時更新可能遺失其中一筆。
- **現場開關優先於遠端。** 開啟現場權限後，ESP32 會忽略遠端的開關指令。代價是遠端無法收回控制權。
- **用回報時間判斷是否在線。** 網頁比較裝置回報時間與伺服器時間，相差超過 10 秒就顯示離線。代價是裝置必須持續回報。

## 我的貢獻

- 系統架構設計
- 後端服務
- Shadow 機制的實作

前端介面的設計與整合由隊友負責。

## 限制

- 只支援一台裝置：API 沒有裝置編號，所有請求共用同一份狀態。
- 登入機制只供課程示範，只適合在本機或隔離的環境執行。
- 網頁的「地端權限」只會保存和顯示，ESP32 收到後沒有用它阻擋現場開關。
- ESP32 在地端模式不會回報狀態，網頁會把它顯示為離線。
- 前端、ESP32 與模擬裝置的伺服器網址寫在程式中，使用前要改成自己的網域。

驗證狀態：Shadow API 的讀取、更新與差異計算已用 Flask 測試用戶端確認。其他元件與硬體在這次文件整理中沒有重新測試。

## 文件

- [API](docs/api.md)
- [部署](docs/deployment.md)

## 授權

本專題供教育用途，允許自由修改與延伸使用。目前沒有正式的授權條款檔案。
