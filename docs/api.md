# API

所有 Shadow API 請求與 `whoami` 都需要名為 `token` 的 Cookie。對外網址由 Apache 轉送，路徑前綴見 [部署](deployment.md)。

## Shadow API

程式在 `Shadow` 分支的 `src/main.py`，連接埠 5000。

### `GET /shadow/get`

| `type` 參數 | 回傳內容 |
|---|---|
| `desired` | 期望狀態 |
| `reported` | 裝置回報的狀態 |
| `delta` | 兩者不同的欄位 |
| `full`（預設） | 完整文件 |

`type` 為其他值時回應 400，沒有有效 token 時回應 401。

### `POST /shadow/update`

```json
{
  "type": "desired",
  "data": { "status": 1 }
}
```

`type` 只能是 `desired` 或 `reported`。`data` 會合併到現有狀態，沒有列出的欄位維持不變。
只有 `admin` 角色可以修改 `desired` 的 `permission`，其他角色會收到 403。

回應：

```json
{
  "message": "desired updated",
  "delta": { "status": 1 }
}
```

### 狀態文件

```json
{
  "state": {
    "desired": { "status": 0, "permission": 1 },
    "reported": { "status": 0, "permission": 1 }
  },
  "delta": {}
}
```

| 欄位 | 說明 |
|---|---|
| `status` | 繼電器狀態，1 為開 |
| `permission` | 地端操作權限，1 為允許 |
| `localper` | ESP32 回報的現場權限開關 |
| `localtime` | ESP32 回報時的伺服器時間（Unix 秒） |

檔案位置是 `shadow/shadow.json`，不存在時會自動建立。

## Auth API

程式在 `auth` 分支的 `src/main.py`，連接埠 6000。

| 方法 | 路徑 | 說明 |
|---|---|---|
| POST | `/login` | 以 `username`、`password` 登入，成功時設定 `token` Cookie；失敗回應 401 |
| GET | `/whoami` | 回傳目前的 `username` 與 `role`；未登入回應 401 |
| GET | `/servertime` | 回傳 `unixtime`，供前端與 ESP32 對時，不需要登入 |
