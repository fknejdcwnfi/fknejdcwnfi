# 個人 VPN 服務入口

這個頁面彙整日本與洛杉磯兩台彼此獨立的個人 VPN 伺服器。每台伺服器有自己的設備、訂閱、運行監測與維護記錄。

日常最簡單的方式是先連接 Tailscale，打開自己的設備頁，複製該設備的「公網訂閱」，再匯入 Mihomo 相容客戶端。之後更新訂閱和連線時不必保持 Tailscale。日常使用建議選 **Rule／規則模式**。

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
| 日本 | `https://azure-vpn.tailf2762b.ts.net/s/<該設備的token>`（標準 HTTPS 443） | `https://azure-vpn.tailf2762b.ts.net:8443/s/<該設備的token>` |
| 洛杉磯 | `https://cloudcone-us-01.tailf2762b.ts.net:8443/s/<該設備的token>` | 使用設備頁顯示的公網訂閱 |

公網訂閱的持有者可以在不連接 Tailscale 的情況下更新該設備配置並連線。每個設備的 token 相當於該設備的訂閱憑據。請勿把完整訂閱、二維碼、導出的 YAML、UUID 或面板密碼提交到 GitHub、聊天或截圖中。若 token 洩露，請在控制面板停用相應設備並按運維手冊重新發布。

## 三種連線模式

| 模式 | 流量路徑 | 使用場景 |
|---|---|---|
| **Rule／規則** | Tailnet、區域網路與指定直連規則直接連線，其餘依 PROXY 規則選路。 | 日常預設模式 |
| **Global／全局** | 忽略普通分流規則，透過 GLOBAL 選擇節點或 AUTO。 | 需要全部流量走代理時 |
| **Direct／直連** | 不經 VPN 節點。 | 對照測速或排查直連網路 |

在日本的公網訂閱中，具備 WebSocket 回退的設備可在 AUTO 組依序使用 Funnel 443、Funnel 8443、SNI-WS 和 REALITY。入口是否可達仍受裝置所在網路影響。有限流量配額設備依伺服器設定使用面板計量的 REALITY 節點。洛杉磯設備頁提供內網與公網兩種訂閱，手機或沒有 Tailnet 路由的設備請匯入公網訂閱。

在 Global 模式下，客戶端會忽略一般分流規則。若電腦需要在 Global 模式同時開啟 Tailnet 管理頁，請在系統代理或 TUN 設定中為 Tailnet 網段及管理域名建立直連例外。手機和平板最簡單的方式仍是規則模式並匯入公網訂閱。

## 開始使用

1. 在裝置上安裝並登入 Tailscale，確認它加入本帳號的 Tailnet 並獲准訪問管理頁。
2. 打開相應區域的設備頁，找到自己的設備卡片。
3. 複製「公網訂閱」並在 Mihomo 相容客戶端新增為遠端訂閱。已連接 Tailscale 的電腦可選用內網訂閱。日本的內網訂閱使用 Tailnet 節點，洛杉磯的內網訂閱同時提供公網節點與 Tailnet 節點。
4. 更新一次訂閱，選擇 Rule。確認能發起新的 HTTPS 請求，再判斷出口和速度。

若首頁在電腦上打不開，先確認 Tailscale 狀態與 ACL。Windows 啟用 MagicDNS 時使用完整域名；WSL 或非 Tailscale DNS 可能把 .ts.net 解析到 Funnel 公網 IP，管理頁仍須改用表格中的 Tailnet IP。

## 華為平板鎖屏排查

若 VPN 圖示仍顯示連線，但平板切到背景或鎖屏後新網路請求失敗，請依[華為平板鎖屏對照](https://github.com/fknejdcwnfi/vpn/blob/main/docs/HUAWEI-LOCKSCREEN.md)檢查實際數據請求。只保留一個正在運行的 VPN 客戶端，不要讓 ClashBox、FlClash 或 Tailscale 同時搶占系統 VPN。HarmonyOS 的背景執行與 VPN 核心生命週期仍需在實際平板上驗證。

## 公網狀態與監測

Dot 的 /healthz 不需要訂閱 token。只有當伺服器最近的授權訂閱探測及代理資料路徑正常時才返回 200 ok；探測失敗、資料缺失或已過期時返回 503 unavailable。網站只公布整體狀態，不顯示設備、token、客戶端配置或管理資料。

兩台伺服器彼此每五分鐘檢查對方的公開健康入口。洛杉磯觀察日本 443 和 8443，並逐個檢查所公布的 IPv4；日本觀察洛杉磯 8443。站內與跨站樣本分別保存，年度驗收會區分觀察方向、端口、失敗和未知結果。

短期成功樣本不等於長期零中斷證明。長期結果和可用性窗口請看各伺服器的服務文件與部署記錄。

## 專案與運維文件

日本和洛杉磯的程式碼倉庫為私有倉庫，檢視程式碼與維運文件需要 GitHub 倉庫權限。設備頁、面板和訂閱索引依 Tailscale ACL 授權，不要求裝置另行登入 GitHub。

- [日本伺服器：設備、訂閱與運維說明](https://github.com/fknejdcwnfi/vpn)
- [洛杉磯伺服器：設備、訂閱與運維說明](https://github.com/fknejdcwnfi/VPN_US)
- [日本伺服器年度驗收與恢復手冊](https://github.com/fknejdcwnfi/vpn/blob/main/docs/06-RECOVERY.md)
- [洛杉磯伺服器性能與驗收紀錄](https://github.com/fknejdcwnfi/VPN_US/blob/main/docs/PERFORMANCE.md)

兩台伺服器的服務、設備身份、訂閱 token 和部署各自獨立。使用者從本頁只需要選擇區域，再從對應設備頁取得自己的訂閱。
