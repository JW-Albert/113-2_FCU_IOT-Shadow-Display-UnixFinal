# 部署

原始部署環境是 Debian 12 加 Apache2。這份流程依各分支的程式與設定整理，在這次文件整理中沒有完整重跑。

## 取得程式

各元件在不同分支，分別放到獨立目錄：

```bash
git clone https://github.com/JW-Albert/113-2_FCU_IOT-Shadow-Display-UnixFinal.git iot-shadow
cd iot-shadow
git worktree add ../shadow origin/Shadow
git worktree add ../auth origin/auth
git worktree add ../frontend origin/frontend
git worktree add ../gateway origin/LocalGateway_ESP-32S
cd ..
```

以下指令都從包含這些目錄的上層執行。

## 部署前的設定

部署前，每個元件都要設定自己的值：

- Shadow 與 Auth 服務：帳號、密碼與 token，兩邊的 token 需相同
- 前端頁面：API 網址
- `frontend/apache2/` 的設定檔：網域與憑證路徑
- ESP32 韌體：WiFi、API 網址與裝置 token

填入憑證後的檔案不要提交到公開 repo。

## 後端

```bash
python3 -m venv venv
venv/bin/pip install flask
venv/bin/python shadow/src/main.py
```

在另一個終端機啟動登入服務：

```bash
venv/bin/python auth/src/main.py
```

兩個服務會監聽所有網路介面，請用防火牆阻擋外部直接連線 5000 與 6000，只讓 Apache 轉送。

## 前端與 Apache

```bash
sudo apt install apache2
sudo a2enmod proxy proxy_http ssl
sudo cp frontend/index.html frontend/login.html frontend/LED.jpg /var/www/html/
```

在 HTTPS 虛擬主機中加入轉送規則，完整範例在 `frontend` 分支的 `apache2/`：

```apache
ProxyPreserveHost On
ProxyPass "/api/" "http://127.0.0.1:5000/"
ProxyPassReverse "/api/" "http://127.0.0.1:5000/"
ProxyPass "/authapi/" "http://127.0.0.1:6000/"
ProxyPassReverse "/authapi/" "http://127.0.0.1:6000/"
```

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

開啟 `https://<你的網域>/login.html` 登入。

## ESP32

需要 [PlatformIO](https://platformio.org/install) 與 ESP32 開發板。

| GPIO | 用途 |
|---|---|
| 36 | 雲端模式開關（輸入） |
| 39 | 現場權限開關（輸入） |
| 34 | 現場控制開關（輸入） |
| 4 | 繼電器（輸出） |

GPIO 34、36、39 沒有內建上拉電阻，開關需要外接上拉或下拉電阻。

```bash
cd gateway
pio run -t upload
pio device monitor
```

序列埠速率是 115200。

## 沒有硬體時

`local_gateway_simulater` 分支的 `src/main.py` 會定期讀取 `delta` 並回報完成。執行前先把檔案內的網址與 token 改成自己的設定，並安裝 `requests`。
