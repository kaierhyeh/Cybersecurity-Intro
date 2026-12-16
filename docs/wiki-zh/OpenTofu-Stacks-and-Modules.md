# OpenTofu、Stacks 與 Modules（OpenTofu, stacks and modules）

> 原文：[OpenTofu-Stacks-and-Modules.md](../wiki/OpenTofu-Stacks-and-Modules.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

> 從沒用過 Terraform 或 OpenTofu？[什麼是基礎設施即程式碼](What-Is-Infrastructure-as-Code.md) 從零介紹了 provider、resource、plan、apply 與 state，並示範怎麼免雲端帳號在本機跑測試。如果想親手敲指令配免費本機 provider 練習，請看 [OpenTofu 從零開始](../wiki/OpenTofu-From-Zero.md)（英文）。

本專案的每一個雲端資源都在 OpenTofu 中宣告，沒有任何東西是在主控台裡手動點出來的（唯一的刻意例外是 Stage 0 的帳號安全強化清單，因為那些設定必須在任何自動化取得憑證之前先做好）。

## 為什麼選 OpenTofu，而不是 Terraform？

OpenTofu 是 Terraform 的開源分支，在 Linux Foundation 旗下維護，採 MPL 2.0 授權。HashiCorp 於 2023 年將 Terraform 改為 Business Source License。對一個鼓勵大家複製學習的公開教學儲存庫來說，核心工具應該維持不會半路變卦的開源授權。兩者語法相同、providers 相同，你在這裡學到的一切都能直接帶去用 Terraform。

CI 鎖定使用 OpenTofu `1.12.6`；在本機只要 `1.8` 或更新版本即可執行測試。

想逐行了解每個變數、資源與輸出，請查閱 [Terraform 參考手冊](../wiki/Terraform-Reference.md)（英文）。

## 模組（Modules）與堆疊（Stacks）的差別

![圖示：Modules 與 Stacks 的關係——modules/ 是可重複使用的積木（vpc、firewall、twingate-connector、twingate-bootstrap），由 stacks/（00-foundation 與 10-access）呼叫並交由 Spacelift 套用，00-foundation 透過 outputs 傳遞資料給 10-access](../wiki/images/opentofu-stacks-and-modules-diagram-1.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart LR
    subgraph modules["modules/（可重用積木，絕不單獨套用）"]
        mvpc["vpc"]:::ctrl
        mfw["firewall"]:::ctrl
        mtc["twingate-connector<br/>Droplet 主機"]:::ctrl
        mtb["twingate-bootstrap<br/>connector + tokens + cloud-init"]:::ctrl
    end
    subgraph stacks["stacks/（Spacelift 實際執行的單位）"]
        s00["00-foundation<br/>專案、基礎標籤、<br/>VPC、基礎防火牆"]:::cloud
        s10["10-access<br/>Site、SSH 金鑰查詢、2 台 connector、<br/>connector 防火牆、群組、資源"]:::cloud
    end
    mvpc --> s00
    mfw --> s00
    mfw --> s10
    mtc --> s10
    s00 -- "outputs：vpc_id、project_id、<br/>baseline_tag、region" --> s10

    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
```

</details>

- **模組（Modules）**：把單一件事做好並接收輸入參數。同一個 `firewall` 模組傳入不同參數，就能分別建出基礎防火牆與 connector 防火牆。
- **堆疊（Stacks）**：把多個模組組裝成環境中的一個層級；每個 stack 對應一個擁有獨立 state 的 Spacelift stack。

## 為什麼要拆成多層 Stacks，而不是寫成一個大 Root Module？

| 原因 | 換來的好處 |
|---|---|
| **控制爆炸半徑（Blast Radius）**（見 [概念定義](../wiki/Plan-for-Failure-Blast-Radius-and-Assuming-Breach.md#three-ideas-defined-once)（英文）） | 修改存取層（access）不可能意外改到或刪掉 VPC，因為 VPC 根本不在存取層的 state 裡。 |
| **變動頻率不同** | 底層基礎設施（foundation）幾乎不會動；存取層（access）每當增減人員或主機就會變動。 |
| **憑證分流（最小權限）** | Stack 00 只需要 DigitalOcean Token；只有 Stack 10 才拿得到 Twingate API Token。在執行層級落實最小權限。 |
| **讓 Plan 保持好讀** | 每次 apply 都需要人類審閱，精短的 plan 大家會認真讀，300 行的 plan 只會被快速掃過。 |
| **明確的拆除順序** | 先拆 10、再拆 00。相依關係是系統強制執行的真實相依，而不是靠人腦記憶。 |

關於拆分的通則、成本取捨，以及一個循環建拆五個 stack 的免費實驗室，詳見 [反覆建置與拆除：一服務一 Stack](../wiki/Build-and-Destroy-Stack-Per-Service.md)（英文）。

編號刻意留出空隙（`00`、`10`，後續 `20`、`30`、`40`），讓未來隨時能插入新層級而不用全部重命名。

從 `00` 傳到 `10` 的 outputs 是透過 Spacelift stack dependencies 對應成 `TF_VAR_*` 環境變數傳遞，而不是用 `terraform_remote_state`——如此一來，stack 10 永遠不需要讀取 stack 00 整份 state 檔的權限，只拿得到它真正使用的那四個值。

## 值得抄走的專案慣例

- **所有地方都把 `region` 當變數**：資源命名遵循 `<layer>-<region>-<role>`，要開第二個區域只要再次呼叫相同模組即可。
- **在邊界就先做驗證（Validation at the edge）**：變數在 plan 碰到 API 之前就會先攔掉無效輸入——例如基礎標籤必須以 `cah-baseline-` 開頭（防止 Droplet 漏掛基礎防火牆）、Twingate 網路名必須是純子網域名稱而非完整 URL、管理員清單不可為空、connector 編號限定單一小寫字母或數字。
- **查詢既有資源，而非重複建立**：管理員 SSH 公鑰原本就存在 DigitalOcean 帳號裡，重複註冊 API 會回 422 錯誤，所以 stack 10 用 `data` source 依名稱查詢。
- **敏感數值絕不進 outputs**：自動化測試會鎖定宣告的 outputs 清單，任何新增 output（以及可能藉此洩漏 Token）的舉動都必須明確修改測試、無法偷渡。
- **把 Provider 鎖定檔 commit 進 repo**（`.terraform.lock.hcl`），確保每次執行都用完全相同的 provider 版本。
- **只允許本機模組來源（local module sources）**：成本閘道會拒絕無法讀取內容的遠端模組來源，詳見 [CI、測試與成本閘道](CI-Tests-and-Cost-Gate.md)。

## 免雲端帳號的自動化測試

每個模組與 stack 都有搭配模擬供應商（mocked providers）的 `tests/*.tftest.hcl`，執行 `tofu test` 不需要任何憑證也完全免費。這些測試直接驗證關鍵的資安屬性，例如：

- 基礎防火牆的入站規則數為零；
- Connector 防火牆恰好只有一條入站規則（TCP 22），來源限定為 connector 標籤、絕非 IP 位址；
- 每個 SSH 資源僅允許 TCP 22、拒絕 UDP 且關閉 ICMP；
- Connector Token 絕不出現在模組 outputs 中；
- 無效輸入會被直接拒絕。

本機執行方式：

```bash
tofu -chdir=modules/firewall init -backend=false
tofu -chdir=modules/firewall test
```

可依序對 `modules/vpc`、`modules/twingate-bootstrap`、`modules/twingate-connector`、`stacks/00-foundation` 與 `stacks/10-access` 重複執行。CI 會在每個 Pull Request 上自動跑完所有測試。

## 已知後續事項

跑 `tofu test` 時可能會看到針對 `twingate_resource` 內 `access_group` 的「deprecated source」警告。該區塊本身並未棄用，而是 provider 棄用了其中兩個本專案未使用的子屬性，測試讀取整個區塊時就會順帶跳出警告，不需要替換任何東西。Twingate provider 目前鎖定於 `~> 5.0`（issue #93），4.x 與 5.x 的破壞性變更皆不影響本專案使用的資源；目前 stack 仍處於鎖定狀態尚未套用新 provider，第一次 tracked plan 預期只會出現 provider schema refresh 而不會增刪或重建資源——若看到任何 create、replace 或 destroy，請務必停下來仔細檢查。

下一篇：[Spacelift](Spacelift.md)（核心路徑第 16 步）。[Terraform 參考手冊](../wiki/Terraform-Reference.md)（英文）是逐行查閱用的參考頁，在核心路徑中為選讀。
