# 個人 VPN 服務入口

這個頁面彙整日本與洛杉磯兩台彼此獨立的個人 VPN 伺服器。每台伺服器有自己的設備、訂閱、運行監測與維護記錄。

日常最簡單的方式是先連接 Tailscale，打開自己的設備頁，複製該設備的「公網訂閱」，再匯入 Mihomo 相容客戶端。之後更新訂閱和連線時不必保持 Tailscale。日常使用建議選 **Rule／規則模式**。

兩站的設備頁都先顯示「複製公網訂閱」。**用手機或平板掃碼時，展開「連結與掃碼匯入」，掃第一張「公網訂閱」二維碼。** 點二維碼可開啟原圖。想手動複製時，請先展開「顯示完整連結」，避免把含省略號的預覽貼進客戶端。

## 平板與客戶端選擇

| 平板系統 | 可用客戶端 | 注意 |
|---|---|---|
| 原生 HarmonyOS NEXT | ClashBox（HAP） | 從已連上 Tailnet 的裝置取得公網訂閱或離線 YAML，再傳到平板。 [Tailscale 官方支援狀態](https://github.com/tailscale/tailscale/issues/12728) |
| Android、可執行 Android App 的 HarmonyOS／EMUI | FlClash（APK） | 匯入公網訂閱並授予系統 VPN 權限。 [FlClash 發布頁](https://github.com/concord-net/FlClash/releases) |
| 電腦及其他手機、平板 | 相容的 VPN 客戶端 | 確認客戶端支援 Mihomo YAML 和節點的 VLESS 傳輸方式。已連上 Tailnet 的電腦可選內網訂閱。 |

REALITY 節點需要客戶端支援配置中的 `xtls-rprx-vision`、REALITY 和 `chrome` 指紋。若客戶端支援日本的 WebSocket 節點，可以在日本公網訂閱中選它排查相容性。洛杉磯公網節點需要支援 REALITY。 [ClashBox 發布頁](https://github.com/xiaobaigroup/ClashBox/releases)

## 快速入口

| 區域 | 設備與訂閱頁 | 面板入口 | 公網健康 |
|---|---|---|---|
| 日本 | [設備頁](http://azure-vpn.tailf2762b.ts.net:8080/) · [Tailnet IP 備用](http://100.70.179.5:8080/) | [簡體中文面板](http://azure-vpn.tailf2762b.ts.net:8080/panel-zh) · [IP 備用](http://100.70.179.5:8080/panel-zh) | [Dot /healthz](https://azure-vpn.tailf2762b.ts.net:8443/healthz) · [狀態頁](https://azure-vpn.tailf2762b.ts.net:8443/health) |
| 洛杉磯 | [設備頁](http://cloudcone-us-01.tailf2762b.ts.net:8080/) · [Tailnet IP 備用](http://100.72.101.126:8080/) | [簡體中文面板](http://cloudcone-us-01.tailf2762b.ts.net:8080/panel-zh) · [IP 備用](http://100.72.101.126:8080/panel-zh) | [Dot /healthz](https://cloudcone-us-01.tailf2762b.ts.net:8443/healthz) · [狀態頁](https://cloudcone-us-01.tailf2762b.ts.net:8443/health) |

**設備頁和控制面板只走 Tailscale 內網。** 設備頁會逐次核對你的 Tailscale 登入帳號是否在該站的授權清單內。面板還需輸入面板帳號密碼。MagicDNS 無法解析時，可使用同一列的 Tailnet IP 備用入口。公網訂閱持有者只能取得對應的設備配置。

> **內網訂閱與面板只走 Tailnet 直連。** 若客戶端開啟「使用 Clash 代理更新」或全域模式，Tailnet 位址會被伺服器按私網目標拒絕並回傳 `502 Bad Gateway`；請關閉代理更新，或把 `100.64.0.0/10` 與 `*.ts.net` 加入繞過，或改用公網訂閱。

> **兩站共用相同的群組名稱。** `PROXY` 和 `GLOBAL` 都預設選擇 `AUTO`，也能手動選節點。若客戶端保留了先前的 `DIRECT` 選擇，更新後請在使用中的群組改選 `AUTO`。

## 訂閱連結

每台設備都有自己的 token。設備頁會提供可複製的完整訂閱、離線 YAML 及二維碼。README 只列地址格式，不放任何真實 token。

| 伺服器 | 公網訂閱格式 | 備用入口 |
|---|---|---|
| 日本 | `https://azure-vpn.tailf2762b.ts.net:8443/s/<該設備的token>`（推薦入口） | `https://azure-vpn.tailf2762b.ts.net/s/<該設備的token>`（同一令牌的標準 HTTPS 443 備用入口） |
| 洛杉磯 | `https://cloudcone-us-01.tailf2762b.ts.net:8443/s/<該設備的token>` | 目前僅 8443；若 8443 被阻擋，請在已連 Tailnet 的裝置下載離線 YAML 再傳到平板。洛杉磯公網目前只有 REALITY 443 一個節點，沒有 WS 回退。 |

公網訂閱的持有者可以在不連接 Tailscale 的情況下更新該設備配置並連線。每個設備的 token 相當於該設備的訂閱憑據。請勿把完整訂閱、二維碼、導出的 YAML、UUID 或面板密碼提交到 GitHub、聊天或截圖中。若 token 洩露，請在控制面板停用相應設備並按運維手冊重新發布。

公網訂閱回應目前不含 `profile-update-interval` 或 `Subscription-Userinfo`；請在客戶端設定每日更新（FlClash 預設 24 小時），或手動更新。若 URL 匯入失敗（ClashBox 在 HarmonyOS 6/7 有相關回報），請改用裝置頁下載的離線 YAML。

## 三種連線模式

| 模式 | 流量路徑 | 使用場景 |
|---|---|---|
| **Rule／規則** | Tailnet、區域網路與指定直連規則直接連線，其餘依 PROXY 規則選路。 | 日常預設模式 |
| **Global／全局** | 忽略普通分流規則，透過 GLOBAL 選擇節點或 AUTO。 | 需要全部流量走代理時 |
| **Direct／直連** | 不經 VPN 節點。 | 對照測速或排查直連網路 |

日本公網的 AUTO 依序測試 Funnel 8443、Funnel 443、SNI-WS 和 REALITY。手機或沒有 Tailnet 路由的設備請匯入公網訂閱。若日本公網入口在你目前的網路上偏慢，可以選擇洛杉磯公網訂閱。兩站保有各自的設備與訂閱。

日本內網訂閱與原生 `:2096` 網址都使用 `100.70.179.5:9443`。舊網址直接刷新即可，原設備身份會保留。洛杉磯內網訂閱提供公網和 Tailnet 兩個節點，其中 Tailnet 節點使用 `100.72.101.126:443`。洛杉磯如曾從舊的命令列提示複製 `:2096` Clash 網址，請到原設備卡片點「複製內網訂閱」，無需新增設備。

**看到 `-TS` 報錯時**，先檢查這台設備的 Tailscale 是否在線。沒有 Tailscale 的手機和平板直接選公網訂閱，更新後切回 `AUTO`。若公網和內網都能更新，但鎖屏後斷流，請看下方的[華為平板鎖屏排查](#華為平板鎖屏排查)。

兩站的 Mihomo 訂閱已內建 `10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16` 和 `100.64.0.0/10` 的 `DIRECT` 規則。使用 **Rule／規則模式**時，支援這些規則的客戶端匯入後即可套用，無需逐一新增四個地址。Global 會略過 YAML 的一般分流規則。如需同時維護 Tailnet 管理頁，可暫時切回規則模式，或用客戶端支援的系統代理或 TUN 例外。 [Mihomo 路由規則](https://wiki.metacubex.one/en/config/rules/)

## 開始使用

1. 在裝置上安裝並登入 Tailscale，確認它加入本帳號的 Tailnet 並獲准訪問管理頁。HarmonyOS NEXT 平板沒有官方 Tailscale 客戶端；請改在已連 Tailnet 的電腦或手機完成此步，取得公網訂閱或離線 YAML 後再傳到平板。不要在平板安裝來源不明的 Tailscale 替代品。
2. 打開相應區域的設備頁，找到自己的設備卡片。
3. 複製「公網訂閱」並在 Mihomo 相容客戶端新增為遠端訂閱。已連接 Tailscale 的電腦可選用內網訂閱。日本的內網訂閱使用 Tailnet 9443 直連（需已連 Tailscale），洛杉磯的內網訂閱同時提供公網節點與 Tailnet 節點。請勿把 Windows Clash Verge 的 `R*.yaml` 直接傳到平板；那些檔案含 Tailnet 節點（`100.70.179.5` / `100.72.101.126`），平板沒有 Tailnet 路由時會失敗。
4. 更新一次訂閱，選擇 Rule。確認能發起新的 HTTPS 請求，再判斷出口和速度。

若首頁在電腦上打不開，先確認 Tailscale 狀態與 ACL。Windows 啟用 MagicDNS 時使用完整域名；WSL 或非 Tailscale DNS 可能把 .ts.net 解析到 Funnel 公網 IP，管理頁仍須改用表格中的 Tailnet IP。

## 華為平板鎖屏排查

若 VPN 圖示仍顯示連線，但平板切到背景或鎖屏後新網路請求失敗，請先依下列清單處理；更完整的私有版說明在[華為平板鎖屏對照](https://github.com/fknejdcwnfi/vpn/blob/main/docs/HUAWEI-LOCKSCREEN.md)（私有倉庫，需 GitHub 權限）。

1. 只保留一個 VPN 客戶端（ClashBox、FlClash、Tailscale 不要同時搶占系統 VPN）。
2. 華為設定 → 電池 → 應用啟動 → 手動管理：自啟動、關聯啟動、背景活動全開；電池優化改為「不受限制」。
3. ClashBox：在目前版本支援時開啟「背景運行／模擬畫中畫」。若仍會斷流，再對照測試前台核心模式。 [ClashBox 使用說明](https://github.com/xiaobaigroup/ClashBox/blob/main/README_en.md)
4. 用同一 Wi-Fi、同一個公網節點，在前台及鎖屏 5、15、30 分鐘後分別發起新的 HTTPS 請求。若 VPN 圖示仍亮但請求失敗，重連後再測，並記下故障時間。 [ClashBox 鎖屏斷流回報](https://github.com/xiaobaigroup/ClashBox/issues/158)
5. URL 匯入失敗時，改用設備頁下載的公網 YAML。離線檔案需重新下載才能更新。

HarmonyOS 的背景執行與 VPN 核心生命週期仍需在實際平板上驗證；本頁的伺服器修正不能替代實機測試。

## 公網狀態與監測

Dot 可對兩個 `/healthz` 各自設定 HTTPS GET，每 60 秒檢查一次，將 `200 ok` 記為正常，連續三次失敗時告警，恢復 `200` 時更新。網址無需訂閱 token。只有最近的授權訂閱及代理路徑探測均正常時才返回 `200 ok`。探測失敗、資料缺失或已過期時返回 `503 unavailable`。瀏覽器可使用表中的 `/health` 查看整體狀態。

兩台伺服器每五分鐘檢查對方的公網健康入口。洛杉磯觀察日本 443 和 8443，日本觀察洛杉磯 8443，各自逐一測試已公布的 IPv4。洛杉磯站內探測失敗會先記錄結果，15 秒後再完整檢查一次。年度紀錄會保留首次失敗和各個入口的未知結果。

洛杉磯也會核對每份公網配置與發布清單，內容不符時停止分發相應配置。兩站的 `/healthz` 都只回傳狀態，不需要提交訂閱網址。Dot 每分鐘輪詢可以較早發現入口失聯，後端代理檢查有自己的取樣週期。看到綠色狀態時，仍需在實際使用的網路與設備上確認連線。

短期成功樣本不等於長期零中斷證明。長期結果和可用性窗口請看各伺服器的服務文件與部署記錄。

## 專案與運維文件

日本和洛杉磯的程式碼倉庫為私有倉庫，檢視程式碼與維運文件需要 GitHub 倉庫權限。設備頁、面板和訂閱索引依 Tailscale ACL 授權，不要求裝置另行登入 GitHub。以下連結指向私有倉庫，公開讀者會看到 404。

- [日本伺服器：設備、訂閱與運維說明](https://github.com/fknejdcwnfi/vpn)
- [洛杉磯伺服器：設備、訂閱與運維說明](https://github.com/fknejdcwnfi/VPN_US)
- [日本伺服器年度驗收與恢復手冊](https://github.com/fknejdcwnfi/vpn/blob/main/docs/06-RECOVERY.md)
- [洛杉磯伺服器性能與驗收紀錄](https://github.com/fknejdcwnfi/VPN_US/blob/main/docs/PERFORMANCE.md)

兩台伺服器的服務、設備身份、訂閱 token 和部署各自獨立。使用者從本頁只需要選擇區域，再從對應設備頁取得自己的訂閱。
