# Core Path 專有名詞對照表（Glossary）

本表為 `docs/wiki-zh/` 翻譯 **Core Path（核心路徑，共 21 篇）** 時統一使用的中英關鍵字對照表。原版完整英文術語表請見 [英文 Glossary](../wiki/Glossary.md)。

## 翻譯原則

- **核心資安與架構概念**：每頁首次出現時採「繁體中文（English Term）」並列，方便記憶與對照業界原文。
- **業界通用英文縮寫與工具名**：如 `VPC`、`ZTNA`、`VPN`、`SSH`、`DNS`、`NTP`、`IAM`、`MFA`、`IaC`、`CI/CD`、`Docker`、`Git`、`Pull Request`、`OpenTofu`、`Spacelift`、`Doppler`、`Twingate`、`Droplet`，保留原文並於必要時補充中文說明。
- **指令、程式碼、設定檔欄位、檔名與 URL**：一律維持原樣不翻譯。

## 常見術語對照

| 英文原詞 | 繁體中文譯法 | 簡要說明 |
|---|---|---|
| Accepted Risk | 接受的風險（Accepted Risk） | 經評估後決定不消除、但明確記錄在案並承擔的風險 |
| Attack Surface | 攻擊面（Attack Surface） | 攻擊者可嘗試接觸或利用的所有暴露點總和 |
| Authentication | 身分驗證（Authentication） | 確認「你是誰」（例如密碼、SSH 金鑰、MFA） |
| Authorization | 授權（Authorization） | 確認「你被允許做什麼」 |
| Bastion Host | 跳板機（Bastion Host） | 暴露於公網、作為進入內網跳板的專責主機 |
| Blast Radius | 爆炸半徑（Blast Radius） | 單一元件遭入侵或出錯時，可能波及的影響範圍 |
| CIDR | CIDR（無類別域間路由） | 以「起始 IP/前綴長度」表示網段的標記法，如 `10.78.0.0/24` |
| ClickOps | ClickOps（手動點擊維運） | 透過雲端網頁主控台手動點擊建立與修改基礎設施的做法 |
| Cloud Firewall | 雲端防火牆（Cloud Firewall） | 運作於雲端供應商網路層、位於虛擬機外部的防火牆 |
| cloud-init | `cloud-init` | 雲端主機首次開機時自動執行初始化設定的標準機制 |
| Connector | 連接器（Connector） | 本專案中安裝於 Droplet、主動對外連線至 Twingate 的代理程式 |
| Control Plane | 控制平面（Control Plane） | 負責管理、決策、部署與驗證的層級（相對於 Data Plane） |
| Cost Gate | 成本閘道（Cost Gate） | 自動檢查變更是否超出月預算上限的 CI 關卡 |
| Data Plane | 資料平面（Data Plane） | 實際承載業務流量與執行工作負載的層級 |
| Defense in Depth | 縱深防禦（Defense in Depth） | 層層設防，確保單一控制失效時仍有其他防線保護 |
| Drift | 組態漂移（Drift） | 線上實際環境與 IaC 程式碼定義不一致的狀態 |
| Droplet | Droplet（雲端虛擬機） | DigitalOcean 對虛擬機（VM）的稱呼 |
| East-West Traffic | 東西向流量（East-West Traffic） | 內部網路中主機與主機之間的橫向流量 |
| Hardening | 系統強化（Hardening） | 關閉不必要服務、鎖定權限以縮小攻擊面的安全設定流程 |
| Hypervisor | 虛擬機器監視器（Hypervisor） | 將單台實體伺服器切分為多個隔離虛擬機的軟體層 |
| Idempotent | 冪等性（Idempotent） | 重複執行多次與執行一次結果完全相同的特性 |
| Identity Provider (IdP) | 身分提供者（Identity Provider, IdP） | 集中管理使用者登入與 MFA 政策的服務（如 Google、Microsoft、Okta） |
| Inbound / Outbound | 入站（Inbound）／出站（Outbound） | 別人主動連進來（入站）vs. 主機主動連出去（出站） |
| Infrastructure as Code (IaC) | 基礎設施即程式碼（Infrastructure as Code, IaC） | 以文字檔宣告並自動化管理雲端資源的方法 |
| Least Privilege | 最小權限原則（Least Privilege） | 只授予完成任務所需的最小權限，不多給一分 |
| MFA | 多因素驗證（MFA） | 除了密碼外的第二層身分證明（如驗證器 App、硬體金鑰） |
| Module | 模組（Module） | 可重複呼叫、封裝單一用途資源的 OpenTofu HCL 資料夾 |
| North-South Traffic | 南北向流量（North-South Traffic） | 內部網路與外部網際網路之間的進出流量 |
| OpenTofu | OpenTofu | Terraform 的開源分支（Linux Foundation 維護，MPL 2.0 授權） |
| Plan / Apply | Plan（規劃）／Apply（套用） | IaC 先預覽變更清單（`plan`）、經審核後再實際執行（`apply`）的流程 |
| Provider | 供應商外掛（Provider） | 讓 OpenTofu 能與特定雲端或服務 API 溝通的外掛程式 |
| Public / Private IP | 公網 IP（Public IP）／私網 IP（Private IP） | 全球可路由位址 vs. 僅限內部網路使用的保留位址 |
| Rotation | 金鑰輪換（Rotation） | 定期更換憑證、Token 或金鑰以降低外洩風險的作法 |
| Secret / Secrets Manager | 機密資訊（Secret）／機密管理工具（Secrets Manager） | 密碼、Token、私鑰等敏感憑證，以及集中保管它們的服務（本專案為 Doppler） |
| Shared Responsibility Model | 共同責任模型（Shared Responsibility Model） | 劃分雲端供應商與使用者各自負責的安全邊界 |
| Shift Left | 安全左移（Shift Left） | 將測試與安全檢查提前到開發與 PR 階段執行，而非上線後補救 |
| Stack | 堆疊（Stack） | 本專案對可獨立套用、擁有獨立 State 的根目錄（Root Module）之稱呼 |
| State File | 狀態檔（State File） | OpenTofu 記錄已建立資源與實際雲端 ID 對應關係的檔案 |
| Stateful Firewall | 狀態式防火牆（Stateful Firewall） | 會記住既有連線狀態、自動放行合法回應封包的防火牆 |
| Stateless | 無狀態（Stateless） | 主機本身不存放不可替代資料，可隨時銷毀重建的設計特性 |
| Threat Model | 威脅模型（Threat Model） | 系統性盤點資產、攻擊者、信任邊界與風險處置的分析文件 |
| Trust Boundary | 信任邊界（Trust Boundary） | 系統中權限或信任等級改變的界線 |
| VPC | 虛擬私有雲（VPC） | 在雲端資料中心內隔離出來的專屬私有網路 |
| Zero Trust | 零信任（Zero Trust） | 不因請求來自內網就預設信任，每次存取皆驗證身分與權限的原則 |
| ZTNA | 零信任網路存取（ZTNA） | 以身分與單一資源為粒度授權、無須暴露公網連接埠的存取模式 |
