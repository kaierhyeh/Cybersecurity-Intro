# Twingate

> 原文：[Twingate.md](../wiki/Twingate.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

> 閱讀本頁前：[本專案必備的網路基礎](Networking-Basics-for-This-Project.md) 解釋了僅出站的 connector 怎麼還能被連上，[身分、機密與零信任基礎](Identity-Secrets-and-Zero-Trust-Basics.md) 解釋了群組、身分提供者（IdP）與逐資源存取。
> 補充頁：[CAH 中的 Twingate 服務帳號](../wiki/Twingate-Service-Accounts-in-CAH.md)（英文）說明本專案哪些地方使用服務帳號以及各自需要的方案等級。

Twingate 是本專案連進任何 Droplet 的唯一通道。這頁介紹它的四個核心元件、它們在 `stacks/10-access` 裡如何組裝，以及每個設計決策背後的原因。至於「為什麼不用 VPN」的完整論述，請見 [為什麼選 ZTNA 而非 VPN](Why-ZTNA-Not-a-VPN.md)。

## 四大組成元件

| 元件 | 執行位置 | 它做什麼 | 它不做什麼 |
|---|---|---|---|
| **Controller（控制器）** | Twingate 雲端 | 存放組態、把登入委派給身分提供者（IdP）、替 Client 與 Connector 簽發 ACL | 絕不經手你的資料流量 |
| **Client（用戶端）** | 你的筆電 | 幫你登入、取得簽章 ACL、只攔截該 ACL 清單上的位址流量、建立加密通道 | 不會路由任何未被分配的資源 |
| **Connector（連接器）** | 你的網路內（這裡是兩台 Droplet） | 主動維持連往 Controller 與 Relay 的出站連線、驗證每條 Client 連線並轉發至目標資源 | 不監聽任何公網連接埠 |
| **Relay（中繼站）** | Twingate 雲端 | 當點對點直連失敗時橋接 Client 與 Connector（類似 TURN 伺服器） | 不會終止解密或儲存加密連線內容 |

來源：[How Twingate works](https://www.twingate.com/docs/how-twingate-works)。

## `stacks/10-access` 實際建出什麼

![圖示：stacks/10-access 的 Twingate 與 DigitalOcean 元件關聯——一個 Remote network、一個 admins 群組、兩個單機 TCP 22 SSH 資源、兩組 Connector 與 Token 對應至兩台錯開維護時段的 Droplet 與防火牆](../wiki/images/twingate-diagram-1.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart TB
    subgraph tg["Twingate（以程式碼管理）"]
        site["遠端網路（Remote network / site）<br/>access-tor1"]:::ctrl
        grp["群組（Group）<br/>cah-tor1-admins"]:::ctrl
        ra["資源（Resource）<br/>cah-tor1-connector-a-ssh<br/>connector a 私網 IP，僅 TCP 22"]:::ctrl
        rb["資源（Resource）<br/>cah-tor1-connector-b-ssh<br/>connector b 私網 IP，僅 TCP 22"]:::ctrl
        tka["Connector + tokens a"]:::secret
        tkb["Connector + tokens b"]:::secret
    end
    subgraph doside["DigitalOcean"]
        da["droplet access-tor1-connector-a<br/>04:00 ET 重開，週日 04:30 更新"]:::cloud
        db["droplet access-tor1-connector-b<br/>05:00 ET 重開，週日 05:30 更新"]:::cloud
        fw["connector 防火牆<br/>tag cah-connector-tor1"]:::cloud
    end
    site --- tka --> da
    site --- tkb --> db
    grp --> ra
    grp --> rb
    ra -. "位址" .- da
    rb -. "位址" .- db
    fw --- da
    fw --- db

    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef secret fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

</details>

> **建議自行留存的截圖檢查：** Twingate 管理主控台的 Connectors 頁與 Resources 頁。
> 擷取內容：列出兩台 connector 的 Remote Network，以及逐主機、逐連接埠設定的 Resources 頁。
> 檢查重點：兩台 connector 狀態皆顯示為 Alive（依主控台版本用詞為準）、兩者位在同一個 Remote Network，且每個資源只指定單一位址與單一連接埠而非整個網段。
> 公開分享前務必遮蔽：網址列與頁首的 tenant 名稱、含主機名稱的 connector 命名、IP 位址與 CIDR 網段、群組成員姓名與 Email，以及任何對話框中顯示的 connector Token。

## 設計決策與理由

### 兩台 Connector，而不是一台

Twingate 建議每個遠端網路至少配置兩台運作中的 connector，避免單機停機就斷線。這在本專案裡格外重要，因為**連上 connector 的 SSH 本身就走 Twingate**：如果唯一的 connector 掛掉，唯一的入口也會跟著消失。兩台 `s-1vcpu-1gb` Droplet 每月 \$12（而不是 \$6），是帳單上最划算的保險。

此外，兩台的維護時間也刻意錯開：

- 各自只在系統更新需要時才重開機，時間錯開一小時：美東時間 04:00 與 05:00。
- 各自在週日、於自己的重開機時段後半小時更新 connector 套件：04:30 與 05:30。

確保永遠不會發生兩台同時重開機的窘境。

### 逐主機、逐連接埠建立資源，絕不開「整個 VPC」

只要寫一行就能建出一個開放 `10.78.0.0/24` 所有連接埠的資源，但那就只是多繞一圈重造一個傳統 VPN。這裡每個資源都嚴格鎖定單一私網 IP、僅允許 TCP 22、拒絕 UDP 且關閉 ICMP。未來 Stage 3 加入工作負載主機時，每項服務也都會有各自狹窄的獨立資源。

### 存取權由群組控管，且群組即程式碼

`twingate_group.admins` 從 Doppler（`ADMIN_USER_IDS`）讀入使用者 ID。這個 stack 會主動拒絕空的成員清單，避免萬一少設機密就建出一台誰都連不進去的主機。新增或移除存取權都走 Pull Request 加上 Spacelift 執行，與其他基礎設施變更一樣經過審查並留下紀錄。

### Remote Network（Site）由 OpenTofu 建立

早期版本曾要求手動先建好 site；現在則由 stack 自己建立 `access-<region>`，讓整個存取層都能從程式碼完整拆除與重建。如果你跟著實作，請先刪掉同名手動建立的 site，否則 apply 會撞名衝突。

### 從 Twingate 官方簽章 apt 套件庫安裝，不用 `setup.sh`

第一次建置時直接把 Twingate 的安裝腳本導進 `bash` 執行，結果兩台 connector 表面上都「安裝成功」，實際上既沒有設定檔、服務也沒起來，日誌卻還說一切正常（詳見 [踩坑與經驗教訓](Lessons-Learned.md)）。修正後的做法是：由 `cloud-init` 親自寫出 `/etc/twingate/connector.conf`（僅 root 可讀寫，權限 `0600`），驗證過鎖定的金鑰指紋後再從 `https://packages.twingate.com/apt/` 安裝 `twingate-connector`，並且只有在確認服務真正處於 `active` 狀態時才回報成功。

### 為什麼允許 connector a 用 SSH 連到 connector b

Twingate 可能會把連往 `connector b` 位址的連線交給 `connector a` 轉送。此時 `connector a` 會在 VPC 內部連向 `b` 的 TCP 22，而 DigitalOcean 防火牆也會過濾 VPC 內部流量。因此 connector 防火牆允許帶有 connector 標籤的 Droplet 之間雙向互通 TCP 22，其他來源一律拒絕。為什麼同時需要出站與入站規則，請見 [DigitalOcean 網路與防火牆](DigitalOcean-Network-and-Firewalls.md)。

## Connector 所需的出站連接埠

| 連接埠 | 用途 |
|---|---|
| TCP 443 | 連線至 Controller 與 Relay、下載系統套件 |
| TCP 80 | Ubuntu 套件鏡像站 |
| TCP 與 UDP 53 | DNS 查詢 |
| UDP 123 | 透過 `chrony` 進行 NTP 時間同步 |
| TCP 30000 到 31000 | Twingate Relay 中繼連線 |
| UDP 任意連接埠 | 與用戶端建立點對點（P2P）直連，依 Twingate 的 [出站白名單文件](https://help.twingate.com/articles/1198271128-allowlist-for-outbound-connections-to-twingate-infrastructure) |

全部皆為出站（Outbound）。來自網際網路的入站（Inbound）：**零**。

## Connector 遙測功能（預設關閉）

Connector 可以輸出自身日誌、暴露 Prometheus 指標並附加標籤。這些全都寫在主機上的 `/etc/twingate/connector.conf`，不在管理主控台或 Twingate provider 裡設定。兩個 stack 都用單一變數 `connector_telemetry` 開關，預設 `{}` 不做任何改動（完整調研與來源見 [Twingate connector 遙測調研筆記](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/superpowers/specs/2026-10-17-twingate-connector-telemetry-findings.md)（英文），2026-10-16 查閱）。

| 設定項 | `connector.conf` 對應設定 | 是否經 Twingate 官方文件驗證 |
|---|---|---|
| `log_level` | `TWINGATE_LOG_LEVEL=3, 4, 5 或 7` | 是。3 為預設，7 為極為詳細的 DEBUG。沒有日誌格式設定。 |
| `connection_logs` | `TWINGATE_LOG_ANALYTICS=v3` | 是（systemd 環境）。每次連線輸出一筆 JSON 至 stdout（寫入 `journalctl -u twingate-connector`），前綴為 `ANALYTICS `，內含使用者 Email、用戶端 IP 與城市。 |
| `metrics_port` | `TWINGATE_METRICS_PORT=<port>` | 是（需 connector v1.80.0 以上）。以明文 HTTP 暴露 `/metrics`，**無身分驗證**，且監聽在哪張網卡上**官方未記載**。 |
| `labels` | `TWINGATE_LABEL_<KEY>=<value>` | 機制有記載，但未在查閱的 systemd 設定頁示範用法；首次 apply 後請到主控台核對。 |
| `status_updates_enabled` | 無（為 provider 屬性） | 是，見於 provider schema。預設為 `true`（與現有線上 connector 相同）；未設定時程式碼不會傳送。 |

Connector 沒有健康檢查 HTTP 連接埠；檢查必須在主機上執行 `twingate-connectorctl health`，且它只證明服務程序正在跑，不保證已經連上 Twingate。

開啟前四項任一設定都會改變 `user_data`，因此 plan 會顯示**重建替換（replace）** Droplet，而非原地更新。請務必搭配 `connector_telemetry_instances` 逐台滾動替換：先設 `["a"]`、apply、透過 Twingate SSH 確認新機正常，再改為 `["a", "b"]`（後續若要修改已啟用的設定，把舊值放進 `connector_telemetry_previous` 讓還沒換的那台保持原設定；見 [端對端追蹤一次變更](../wiki/Trace-One-Change-End-to-End.md)（英文）變體 C）。變數留空時預期不會產生變更，但範本雜湊無法證明線上 plan，apply 前務必核對 Spacelift 的 plan。Labels 會直接顯示在管理主控台，**絕不可放入機密**。此設定不會自動開任何防火牆埠；若要從其他主機抓指標，需另行加上來源標籤規則（`inbound_from_other_tags`）、connector 標籤規則與 Twingate 資源，並且因無法指定綁定位址，應視同防火牆放行範圍內皆可存取。

## 接受的風險：Connector Tokens

Connector 的 access token 與 refresh token 會落在兩個地方：OpenTofu state（存於 Spacelift）以及 Droplet 的 `cloud-init` `user-data`。它們都標記為 `sensitive`、每把 Token 只屬於單一台 connector 且可隨時撤銷，並已寫好輪換步驟。尚未收尾的待辦項目是：目前 Droplet 上的任何程序都能從 metadata 端點 `169.254.169.254` 讀到 `user-data`，將其鎖定僅限 root 讀取已列入清單，詳見 [威脅模型（Threat Model）](Threat-Model.md)。

## 如何輪換 Connector Token

透過 Spacelift 的 `replace` 選項，一次替換一台：`module.connector_a.module.bootstrap.twingate_connector_tokens.this`（或 `connector_b`；Token 已移入共用的 bootstrap 模組，套用該變更後舊資源位址便不再存在）。由於 Token 寫在 `user-data` 中，該台 Droplet 會被重建並可能拿到新的私網 IP，但它的 SSH 資源會自動跟隨新位址更新；過程中另一台 connector 會持續維持連線不中斷。

## 自行驗證步驟

1. 在 Twingate 管理主控台的 `access-tor1` 下，兩台 connector 皆顯示在線（online）。
2. 開啟 Twingate client 後，對兩台皆能成功執行 `ssh cah-admin@<私網 IP>`。
3. 從 Twingate 以外的任何位置執行 `nmap -Pn -p 22,80,443 <公網 IP>`，所有連接埠皆回報 `filtered`。（只掃描你自己的 Droplet，切勿掃描他人主機。）

下一篇：[DigitalOcean 網路與防火牆](DigitalOcean-Network-and-Firewalls.md)（核心路徑第 13 步）。
