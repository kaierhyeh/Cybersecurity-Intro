# 什麼是基礎設施即程式碼（What is infrastructure as code）

> 原文：[What-Is-Infrastructure-as-Code.md](../wiki/What-Is-Infrastructure-as-Code.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

從零開始系列第 4 篇（共 8 篇）。上一篇：[身分、機密與零信任基礎](Identity-Secrets-and-Zero-Trust-Basics.md)。下一篇：[Git、GitHub 與 Pull Requests](Git-GitHub-and-Pull-Requests.md)。

如果你曾經從零重灌過一台 Raspberry Pi，一邊回想「當初到底裝了哪些套件、改了哪幾個設定檔」，那你早就切身體會過基礎設施即程式碼（Infrastructure as Code, IaC）要解決的問題了。

## 問題根源：ClickOps（手動點擊維運）

建立雲端環境最常見的做法，是登入供應商的網頁主控台開始點滑鼠：這裡開一台主機、那裡掛一道防火牆、加一條規則、改一個設定。這樣確實能跑，大多數人也都是這樣起步的。

但六個月後，沒人說得清楚線上到底存在哪些東西、那條神秘規則當初為什麼加、第二套環境跟第一套一不一樣。一旦帳號出事或機器掛掉，重建只能靠記憶硬湊；要是有人不小心開錯一個連接埠，也不會有任何機制發現。業界把這種做法叫做 **ClickOps**，說出口時通常伴隨著一聲嘆氣。

## 核心概念：寫出「應該長什麼樣」，讓工具去實現

**基礎設施即程式碼（Infrastructure as Code, IaC）**的意思是：你用純文字檔描述整個環境「應該」長什麼樣子——這個網路用這個網段、這道防火牆配這幾條規則、這台主機用這個規格並貼這個標籤。接著由工具讀取這些檔案、比對雲端上實際存在的東西，自動建立、修改或刪除資源，直到現實與檔案完全一致。

這麼做立刻會帶來三大好處：

1. **檔案本身就是最新文件。** 不會再有「我們當初到底設了什麼」的疑問，答案就在儲存庫裡，而且附帶完整修改歷史。
2. **變更可以被審查。** 改一條防火牆規則就是改幾行文字，在真的套用到線上之前，別人可以先看過並把關。
3. **整個環境可以隨時重建。** 全刪掉、重新跑一次工具，就會長出完全一樣的東西。這就是為什麼本專案把「銷毀並重建 Droplet」當成標準復原方案，而不是一場災難。

## Terraform、OpenTofu，以及為什麼兩個名字都會出現

**Terraform** 是把這套做法推向主流的工具，由 HashiCorp 在 2014 年推出。你用一種叫做 **HCL**（HashiCorp Configuration Language）的語法寫設定檔，跑 `terraform plan` 預覽會改動什麼，再跑 `terraform apply` 實際執行。

2023 年，HashiCorp 將 Terraform 的授權從開源改為限制部分商業用途的「source available」授權。社群於是從最後一個開源版本分叉（fork）出來，交由 Linux Foundation 維護，命名為 **OpenTofu**。語法相同、供應商外掛（providers）相同、指令相同（只是把 `terraform` 換成 `tofu`），且維持真正的開源授權（MPL 2.0）。

本專案使用 OpenTofu。但許多頁面、設定與檔名裡還是會看到「Terraform」，因為整個生態系仍沿用這個名稱（例如 provider registry、Spacelift 的工作流設定、`.terraform.lock.hcl` 檔名）。在這裡看到「Terraform」時，直接當成「OpenTofu」理解即可；看到求職職缺寫著 Terraform 時，你在這裡學到的一切也完全通用。當然 Terraform/OpenTofu 並非唯一選擇，[雲端原生 IaC 與開放標準比較](../wiki/Native-IaC-vs-Open-Standards-CloudFormation-ARM-Bicep-and-OpenTofu.md)（英文）有針對 CloudFormation、ARM、Bicep 與 OpenTofu 做對照。

## 你一定要懂的四個關鍵詞

### 1. 供應商外掛（Provider）

**Provider** 是一個懂得如何與特定服務 API 溝通的外掛程式。DigitalOcean provider 懂得怎麼建立 Droplet 和防火牆；Twingate provider 懂得怎麼建立連接器與存取規則。你只要宣告需要哪些 provider，OpenTofu 就會自動下載。在本 repo 裡，每個資料夾的 `versions.tf` 都列出了它們。

### 2. 資源（Resource）

**Resource** 是工具管理的單一物件：一個 VPC、一道防火牆、一台 Droplet。你寫一個區塊指定資源類型與期望設定。以下就是本儲存庫裡最精簡的真實範例，來自 `modules/vpc/main.tf`：

```hcl
resource "digitalocean_vpc" "this" {
  name     = "${var.layer}-${var.region}-vpc"
  region   = var.region
  ip_range = var.ip_range
}
```

可以把它直譯成：「應該要存在一個 DigitalOcean VPC，我在程式裡稱它為 `this`，名稱由 layer 和 region 組合而成，位在那個區域，並使用指定的位址範圍。」其中的 `var.region` 代表「名為 `region` 的輸入變數值」。HCL 大部分就是這樣：區塊、名稱與數值。想逐行看懂 `variable` 區塊，請見 [資料格式與設定檔：JSON、YAML、HCL](../wiki/Data-Formats-JSON-YAML-HCL.md#hcl-and-opentofu-syntax)（英文）。

### 3. Plan（規劃）與 Apply（套用）

`tofu plan` 會讀取你的檔案、向供應商查詢目前實際存在的資源，然後列出一份差異清單：`+` 代表新建、`~` 代表原地修改、`-` 代表銷毀、`-/+` 代表先銷毀再重建。**這一步什麼都不會改動**，純粹讓你審閱。

`tofu apply` 則是在你確認之後，真正照著那份清單執行。

**Plan 是整個工作流程中最重要的產物。** 這是人類在災難發生前攔住「等等，為什麼改一行註解就要把 Droplet 銷毀重建？」的關鍵關卡。本專案每次 apply 之前，都必須由人工在 Spacelift 上審閱 plan；[Terraform 參考手冊](../wiki/Terraform-Reference.md)（英文）的結尾也附了一份審閱 plan 的檢查清單。

![圖示：Plan 與 Apply 流程——.tf 檔案、State 檔案與 Provider API 匯入 Plan，經人工審閱確認後執行 Apply 並更新 API 與 State](../wiki/images/what-is-infrastructure-as-code-diagram-1.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart LR
    files["你的 .tf 檔案<br/>(應該存在什麼)"]:::you
    state["State 狀態檔<br/>(工具上次建了什麼)"]:::warn
    api["Provider API<br/>(線上實際存在什麼)"]:::cloud
    plan["Plan 規劃清單<br/>+ 新建 ~ 修改 - 銷毀"]:::ctrl
    human{"人工審閱"}:::you
    apply["Apply 套用"]:::cloud
    files --> plan
    state --> plan
    api --> plan
    plan --> human
    human -- "確認核准" --> apply --> api
    apply --> state

    classDef you fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef warn fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

</details>

### 4. 狀態檔（State）

每次執行 apply 後，OpenTofu 會寫出一份 **State 狀態檔（State file）**：記錄它建立過的每一個資源，以及雲端供應商給它的真實 ID。下一次執行時，它就靠這份 state 認出哪一台 Droplet 是「自己管的」，才能修改或刪除正確的那一台。

State 是新手最容易踩雷的地方：

- **弄丟 state，工具就會忘記自己建過什麼。** 雲端資源還在、帳單照算，但工具會以為它們不存在而試圖再建一次，結果不是被供應商拒絕，就是長出重複資源。
- **State 裡包含資源的所有細節，包括傳進去的機密（secrets）。** 寫進主機設定的 Token 會以明文存在 state 檔裡。因此 state 放哪裡、誰能讀它，本身就是資安問題。本專案把 state 存在 Spacelift 裡，並把「connector Token 存在 state 中」如實列在 [威脅模型（Threat Model）](Threat-Model.md) 的接受風險中。
- **同時執行兩次 apply 會弄壞 state**（如果沒有鎖定機制的話，例如兩台筆電各拿一份副本同時跑）。共用後端（shared backends）會在 apply 期間鎖住 state，而像 Spacelift 這樣的託管執行器會讓同一個 stack 排隊一次只跑一個。這也是為什麼要在統一的託管環境執行，而不在個人筆電上亂跑的原因之一。

## 宣告式（Declarative），不是腳本

Shell 腳本寫的是「依序做這些步驟」；IaC 寫的是「最後要達到這個結果」，具體步驟交給工具自己算。差別在第二次執行時最明顯：把建立機器的腳本跑兩次，你會得到兩台機器；把 IaC 設定套用兩次，第二次什麼都不會發生，因為現實已經符合預期。這個特性叫做**冪等性（Idempotent）**，也是為什麼「再跑一次看看」在 IaC 世界裡是安全的復原動作。

## 組態漂移（Drift）

**組態漂移（Drift）**是指有人跑去網頁主控台手動改了設定，導致線上實際狀態不再符合檔案內容。下一次跑 plan 時，工具會抓出這個差異並提議把它改回原樣。這其實是個強大的安全特性：如果有人「先開個連接埠測一分鐘」卻忘了關，下次跑 plan 就會直接露餡。本專案的鐵律是不做任何手動修改，所以只要 plan 出現意料之外的變更，本身就是一記警鐘。想親手製造並練習處理 drift，請見 [OpenTofu 規劃、狀態、漂移與復原](../wiki/Plans-State-Drift-and-Recovery.md)（英文）。

## 模組（Modules）與堆疊（Stacks）

檔案變大後就需要拆分。**模組（Module）**是一個只做一件事、接收輸入參數的 HCL 資料夾，就像程式語言裡的函式。本 repo 有三個模組：`vpc`、`firewall` 與 `twingate-connector`。同一個 `firewall` 模組被傳入不同參數呼叫兩次，就建出兩道不同的防火牆。

**堆疊（Stack）**（本專案的稱呼；Terraform 官方稱為 root module）則是你真正執行 apply 的資料夾，它負責呼叫各個模組並擁有自己獨立的 state。本 repo 有兩個堆疊：`00-foundation` 與 `10-access`。[OpenTofu、Stacks 與 Modules](OpenTofu-Stacks-and-Modules.md) 會詳細解釋為什麼要分層，核心原因就是控制**爆炸半徑（Blast Radius）**：存取層（access）出錯不會傷到底層網路（foundation），因為網路根本不在存取層的 state 檔裡。

## `cloud-init` 扮演的角色

OpenTofu 負責把虛擬機「建出來」，但機器**裡面**還是要設定：使用者、套件、系統參數。像 [Ansible](../wiki/Ansible-Configuration-Management-Versus-Provisioning.md)（英文）這類工具是在建好後再連進去設定；本專案改用 **`cloud-init`**——一種標準的首次開機初始化機制：你在建立主機時遞給它一份文字檔，主機開機後會在任何人能登入之前自己把自己設定好。這份檔案以範本形式放在 repo 裡、由 OpenTofu 填入變數，所以整台主機的內部設定會跟著進同一次審查與同一個 plan（細節見 [Droplet 系統強化](Droplet-Hardening.md)）。代價是只要改了這份檔案，主機就會被重建——但對不存重要資料的無狀態主機來說，這完全沒問題。

## 應該由誰來執行工具？

你當然可以在自己筆電上跑 `tofu apply`，但問題一大堆：state 留在筆電、擁有寫入權限的雲端 Token 留在筆電，而且沒人能阻止你把沒經過審查的設定直接套上線。你也可以在 GitHub Actions 裡跑，但問題是雲端 Token 得交給 CI，只要一個寫壞的 workflow 就可能把它洩漏出去。

本專案交給 **Spacelift** 執行——它是專門為此設計的託管服務。Spacelift 負責保管 state，在程式碼合併到 `main` 分支時自動跑 plan，然後**停下來等待人類看過 plan 並按下確認（confirm）**。機密則是在最後一刻才從 Doppler 注入執行環境。GitHub Actions 永遠只負責跑測試，從不碰任何雲端憑證。[Spacelift](Spacelift.md) 會解釋這個選擇，以及它唯一不夠完美的地方。

## 怎麼讀本儲存庫的程式碼

從最小的檔案開始，由小往大讀：

1. `modules/vpc/variables.tf`、`main.tf`、`outputs.tf`：三個簡短檔案、單一資源。留意其中的 `validation` 區塊——它會在任何東西被建立之前就拒絕公網位址範圍。
2. `modules/firewall/`：單一資源，裡面用 `dynamic` 區塊把規則清單展開成真正的防火牆規則。
3. `stacks/00-foundation/main.tf`：看一個 stack 如何呼叫模組並在模組之間傳遞數值。
4. `modules/twingate-connector/main.tf`：Droplet 資源與用來填入 cloud-init 內容的 `templatefile()` 呼叫。
5. `stacks/10-access/main.tf`：把所有元件串在一起的最終組裝。

[Terraform 參考手冊](../wiki/Terraform-Reference.md)（英文）照著完全相同的順序逐行解說了上述檔案。

## 不用雲端帳號也能動手試試看

如果想先親手敲一遍 `tofu init`、`plan`、`apply` 與 `destroy`（只在本機暫存資料夾寫檔，不碰任何雲端），請看 [OpenTofu 從零開始](../wiki/OpenTofu-From-Zero.md)（英文），裡面有一個連建帶拆跑十次並驗證 state 歸零的實作練習。

本 repo 內建的測試使用的是**模擬供應商（Mocked Providers）**：假裝自己是 DigitalOcean 和 Twingate，接收任何請求並回傳假 ID。所以不用帳號、也不用花錢就能跑完整套測試：

```bash
# 請先安裝 OpenTofu 1.8 或更新版本：https://opentofu.org/docs/intro/install/
git clone https://github.com/ChiefGyk3D/Clouds-Against-Humanity.git
cd Clouds-Against-Humanity
tofu -chdir=modules/vpc init -backend=false
tofu -chdir=modules/vpc test
```

你應該會看到測試全部通過，包括一項證明「公網位址範圍會被拒絕」的測試。試著把測試裡的網段改成 `8.8.8.0/24` 再跑一次、親眼看它失敗，你就體會到什麼叫做「邊界驗證（validation at the edge）」了。接著對 `modules/firewall` 做一樣的事，並打開 `modules/firewall/tests/` 看看一項安全屬性寫成自動化測試時長什麼樣子。

下一篇：[Git、GitHub 與 Pull Requests](Git-GitHub-and-Pull-Requests.md)。
