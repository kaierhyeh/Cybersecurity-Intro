# 架構概覽（Architecture overview）

> 原文：[Architecture-Overview.md](../wiki/Architecture-Overview.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

> 對雲端、網路或基礎設施即程式碼（IaC）還不熟？請先讀 [新手從這裡開始](Start-Here-If-You-Are-New.md)；這頁預設你已經掌握那些頁面教過的詞彙。

這套架構有兩個平面，在腦中把它們分開，後面的一切都會變得很清楚：

- **資料平面（Data Plane）**：負責「人（以及未來的服務）如何連到主機」，透過 Twingate 運作。
- **控制平面（Control Plane）**：負責「基礎設施本身如何被建立與修改」，透過 GitHub、Spacelift、Doppler 以及兩家雲端服務的 API 運作。

無論哪一個平面，**都不需要在任何 Droplet 上開啟半個公網入站連接埠（inbound port）**。

## 一張圖看懂全貌

![圖示：整體架構全貌——包含操作者端、控制平面（GitHub/CI/Spacelift/Doppler）、Provider APIs 與資料平面（Twingate 與 DigitalOcean VPC）](../wiki/images/architecture-overview-diagram-1.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart TB
    subgraph operator["操作者端（Operator side）"]
        dev["筆電<br/>git + Twingate client"]:::you
    end

    subgraph control["控制平面（Control plane）：變更基礎設施"]
        gh["GitHub repo<br/>(公開)"]:::ctrl
        ci["GitHub Actions<br/>fmt, validate, tofu test,<br/>成本閘道, 掃描器"]:::ctrl
        sl["Spacelift<br/>stacks 00 與 10，<br/>保管 OpenTofu state"]:::ctrl
        dp["Doppler<br/>專案 clouds-against-humanity，<br/>環境 prd"]:::secret
    end

    subgraph apis["供應商 API（Provider APIs）"]
        doapi["DigitalOcean API"]:::cloud
        tgapi["Twingate API"]:::ctrl
    end

    subgraph dataplane["資料平面（Data plane）：連線到主機"]
        tgc["Twingate controller<br/>身分驗證 + 簽章 ACL"]:::ctrl
        relay["Twingate relays<br/>(僅作備援路徑)"]:::ctrl
        subgraph vpc["DigitalOcean VPC 10.78.0.0/24 (tor1)"]
            ca["access-tor1-connector-a"]:::cloud
            cb["access-tor1-connector-b"]:::cloud
        end
    end

    internet["公開網際網路<br/>掃描器、機器人、所有人"]:::ext

    dev -- "push 分支、開 PR" --> gh
    gh -- "每個 PR 與 push" --> ci
    gh -- "PR：套用 push policy 不執行（付費方案）<br/>main：若變更觸及該 stack 則觸發 tracked run" --> sl
    sl -- "唯讀服務 Token" --> dp
    dp -- "依名稱抓取機密，並遮罩" --> sl
    sl -- "先 plan，經人工確認後再 apply" --> doapi
    sl --> tgapi

    dev -- "1. 登入、取得 ACL" --> tgc
    ca -- "出站 TLS" --> tgc
    cb -- "出站 TLS" --> tgc
    dev == "2. 端對端加密，<br/>盡可能點對點直連（P2P）" ==> ca
    dev -.-> relay -.-> cb

    internet -. "沒有任何入站規則" .-x vpc

    classDef you fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef ext fill:#3b1d1d,stroke:#f87171,color:#fde2e2
    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef secret fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

</details>

顏色提示（僅輔助視覺，文字標籤才是重點）：綠色是你、紫色是託管控制服務、藍色是 DigitalOcean、琥珀色存放機密、紅色是不可信的外部網路。

## 元件逐一拆解

| 元件 | 在這裡做什麼 | 為什麼選它 |
|---|---|---|
| **DigitalOcean** | 執行 Droplets、VPC 與雲端防火牆 | 便宜、定價可預測、OpenTofu provider 成熟，且防火牆可依標籤（tag）自動掛載。AWS 當然也能做，但同規格較貴，且會逼你先學 IAM 才輪得到網路。 |
| **OpenTofu** | 用程式碼宣告每一個雲端資源 | Terraform 在 Linux Foundation 旗下的開源分支，採 MPL 授權；語法完全相同，未來沒有授權條款突襲的風險。見 [OpenTofu、Stacks 與 Modules](OpenTofu-Stacks-and-Modules.md)。 |
| **Spacelift** | 執行 plan 與 apply、保管 state、等待人工確認 | State 不放筆電、不在 CI 裡套用，且可隔離 PR plan 不讓它碰到憑證。見 [Spacelift](Spacelift.md)。 |
| **Doppler** | 集中保管每一把機密 | 統一輪換入口。Spacelift 只持有單一把唯讀 Token。見 [Doppler 與機密管理](Doppler-and-Secrets.md)。 |
| **Twingate** | 讓通過驗證的人連到單一指定主機與連接埠 | 僅出站連接器、逐資源授權、零開放連接埠。見 [為什麼選 ZTNA 而非 VPN](Why-ZTNA-Not-a-VPN.md) 與 [Twingate](Twingate.md)。 |
| **GitHub Actions** | 在每個 PR 上執行測試、掃描與成本閘道 | 直接呼叫 `git-your-ship-together` 裡已強化好的共用工作流，不重造輪子。見 [CI、測試與成本閘道](CI-Tests-and-Cost-Gate.md)。 |
| **`cloud-init`** | 在每台 Droplet 首次開機時完成系統強化 | 在任何人能登入之前主機就已鎖緊，且設定本身即程式碼。見 [Droplet 系統強化](Droplet-Hardening.md)。 |

## 三條關鍵路徑

### 路徑 1：基礎設施的變更流程

![圖示：基礎設施變更路徑——PR 經 CI 檢查、合併到 main、Spacelift tracked run 從 Doppler 抓機密後執行 tofu plan，經人工確認才執行 tofu apply](../wiki/images/architecture-overview-diagram-2.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart LR
    pr["Pull Request"]:::you --> ci["CI green？<br/>測試、成本閘道、掃描器"]:::ctrl
    pr --> prop["Spacelift：有 push policy 時不執行<br/>（付費方案；免費方案限制見 Spacelift 頁）"]:::ctrl
    ci -- "通過" --> merge["合併至 main"]:::you
    merge --> tracked["Spacelift tracked run"]:::ctrl
    tracked --> hook["Hook 從 Doppler<br/>抓取機密"]:::secret
    hook --> plan["tofu plan"]:::ctrl
    plan --> human{"人工審閱<br/>Plan"}:::you
    human -- "確認（confirm）" --> apply["tofu apply"]:::cloud
    human -- "捨棄（discard）" --> stop["不做任何變更"]:::ext

    classDef you fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef ext fill:#3b1d1d,stroke:#f87171,color:#fde2e2
    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef secret fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

</details>

完整細節見 [Spacelift](Spacelift.md)。

### 路徑 2：SSH 連線到一台 Droplet

![循序圖：SSH 連線路徑——Twingate client 向 controller 登入並取得簽章 ACL，與 connector a 建立憑證鎖定 TLS 通道，再於 VPC 內部經 TCP 22 連到 connector b](../wiki/images/architecture-overview-diagram-3.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
sequenceDiagram
    autonumber
    participant C as Twingate client (筆電)
    participant K as Twingate controller
    participant R as Relay (僅 P2P 失敗時)
    participant A as connector a
    participant B as connector b (目標)
    C->>K: 透過身分提供者（IdP）登入
    K-->>C: 核發簽章 ACL：cah-tor1-admins 可連 connector-b-ssh 的 TCP 22
    Note over C: ssh cah-admin@10.78.0.x<br/>client 攔截連線，確認位址在 ACL 內
    C->>A: 建立憑證鎖定 TLS 通道（P2P 直連，或經由 R）
    A->>A: 驗證 client 簽章與 ACL 授權聲明
    A->>B: 於 VPC 內連線至 TCP 22（受標籤防火牆規則管制）
    B-->>C: 回應 SSH banner，以 cah-admin 進行金鑰驗證
```

</details>

Twingate 可能會把連線交給任意一台 connector 轉送，這也是為什麼 `connector a` 必須被允許連到 `connector b` 的 22 埠。這個細節曾耗掉一次除錯，完整經過記錄在 [踩坑與經驗教訓](Lessons-Learned.md)。

### 路徑 3：機密如何送到執行環境

![圖示：機密注入路徑——Doppler prd 存放真實機密，透過 Spacelift context cah-doppler 的唯讀 Token 與 doppler-env.sh 鉤子，僅在 main 的 tracked/destroy run 注入並遮罩](../wiki/images/architecture-overview-diagram-4.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart TB
    dp["Doppler prd<br/>存放所有真實機密"]:::secret
    ctx["Spacelift context cah-doppler<br/>單一唯讀 Token，write-only 變數"]:::secret
    hook["scripts/spacelift/doppler-env.sh<br/>僅限 main 的 tracked 或 destroy run"]:::ctrl
    env["執行環境<br/>日誌中所有機密值皆遮罩"]:::ctrl
    tofu["tofu plan / apply"]:::cloud
    dp -- "唯讀服務 Token" --> hook
    ctx -- "依標籤 cah 自動掛載" --> hook
    hook --> env --> tofu

    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef secret fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

</details>

完整細節見 [Doppler 與機密管理](Doppler-and-Secrets.md)。

## 命名規則

所有資源都遵循 `<layer>-<region>-<role>` 的格式，例如 `access-tor1-connector-a` 或 `foundation-tor1-baseline`。`region` 在各處都是變數，所以要擴展第二個區域時，只要用不同代碼再次實例化同一套模組，而不用複製貼上程式碼。

## 儲存庫目錄結構

```
stacks/00-foundation/      專案、標籤、VPC、基礎防火牆                 (Spacelift stack cah-00-foundation)
stacks/10-access/          Site、connectors、connector 防火牆、        (Spacelift stack cah-10-access)
                           管理員群組、SSH 資源
stacks/20-telemetry/       Stage 2 供日誌與指標用的 Twingate 物件，全數預設關閉（骨架，未曾套用）
modules/vpc/               每個區域一個 VPC
modules/firewall/          依標籤掛載、預設拒絕入站的防火牆
modules/twingate-bootstrap/  connector tokens + cloud-init（跨雲共用）
modules/twingate-connector/  DigitalOcean Droplet；內部呼叫 bootstrap 模組
scripts/cost_check.py      成本閘道（cost gate）
scripts/spacelift/         Spacelift 執行期使用的 Doppler 鉤子腳本
docs/stages/               每階段一份操作指南：決策、驗證、回滾
docs/wiki/                 原始英文 Wiki 頁面（本繁中版位於 docs/wiki-zh/）
```

Stage 2（把日誌與指標送回家庭端 SIEM）未畫在上方架構圖中，因為目前尚未套用：`telemetry` stack 在開關啟用前規劃零個資源，connector 上可選的 exporter 與 agent 雖已合併但維持關閉且未曾套用，而家庭端則由操作者自行建置。相關資料流與前置條件見 [Stage 2 指南](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/stages/02-telemetry.md)（英文）、[跨越信任邊界的遙測資料](../wiki/Telemetry-Crosses-the-Trust-Boundary.md)（英文）與 [Stage 2 家庭端操作手冊](../wiki/Stage-2-Home-Side-Runbook.md)（英文）。

模組（Modules）是可重用的積木；堆疊（Stacks）才是實際執行 apply 的單位。這層切分的細節見 [OpenTofu、Stacks 與 Modules](OpenTofu-Stacks-and-Modules.md)。

下一篇：[為什麼選 ZTNA 而非 VPN](Why-ZTNA-Not-a-VPN.md)（核心路徑第 11 步）。
