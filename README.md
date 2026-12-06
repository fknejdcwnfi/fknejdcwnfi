# 個人 VPN 服務入口

這個頁面彙整日本與洛杉磯兩台彼此獨立的個人 VPN 伺服器。每台伺服器有自己的設備、訂閱、運行監測與維護記錄。

日常最簡單的方式是先連接 Tailscale，打開自己的設備頁，複製該設備的「公網訂閱」，再匯入 Mihomo 相容客戶端。之後更新訂閱和連線時不必保持 Tailscale。日常使用建議選 **Rule／規則模式**。

## 平板與客戶端選擇

| 平板系統 | 可用客戶端 | 注意 |
|---|---|---|
| HarmonyOS NEXT（5/6/7） | ClashBox（HAP） | 只支援 HarmonyOS NEXT；FlClash APK 不能安裝。Tailscale 沒有官方 HarmonyOS NEXT 客戶端，請先在電腦或手機取得公網訂閱／離線 YAML，再傳到平板。 |
| HarmonyOS 4.x / EMUI（Android 相容） | FlClash（APK） | 需授予 VPN 權限；建議 0.9.4 以上（mihomo 1.19.34）。 |
| Android | FlClash | 建議 0.9.4 以上；ClashBox 只適用 HarmonyOS NEXT。 |

REALITY 節點需要客戶端支援 `xtls-rprx-vision` 與 `X25519MLKEM768`（mihomo 1.19.9 以上），並使用 `chrome` fingerprint。ClashBox 建議 2.1.0 以上（mihomo 1.19.30）；較舊版本請只使用 WebSocket／Funnel 節點。若 REALITY 連不上，請保留 WS 節點作為回退，不要刪除。

## 快速入口

| 區域 | 設備與訂閱頁 | 面板入口 | 公網健康 |
|---|---|---|---|
| 日本 | [設備頁](http://azure-vpn.tailf2762b.ts.net:8080/) · [Tailnet IP 備用](http://100.70.179.5:8080/) | [簡體中文面板](http://azure-vpn.tailf2762b.ts.net:8080/panel-zh) · [IP 備用](http://100.70.179.5:8080/panel-zh) | [Dot /healthz](https://azure-vpn.tailf2762b.ts.net:8443/healthz) · [狀態頁](https://azure-vpn.tailf2762b.ts.net:8443/health) |
| 洛杉磯 | [設備頁](http://cloudcone-us-01.tailf2762b.ts.net:8080/) · [Tailnet IP 備用](http://100.72.101.126:8080/) | [簡體中文面板](http://cloudcone-us-01.tailf2762b.ts.net:8080/panel-zh) · [IP 備用](http://100.72.101.126:8080/panel-zh) | [Dot /healthz](https://cloudcone-us-01.tailf2762b.ts.net:8443/healthz) · [狀態頁](https://cloudcone-us-01.tailf2762b.ts.net:8443/health) |

**管理頁、設備頁、面板、訂閱索引和 YAML 下載只限獲授權的 Tailscale 設備。** 開啟前要先登入同一 Tailnet，並符合其 ACL 規則。MagicDNS 無法解析時，可使用同一列的 Tailnet IP 備用入口。控制面板仍需輸入面板帳號密碼。

## 訂閱連結

每台設備都有自己的 token。設備頁會提供可複製的完整訂閱、離線 YAML 及二維碼。README 只列地址格式，不放任何真實 token。

| 伺服器 | 公網訂閱格式 | 備用入口 |
|---|---|---|
| 日本 | `https://azure-vpn.tailf2762b.ts.net:8443/s/<該設備的token>`（中國大陸實測可用；Tailscale Funnel，約 1.8–2.8 Mbps） | `https://azure-vpn.tailf2762b.ts.net/s/<該設備的token>`（標準 443；部分網路被阻斷） |
| 洛杉磯 | `https://cloudcone-us-01.tailf2762b.ts.net:8443/s/<該設備的token>` | 目前僅 8443；若 8443 被阻擋，請在已連 Tailnet 的裝置下載離線 YAML 再傳到平板。洛杉磯公網目前只有 REALITY 443 一個節點，沒有 WS 回退。 |

公網訂閱的持有者可以在不連接 Tailscale 的情況下更新該設備配置並連線。每個設備的 token 相當於該設備的訂閱憑據。請勿把完整訂閱、二維碼、導出的 YAML、UUID 或面板密碼提交到 GitHub、聊天或截圖中。若 token 洩露，請在控制面板停用相應設備並按運維手冊重新發布。

公網訂閱回應目前不含 `profile-update-interval` 或 `Subscription-Userinfo`；請在客戶端設定每日更新（FlClash 預設 24 小時），或手動更新。若 URL 匯入失敗（ClashBox 在 HarmonyOS 6/7 有相關回報），請改用裝置頁下載的離線 YAML。

## 三種連線模式

| 模式 | 流量路徑 | 使用場景 |
|---|---|---|
| **Rule／規則** | Tailnet、區域網路與指定直連規則直接連線，其餘依 PROXY 規則選路。 | 日常預設模式 |
| **Global／全局** | 忽略普通分流規則，透過 GLOBAL 選擇節點或 AUTO。 | 需要全部流量走代理時 |
| **Direct／直連** | 不經 VPN 節點。 | 對照測速或排查直連網路 |

日本公網的 AUTO 目前依序使用 Funnel 8443、Funnel 443、SNI-WS 和 REALITY。實測中國大陸到日本公網 IP 的 443/8443/2053/2096/80 全部逾時，只有 Tailscale Funnel 8443 可用，吞吐約 1.8–2.8 Mbps，適合穩定回退而非高速。**中國大陸設備若需要速度，請優先使用洛杉磯公網訂閱**；日本公網保留給可直連 443 的網路或 Tailnet 設備。洛杉磯設備頁提供內網與公網兩種訂閱，手機或沒有 Tailnet 路由的設備請匯入公網訂閱。

日本內網（Tailnet）訂閱現在使用 `100.70.179.5:9443` 的 L4 直連（保留 REALITY），實測約 **11.5–12.1 Mbps**，比原本 443 Funnel 路徑（1–3 Mbps）快；公網 9443 不對外開放。**Tailnet 訂閱只給已連 Tailscale 的裝置**；沒有 Tailscale 的平板／手機請用公網訂閱。洛杉磯的內網節點使用 `100.72.101.126:443`，公網訂閱仍為 Funnel 8443。

在 Global 模式下，客戶端會忽略一般分流規則。若電腦需要在 Global 模式同時開啟 Tailnet 管理頁，請在系統代理或 TUN 設定中為 Tailnet 網段及管理域名建立直連例外。手機和平板最簡單的方式仍是規則模式並匯入公網訂閱。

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
3. ClashBox：設定 → 背景運行 → 開啟「模擬畫中畫」與核心恢復；保持通知／實況窗；若原生應用未被代理，於「設定 → 內核」選 `mihomo`。
4. 若 VPN 圖示仍亮但新請求失敗：停止再啟動 VPN（ClashBox 上游 issue #158）。
5. FlClash 沒有內建 watchdog（上游 #2374）；睡眠後斷線需手動重連。
6. URL 匯入失敗時，改用設備頁下載的離線 YAML（ClashBox 在 HarmonyOS 6/7 有相關回報）。

HarmonyOS 的背景執行與 VPN 核心生命週期仍需在實際平板上驗證；本頁的伺服器修正不能替代實機測試。

## 公網狀態與監測

Dot 的 /healthz 不需要訂閱 token。只有當伺服器最近的授權訂閱探測及代理資料路徑正常時才返回 200 ok；探測失敗、資料缺失或已過期時返回 503 unavailable。網站只公布整體狀態，不顯示設備、token、客戶端配置或管理資料。

兩台伺服器彼此每五分鐘檢查對方的公開健康入口。洛杉磯觀察日本 443 和 8443，並逐個檢查所公布的 IPv4；日本觀察洛杉磯 8443。站內與跨站樣本分別保存，年度驗收會區分觀察方向、端口、失敗和未知結果。

短期成功樣本不等於長期零中斷證明。長期結果和可用性窗口請看各伺服器的服務文件與部署記錄。

## 專案與運維文件

日本和洛杉磯的程式碼倉庫為私有倉庫，檢視程式碼與維運文件需要 GitHub 倉庫權限。設備頁、面板和訂閱索引依 Tailscale ACL 授權，不要求裝置另行登入 GitHub。以下連結指向私有倉庫，公開讀者會看到 404。

- [日本伺服器：設備、訂閱與運維說明](https://github.com/fknejdcwnfi/vpn)
- [洛杉磯伺服器：設備、訂閱與運維說明](https://github.com/fknejdcwnfi/VPN_US)
- [日本伺服器年度驗收與恢復手冊](https://github.com/fknejdcwnfi/vpn/blob/main/docs/06-RECOVERY.md)
- [洛杉磯伺服器性能與驗收紀錄](https://github.com/fknejdcwnfi/VPN_US/blob/main/docs/PERFORMANCE.md)

兩台伺服器的服務、設備身份、訂閱 token 和部署各自獨立。使用者從本頁只需要選擇區域，再從對應設備頁取得自己的訂閱。
