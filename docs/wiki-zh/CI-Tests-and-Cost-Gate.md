# CI、測試與成本閘道（CI, tests and the cost gate）

> 原文：[CI-Tests-and-Cost-Gate.md](../wiki/CI-Tests-and-Cost-Gate.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

> 閱讀本頁前：[Git、GitHub 與 Pull Requests](Git-GitHub-and-Pull-Requests.md) 解釋了什麼是 CI 以及為什麼要用 commit hash 鎖定 Actions；[雲端計費如何運作](How-Money-Works-in-the-Cloud.md) 解釋了成本閘道在防範什麼。
> 這裡每項檢查都是靠結束碼（exit codes）、`&&` 與管線判定成敗；若不熟可先看 [終端機與你的第一個腳本](../wiki/Terminal-and-Your-First-Script.md)（英文）。

每一個 Pull Request 都會跑完同一套自動化檢查，而在單一總閘道工作 `CI green` 亮綠燈之前，合併按鈕會保持鎖定。CI 永遠不持有任何雲端憑證、也永遠不套用線上變更；套用是 [Spacelift](Spacelift.md) 的工作。

## 每次 PR 都會跑哪些檢查？

![圖示：CI 流程——Push 或 PR 觸發三個來自 git-your-ship-together 且以 commit 鎖定的共用工作流（tofu-ci、python-ci、security），全部通過才讓唯一的閘道工作 CI green 亮綠燈](../wiki/images/ci-tests-and-cost-gate-diagram-1.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart LR
    pr["Push 或 Pull Request"]:::you
    subgraph gyst["來自 git-your-ship-together 的共用工作流（以 commit 鎖定）"]
        tofu["tofu-ci<br/>fmt -check、validate、tflint、Trivy、<br/>tofu test（模擬 providers）、<br/>opa test（Spacelift push policy）"]:::ctrl
        py["python-ci<br/>成本閘道、設定參考頁檢查、<br/>pytest（Python 3.12 與 3.13）、<br/>識別碼檢查、ruff"]:::warn
        sec["security<br/>程式碼掃描、相依套件審查、<br/>Gitleaks 機密掃描"]:::ctrl
    end
    green{"CI green<br/>（本 repo 唯一自訂的 job）<br/>所有必要工作皆須為 success"}:::you
    pr --> tofu --> green
    pr --> py --> green
    pr --> sec --> green

    classDef you fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef warn fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

</details>

## 設計決策與理由

### 呼叫共用工作流，而不是複製貼上

繁重的 CI 邏輯來自作者維護的強化版可重用 GitHub Actions 函式庫 [git-your-ship-together](https://github.com/ChiefGyk3D/git-your-ship-together)（簡稱 GYST），本 repo 只負責呼叫它。`.github/workflows/ci.yml` 自己唯一定義的 job 就是底部的 `CI green` 閘道；其餘檢查全是 GYST 的標準步驟或本 repo 傳進去的腳本。只要是可重用的功能，就先做進 GYST 再從這裡呼叫，這樣每次修正掃描器設定時，所有儲存庫都能同步受惠而不會各自飄移。

這條原則在 2026-10-12 經過實戰驗證：原本本 repo 自己寫了迴圈跑 `tofu test`，後來又需要測 Rego 寫的 Spacelift policy，這兩件事對所有 OpenTofu 專案都一樣，於是直接做成 GYST `tofu-ci.yml` 的選用開關（`test: true` 與 `policy-directories`），本 repo 只要打開開關即可。唯一留在本 repo 的是成本閘道腳本本身，因為它的規則專屬於本專案，它作為 `python-ci` 測試指令的第一步執行（完整順序為：成本閘道 → 設定頁檢查 `scripts/gen_settings_doc.py --check` → `pytest tests` → 識別碼檢查）。

如果你剛接觸**可重用工作流（reusable workflow）**：它是指 `on:` 底下宣告了 `workflow_call` 的工作流檔案，呼叫端用 `uses: owner/repo/.github/workflows/file.yml@<完整 commit hash>` 引用。想看細部權限傳遞與動手練習，請見 [從 Commit 到管線](../wiki/From-Commit-to-Pipeline.md#reusable-workflows-and-git-your-ship-together)（英文）。

### 每個 Action 都用完整 Commit SHA 鎖定

每一行 `uses:` 都指定 40 字元的完整 commit hash，再在註解標註人類可讀版本（例如 `@faba0b7d... # v1.21.0`）。標籤（tag）可能被移動指向不同程式碼，commit hash 卻不可變——這正是防範上游 Action 帳號被盜、默默竄改你管線程式碼的關鍵防線。

### 最小權限 Token

工作流最上方宣告 `permissions: {}`，再由每個 job 只向 GitHub 申請所需權限（多數只需 `contents: read`，掃描器需 `security-events: write`）。Checkout 步驟一律設 `persist-credentials: false`，避免把 Token 留在磁碟上給後續步驟碰到。

### 單一總閘道 Job（`CI green`）

分支保護只需要綁定單一必過檢查 `CI green`——除非所有前置必要工作都回傳 `success`，否則它就會失敗。以後增減或改名子工作時只要改工作流，不必動分支保護設定。它還設了 `if: always()`，防止被略過（skipped）或取消（cancelled）的工作矇混過關。

### 天生公開（Public by design）

本儲存庫從第一個 commit 起就是公開的：一來公開 repo 免費享有 GitHub Code Scanning 與 Dependency Review；二來是強制自律——如果第一天就公開，你永遠不會抱著僥倖心態「暫時先把機密 commit 進去」。任何無法符合這條規則的內容，一律放到獨立的私有儲存庫。

## 成本閘道（The cost gate）

每月預算上限（當前階段 \$30）一不小心就會爆掉：選錯 Droplet 規格、多加一個託管資料庫或負載平衡器都可能超標。成本閘道把帳單變成自動審查的硬關卡。

![圖示：成本閘道檢查流程——讀取 stacks/ 下所有 cost.json、查價目表、掃描所有 .tf/.tofu 資源與模組區塊，依序執行 5 項檢查，任一不符即讓建置失敗](../wiki/images/ci-tests-and-cost-gate-diagram-2.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 40, "padding": 8}}}%%
flowchart TD
    subgraph P["讀取與計價"]
        direction LR
        start["scripts/cost_check.py"]:::ctrl
        read["讀取 stacks/ 下所有 cost.json<br/>（各雲基礎 stacks 與透過<br/>instance_of 建立的站台實例）"]:::ctrl
        price["依 docs/cost-prices.json 與<br/>docs/cost-prices/<cloud>.json 計價"]:::ctrl
        scan["掃描每個 .tf 與 .tofu 檔中的<br/>resource 類型與 module 區塊"]:::ctrl
        start --> read --> price --> scan
    end
    subgraph Q1["檢查 1 至 3"]
        direction LR
        q1{{"單一雲端或站台總計<br/>超過其核准月費？"}}:::warn
        q1b{{"所有啟用中雲端的核准總額<br/>超過當前階段上限？"}}:::warn
        q2{{"資源類型不在免費白名單內，<br/>或付費資源出現在非允許檔案？"}}:::warn
        fail1["建置失敗"]:::ext
        q1 -- "否" --> q1b
        q1b -- "否" --> q2
        q1 -- "是" --> fail1
        q1b -- "是" --> fail1
        q2 -- "是" --> fail1
    end
    subgraph Q2["檢查 4 與 5"]
        direction LR
        q3{{"Connector 模組與清單主機不符，<br/>或 stack 沒有唯一一份 cost.json？"}}:::warn
        q4{{"使用遠端模組來源、*.tf.json、<br/>命名不符的 stack 目錄，或<br/>未驗證價格的備份選項？"}}:::warn
        pass["通過（Pass）"]:::you
        fail2["建置失敗"]:::ext
        q3 -- "否" --> q4
        q4 -- "否" --> pass
        q3 -- "是" --> fail2
        q4 -- "是" --> fail2
    end
    P --> Q1
    Q1 -- "檢查 3：否" --> Q2

    classDef you fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef ext fill:#3b1d1d,stroke:#f87171,color:#fde2e2
    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef warn fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

</details>

核心設計重點：

- **依雲端分別建立「免費白名單」**：在 DigitalOcean 上，`digitalocean_project`、`_project_resources`、`_tag`、`_vpc`、`_firewall` 與 `_ssh_key` 皆免費，而 Droplet 只允許出現在 connector 模組裡；AWS 也有專屬名單，EC2 instance 僅允許出現在 `modules/aws/twingate-connector`。其他任何東西（NAT 閘道器、Kubernetes 節點池、容器登錄庫、CDN、App）在有人刻意定價並核准前一律點名拒絕。
- **提高預算是可見的程式碼變更**：想加付費項目，必須同時修改 `cost.json` 與 `docs/stages/approved.json` 裡的 `approved_monthly_total`，整個 Diff 會接受審查。
- **各階段有獨立上限，各雲端各自核准**：`docs/stages/approved.json` 依序記錄每個階段的 `ceiling`、`reason`、`decided` 日期，並由 `current_phase` 指定生效階段；已完成（done）的階段不可回頭修改或重新啟用，降低上限須明確標註 `lowers: true`，並受全域 `hard_max` 封頂。PR 上會透過 `scripts/ci_cost_gate.sh` 比對基準分支的 `approved.json` 防止偷改歷史。未啟用的雲端標為 inactive，所有啟用中雲端的核准總額加總不得超過當前階段上限（多站台實例見 [多站台與身分](../wiki/Multiple-Sites-and-Identity.md)（英文））。
- **價格來自各雲官方來源並記下日期**：DigitalOcean 價目表在 `docs/cost-prices.json`，其他雲在 `docs/cost-prices/<cloud>.json`。對 AWS 這種「公網 IP 是 instance 屬性而非獨立資源」的情況，閘道也能直接讀取 JSON 格式的 OpenTofu plan 並核對 `cost.json`（見 [AWS 成本課](../wiki/Provider-AWS-Cost-Lesson.md)（英文））。基本每週備份（20%）已於 2026-10-19 驗證並計價，但每日備份、按量備份、超額頻寬、快照與區塊儲存仍未驗證，啟用即被攔截。

### 成本閘道「做不到」什麼

它只是用正規表達式讀 HCL 文字、不會實際執行 OpenTofu。所以它看不到動態產生的資源類型、在這個 repo 之外手動建立的付費資源，以及超額頻寬。它是防範無心之過的護欄，不是絕對證明——Stage 0 設定的 \$10 與 \$25 帳單警示才是最後防線。

## `python-ci` 裡的其他全儲存庫檢查

除了成本閘道與識別碼檢查，`pytest tests` 還會驗證單一模組 `tofu test` 看不到的跨專案規則：

- **設定頁與清單同步**：`scripts/gen_settings_doc.py --check` 確保 [設定參考](../wiki/Settings-Reference.md)（英文）與 `docs/settings.json` 一致，且每個變數都在清單裡有登記。
- **模組規範與契約**：所有雲端的 connector 模組必須共用 `twingate-bootstrap`，CI 必須列出所有模組與 stack 目錄，且各雲提供一致的模組角色、輸出名稱與 README。
- **IPv6 維持關閉**：`tests/test_ipv6_closed.py` 確認所有 Droplet 明確設 `ipv6 = false`、無 IPv6 入站規則或相關資源（見 [Droplet 系統強化](Droplet-Hardening.md)）。
- **多雲機密隔離**：確認 `.spacelift/config.yml` 中每個 stack 只請求自己雲端的機密名稱。
- **範例檔與未使用變數**：驗證各 stack 的 `terraform.tfvars.example` 完整有效，且沒有未登記的閒置變數。
- **Wiki 與威脅模型一致性**：側邊欄、閱讀順序與 `Next:` 導覽一致；Threat Dragon 模型可正常解析；草稿頁面皆帶有狀態橫幅。
- **未在 CI 執行的線上檢查腳本**：`scripts/plan_noop_check.py`（確認修改線上 stack 預設值時 plan 無異動）與 `scripts/zero_ports_check.py`（外部全連接埠掃描，由 `tests/test_zero_ports_check.py` 離線驗證其邏輯）。

## 雲端帳號識別碼檢查（The identifier check）

公開儲存庫不該洩漏實際部署到哪個雲端帳號。`scripts/identifier_check.py` 會掃描所有受追蹤的文字檔，只要發現可辨識格式的雲端識別碼就讓建置失敗：

- 含 12 位數帳號 ID 的 AWS ARN，或緊鄰 `account` 字眼的 12 位數數字；
- AWS Access Key ID（`AKIA` 或 `ASIA` 接 16 個字元）；
- 緊鄰 `subscription_id`、`tenant_id` 或 `/subscriptions/...` 的 Azure ID；
- 緊鄰 `project_id`、`project:` 或 `projects/...` 的 GCP Project ID。

它只看字面格式，**不負責抓密碼或 Token**（那是 `security` 工作流裡 [Gitleaks](https://github.com/gitleaks/gitleaks) 的工作），也抓不到拆行或編碼過的 ID，因此同樣是護欄而非萬能證明。為了避免在公開 CI 日誌裡二次洩漏，報錯時絕不印出命中數值，只印 `path:line: kind`。教學範例請使用腳本白名單允許的假值（如 `123456789012`、`000000000000`、`my-project-id`、含 `example` 的字串或 `<your-account-id>`），不要隨便編一組看似真實的 12 位數字。

## 在本機一次跑完全部檢查

```bash
python3 -I scripts/cost_check.py --root .
python3 -I scripts/gen_settings_doc.py --check
python3 -I -m pytest tests -q
python3 -I scripts/identifier_check.py --root .

# 對應 .github/workflows/ci.yml 中 tofu job 的所有目錄
for d in stacks/00-foundation stacks/10-access stacks/aws/00-foundation stacks/aws/10-access \
         modules/vpc modules/firewall modules/twingate-bootstrap modules/twingate-connector \
         modules/aws/vpc modules/aws/firewall modules/aws/twingate-connector; do
  tofu -chdir="$d" init -backend=false -input=false
  tofu -chdir="$d" test
done

# Spacelift push policy（CI 鎖定 OPA 1.21.0）
opa fmt --list --fail .spacelift/policies
opa check --strict .spacelift/policies
opa test .spacelift/policies -v
```

`-I` 會以隔離模式執行 Python，防止目前目錄裡的雜檔蓋掉標準函式庫模組。

## Wiki 也由工作流自動發布

`.github/workflows/wiki.yml` 呼叫 GYST 的 `wiki-publish.yml`。只要 PR 動到 `docs/wiki/` 就會先跑 `scripts/gen-wiki.sh` 檢查頁面與連結；合併到 `main` 後，另一個具備 `contents: write`（但不執行本 repo 任何程式碼）的 job 會把產出的頁面完整覆蓋發布到 GitHub Wiki，同時把 `docs/wiki/images/` 的圖片攤平複製並改寫連結（截圖規範見 [截圖政策](../wiki/Screenshots-Policy.md)（英文））。直接從網頁 Wiki 編輯器建立的頁面下次發布時都會被移除——確保 `docs/wiki/` 是唯一權威來源。

下一篇：[威脅模型（Threat Model）](Threat-Model.md)（核心路徑第 19 步）。想看一個真實變更怎麼一路穿過每道關卡，見 [端對端追蹤一次變更](../wiki/Trace-One-Change-End-to-End.md)（英文）。
