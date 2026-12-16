# 威脅模型（Threat model）

> 原文：[Threat-Model.md](../wiki/Threat-Model.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

> 第一次接觸威脅建模？[身分、機密與零信任基礎](Identity-Secrets-and-Zero-Trust-Basics.md) 涵蓋了必備詞彙（Token、最小權限、橫向移動），[企業工程習慣](Enterprise-Engineering-Habits.md) 則說明為什麼連個人實驗室都值得寫一份威脅模型。

安全控制措施只有在對準「明確點名的威脅」時才有意義。這頁列出哪些資產值得保護、誰可能來打、信任邊界（Trust Boundaries）畫在哪裡、每項威脅靠什麼擋住，以及哪些殘餘風險是經過評估後**刻意接受**的。

這是一個每月預算 \$30、由單一操作者維護的實驗室，威脅模型的尺度也依此校準。國家級駭客針對個人興趣雲端帳號發動定向攻擊不在範圍內；但網際網路的背景掃描噪音、憑證竊取與供應鏈失誤，全都嚴肅地涵蓋在內。

## 核心資產（Assets）

| 資產 | 為什麼重要 |
|---|---|
| DigitalOcean 寫入 Token | 可以建立、銷毀或公開帳號裡的任何資源，並讓帳單暴走 |
| Twingate API Token | 可以自行授予所有資源的存取權限 |
| Doppler 服務 Token | 可以讀取上述所有機密 |
| Connector Tokens | 可以在 tenant 中冒充一台合法的 connector |
| 存於 Spacelift 的 OpenTofu state | 內含 connector tokens 與完整的資源拓撲圖 |
| 雲端 Droplets | 目前是存取通道；未來將承載工作負載與連回家中實驗室的通道 |
| 操作者的真實身分 | 儲存庫是公開的；帳號識別碼、家用網段與個資絕不可外露 |

## 信任邊界（Trust boundaries）

![圖示：信任邊界——分為不可信區域（網際網路、外部 Fork 與 PR）、受信任第三方控制平面（GitHub/Spacelift/Doppler/Twingate/DigitalOcean）、供應鏈（鎖定 Actions/CLI/套件庫）與操作者掌控區域（筆電與 Connector Droplets），並標出 B1、B3、B7、B8 四條關鍵邊界](../wiki/images/threat-model-diagram-1.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart TB
    subgraph untrusted["不可信區域（Untrusted）"]
        inet["公開網際網路"]:::ext
        forks["Forks 與外部<br/>Pull Requests"]:::ext
    end
    subgraph vendors["受信任廠商（第三方控制平面）"]
        gh["GitHub + Actions"]:::ctrl
        sl["Spacelift"]:::ctrl
        dp["Doppler"]:::ctrl
        tg["Twingate controller 與 relays"]:::ctrl
        doc["DigitalOcean"]:::ctrl
    end
    subgraph supply["供應鏈（Supply chain）"]
        acts["鎖定 Commit 的 Actions"]:::warn
        cli["鎖定 SHA-256 的 Doppler CLI"]:::warn
        apt["鎖定金鑰的 Twingate apt 庫"]:::warn
        ubu["具簽章的 Ubuntu 鏡像站"]:::warn
    end
    subgraph mine["操作者掌控區域（Operator controlled）"]
        laptop["操作者筆電<br/>Twingate client、SSH 金鑰"]:::you
        drops["Connector Droplets"]:::cloud
    end

    inet -. "B1：零公網入站" .-x drops
    forks -. "B3：push policy 不觸發 PR；<br/>proposed run 無憑證" .-> sl
    laptop -- "B8：IdP 登入、<br/>逐資源 ACL" --> tg
    tg --> drops
    sl -- "B7：人工確認後才 apply" --> doc
    dp --> sl
    acts --> gh
    cli --> sl
    apt --> drops
    ubu --> drops

    classDef you fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef ext fill:#3b1d1d,stroke:#f87171,color:#fde2e2
    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef warn fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

</details>

邊界編號與 [威脅模型實作練習第 2 步](../wiki/Threat-Model-Exercise.md#step-2-draw-the-trust-boundaries)（英文）一致（該練習畫出全部 B1 到 B8）。此圖只呈現對以下威脅最關鍵的四條邊界，略過 B2、B4、B5、B6。

## 威脅、控制措施與殘餘風險清單

| 編號 | 威脅情境 | 現有控制措施 | 殘餘風險（Residual Risk） |
|---|---|---|---|
| T1 | 全網掃描、密碼暴力破解、攻擊暴露服務 | 零公網入站規則（唯一存在的入站規則是 VPC 內部依標籤限定的 connector 互連 TCP 22，見 T12），建立時即依標籤掛載；connector 僅主動出站；`sshd` 僅限金鑰與單一使用者 | 目前網路層面無殘餘暴露 |
| T2 | Twingate 帳密遭竊 | 登入委派給身分提供者（IdP，於該處強制 MFA）；每個資源鎖定單一主機單一連接埠；主機端仍須獨立 SSH 金鑰 | 同時握有 IdP 身分與 SSH 私鑰的攻擊者可取得 connector 的 Shell |
| T3 | 惡意 Pull Request 試圖從 plan 竊取機密 | Spacelift push policy 禁止 PR 觸發執行（CI 已測試；需付費方案且須於 Spacelift 掛載）；免費方案下收緊 project roots/globs；proposed run 本就不發憑證；`main` 分支保護；單一寫入者 | 在政策掛載前，腳本檢查僅能防誠實程式碼；無論如何，擁有 `main` 寫入權者皆屬受信任 |
| T4 | Doppler 服務 Token 外洩 | 唯讀、限單一 config、90 天到期、在 Spacelift 設為 write-only、日誌自動遮罩 | 撤銷前可讀取 `prd` 環境內的所有機密 |
| T5 | 從 Droplet 本機竊取 Connector Token | 設定檔僅 root 可讀（`0600`）；每台 connector 獨立一把且可撤銷 | **已接受：** 本機任何程序目前皆可從 metadata 端點讀到 `user-data`；已實作僅限 root 與 `do-agent` 的鎖定（`metadata_lock`），但預設關閉待實機測試與滾動啟用 |
| T6 | 從 OpenTofu state 竊取 Connector Token | 標記為 `sensitive`；state 僅存於 Spacelift | **已接受：** 任何有權讀 stack state 者皆看得到；須在 Spacelift 嚴格限制 state 存取權限 |
| T7 | 上游 GitHub Action 遭入侵 | 所有 Action 以完整 commit SHA 鎖定；預設 `permissions: {}`；CI 不持有任何雲端憑證 | 在更換鎖定版本前，若已鎖定的特定 commit 本身遭污染仍會被信任 |
| T8 | Doppler CLI 下載檔遭竄改 | 鎖定版本、依架構鎖定 SHA-256、驗證失敗即中止（fail closed） | 僅剩信任該鎖定官方發行版 |
| T9 | Twingate 套件遭竄改 | 信任套件庫前先比對鎖定的簽章金鑰指紋；apt 驗證套件簽章 | 信任 Twingate 官方簽章金鑰 |
| T10 | 第三方廠商遭入侵（Twingate、Spacelift、Doppler） | 最小權限範圍；連往 connector 採端對端加密；SSH 金鑰構成獨立第二道門 | **已接受：** 採用託管控制平面的固有取捨，詳見 [為什麼選 ZTNA 而非 VPN](Why-ZTNA-Not-a-VPN.md) |
| T11 | 帳單暴走（Runaway bill） | 成本閘道白名單；審查核准預算上限；設於 \$10 與 \$25 的帳單警示 | 超額頻寬以及在 repo 之外手動建立的資源 |
| T12 | Droplet 之間的橫向移動 | DigitalOcean 防火牆過濾 VPC 內部流量；僅放行帶標籤的 connector 互連 SSH | Stage 3 新增工作負載防火牆規則時必須維持相同紀律 |
| T13 | 遭到鎖死（兩台 connector 同時掛掉） | 雙 connector 並錯開重開機與套件更新時段 | **已接受：** 刻意不設主控台密碼；復原手段是透過 Spacelift 重建無狀態 Droplet |
| T14 | 透過公開儲存庫肉搜操作者（Doxxing） | 帳號識別碼、網段與姓名全放 Doppler；剝除 SSH 公鑰註解；CI 跑機密與識別碼掃描 | Commit 訊息或文件裡的人為失誤 |

## 刻意接受的風險彙總（Accepted risks）

「接受風險」本身是一項正式決策，因此每一項都白紙黑字列出來供審查者檢視：

1. Connector tokens 會出現在 OpenTofu state 與 `user-data` 中（T5、T6）。
2. Metadata 端點尚未對一般程序鎖定（T5）：鎖定機制已寫好，但預設關閉待滾動上線。
3. 信任託管控制平面廠商（T10）。
4. 沒有緊急破窗網頁主控台密碼（T13）。
5. Spacelift 腳本的執行類型檢查不是真正的安全邊界（T3）：PR 的邊界是 Spacelift 內的 push policy，而 repo 裡的檔案只代表上次手動同步進去的版本。

## 哪些未來變化會改變這份威脅模型？

- **Stage 2** 把雲端連回家裡的 SIEM，這會讓一台淪陷的 connector 從「一台便宜 Droplet」變成「通往家裡的跳板」。因此家庭端 connector 必須隔離在只能連必要目標的 VLAN 中，且雲端連回家的存取必須使用獨立的 Twingate 群組與服務帳號。
- **Stage 3** 加入帶有真實資料的工作負載，把備份、修補節奏與逐服務防火牆規則帶進範圍。其中一項會刻意擴大風險面：Portainer 存取 Docker socket 等同於宿主機 `root`，誰能登入 Portainer 就掌控整台 Droplet（靠「僅限 admins 群組經 Twingate 存取」緩解）。Stage 3 不開任何公網入站（Discord-to-Matrix 橋接由 etke.cc 託管，不屬本專案）。各 daemon 持有作者社群帳號的 API Token，若主機淪陷在 Doppler 輪換前攻擊者可冒名發文。狀態搬進 Spaces 儲存桶後，每個 daemon 配一把限縮於專屬前綴的金鑰（並靠版本控制與異地備份防範清空）。部分定時工作改跑 DigitalOcean Functions 會落在成本閘道之外，使 T11 的殘餘風險擴大到帳單頁監控範圍。
- **若未來有第二個人取得儲存庫寫入權限**，T3 對 `main` 本身也會成為真實威脅，事前必須啟用強制人工審查（required reviews）。

下一篇：[踩坑與經驗教訓](Lessons-Learned.md)（核心路徑第 20 步）。想親自動手做一份威脅模型，資安主線從 [威脅模型實作練習](../wiki/Threat-Model-Exercise.md)（英文）開始。
