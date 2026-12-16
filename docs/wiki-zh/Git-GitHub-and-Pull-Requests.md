# Git、GitHub 與 Pull Requests（Git, GitHub and pull requests）

> 原文：[Git-GitHub-and-Pull-Requests.md](../wiki/Git-GitHub-and-Pull-Requests.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

從零開始系列第 5 篇（共 8 篇）。如果 Git、終端機或 GitHub Desktop 對你來說還很陌生，請先完成 [Git 從零開始：你的第一次變更](../wiki/Git-From-Zero.md)（英文）。上一篇：[什麼是基礎設施即程式碼](What-Is-Infrastructure-as-Code.md)。下一篇：[容器與 Docker 基礎](Containers-and-Docker-Basics.md)。

基礎設施即程式碼（IaC）之所以行得通，前提是程式碼必須存放在一個「有歷史紀錄、有審查機制、有自動化檢查」的地方。那個地方就是 Git，在本專案中則是 GitHub。這頁涵蓋你讀懂「一個想法如何一路變成線上運行中的 Droplet」，以及「親自回報並修正這份 Wiki」所需的最低限度知識。

## Git：記錄每一次變更的歷史

**Git** 是一個追蹤資料夾內檔案變動的程式。每次你保存一組修改，就會建立一個 **Commit（提交）**：附帶一段說明「改了什麼、為什麼改」的檔案快照，並蓋上修改者與時間戳記。一串串 commit 連起來就是專案的完整歷史，你可以隨時回到過去的任何時間點。

**Branch（分支）**是一條平行的歷史線。你可以開一條新分支做實驗，而不會打擾主線（稱為 `main`）。等到修改確認沒問題，再把分支**合併（Merge）**回 `main`。

**Repository（儲存庫，簡稱 repo）**就是這個資料夾加上它的全部歷史紀錄。你現在正在讀的這個專案是 `ChiefGyk3D/Clouds-Against-Humanity`。

## GitHub：共享副本加上周邊工具鏈

**GitHub** 託管一份讓大家協作的儲存庫副本，並補上 Git 本身沒有的功能：網頁瀏覽介面、Issues、Pull Requests、自動化檢查（CI）以及 Wiki。你正在讀的這些 Wiki 頁面，其實是每次合併到主線時由自動化工作流從 repo 的 `docs/wiki/` 資料夾自動發布出去的，因此文件與程式碼享有完全相同的歷史紀錄與審查流程。

## Pull Request：提出變更的正式方式

一個 **Pull Request（簡稱 PR）** 的意思是：「我在這條分支上做了這些修改，請審查並合併進 `main`。」它會顯示精確的差異（**Diff**：紅色加負號代表刪除的行、綠色加正號代表新增的行），讓審查者能針對特定幾行留言，同時觸發自動化檢查。

![圖示：Pull Request 流程——在分支改檔、開 PR、CI 機器人跑檢查、全部綠燈後人工審查並合併到 main，若有改到 stack/module/Spacelift 則由 Spacelift 規劃並等人工確認套用](../wiki/images/git-github-and-pull-requests-diagram-1.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart LR
    idea["在分支上修改檔案"]:::you
    pr["開啟 Pull Request"]:::you
    ci["機器人執行檢查<br/>(CI)"]:::ctrl
    green{"全部綠燈？"}:::warn
    review["人工審閱 Diff"]:::you
    merge["合併至 main"]:::you
    sl["Spacelift 產生 Plan，<br/>人工確認後 Apply"]:::cloud
    none["不觸發 Spacelift<br/>(文件、README 或其他無關檔案)"]:::ctrl
    idea --> pr --> ci --> green
    green -- "否" --> idea
    green -- "是" --> review --> merge
    merge -- "改動了 stack、module<br/>或 Spacelift 設定" --> sl
    merge -- "其他變更" --> none

    classDef you fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef warn fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

</details>

在本專案中，**每一個**變更都必須走 Pull Request，包括作者自己的修改，也包括文件更新。這不是為了流程而流程的官僚主義，而是為了留下一個唯一關卡：所有自動化檢查在這裡跑、Diff 在這裡被審閱、「為什麼要改」在這裡寫進說明。幾個月後回頭問「這條規則當初為什麼加？」，那個 PR 就是答案。

## CI：審查每一次變更的自動化機器人

**CI（Continuous Integration，持續整合）**是一組在每個 Pull Request 上自動執行的檢查工作，並回報通過或失敗。把它想成一位非常有耐心的審查員：每次都乖乖檢查那些無聊但容易疏忽的細節，讓真正的人類可以把精力集中在邏輯與設計意義上。

本儲存庫的每個 Pull Request 都會執行以下檢查：

| 檢查項目 | 它負責攔截什麼 |
|---|---|
| `tofu fmt -check` 與 `tofu validate` | 格式不符或語法錯誤的 HCL 程式碼 |
| 對每個 module 與 stack 執行 `tofu test` | 防火牆不小心多了入站規則、Token 洩漏到 output、變數驗證失效——這些都是「寫成測試的安全屬性」 |
| 成本閘道（Cost Gate，`scripts/cost_check.py`） | 會讓月費超出核准金額的變更，或加入了沒人定價過的付費資源類型 |
| Python 測試與靜態檢查（lint） | 確保成本閘道與機密鉤子腳本本身也經過測試 |
| 機密掃描（Secret Scanning，Gitleaks） | 不小心 commit 進來的 Token 或金鑰 |
| 程式碼掃描與相依套件審查 | 已知的高風險寫法或漏洞套件 |

最後由一個總閘道工作 `CI green` 把關——只有上述每一項都通過，`CI green` 才會變綠燈。`main` 分支也設定了規則：除非 `CI green` 亮綠燈，否則禁止合併。完整機制見 [CI、測試與成本閘道](CI-Tests-and-Cost-Gate.md)。

特別要注意一點：**這裡的 CI 從不持有任何雲端憑證，也從不改動線上環境。** 它只負責測試；實際套用（Apply）交給另一套獨立系統（Spacelift），再加上另一道人工核准。把「檢查」和「變更」徹底分開是非常值得養成的習慣——這代表就算測試系統出問題或被入侵，它最多只能擋下合併，而無法破壞線上環境。

## GitHub Actions 與供應鏈風險（Supply Chain Problem）

**GitHub Actions** 是 GitHub 內建的 CI 服務。一個工作流（workflow）就是放在 `.github/workflows/` 裡的 YAML 檔（想了解 YAML 運作原理與為什麼少一個空白就會炸掉，見 [資料格式：JSON、YAML、HCL](../wiki/Data-Formats-JSON-YAML-HCL.md#why-yaml-in-ci-breaks-on-one-space)（英文）），用來宣告「每當有 PR 時，執行這些步驟」。這些步驟經常會重複使用別人發布的 **Actions**，就像寫程式引用第三方函式庫一樣。

這種外部引用本身就是一種風險。如果你用版本標籤（例如 `@v1`）引用某個 Action，一旦對方作者帳號遭盜，攻擊者就能把 `@v1` 標籤偷偷改指向惡意程式碼，你的管線下次就會乖乖執行它——這在知名 Action 上真的發生過。防禦方法是改用精確的 **Commit Hash**（指向特定程式碼版本的 40 字元指紋）來鎖定版本，再把人類易讀的版本號寫在註解裡。本 repo 的每一個 Action 都以這種方式鎖定，而且工作流預設不給任何權限，再逐一為各個 job 加上最小必要權限。

這種鎖定之所以可靠，靠的就是雜湊（Hash）：只要程式碼改了一個字元，雜湊值就會完全不同（見 [雜湊、加密與金鑰](../wiki/Hashing-Encryption-and-Keys.md#what-hashes-are-for)（英文））。

這類風險稱為**供應鏈風險（Supply Chain Risk）**：你的安全水準永遠受限於你引入的每一個外部元件。同一個原則也體現在本 repo 的其他地方：下載 Doppler CLI 時會核對鎖定的校驗碼（checksum），加入 Twingate 套件來源前也會先比對鎖定的簽章金鑰指紋。不同層級，同一種安全習慣。

## 分支保護與「單一寫入者（One Writer）」

**分支保護（Branch Protection）**是 GitHub 的設定，能禁止任何人直接 push 到 `main`：所有變更都必須經過 Pull Request 並通過指定檢查。本專案的 `main` 要求 PR 以及 `CI green`。

但必須誠實指出它的極限（[Spacelift](Spacelift.md) 頁面也有討論）：自動化檢查只能防範無心之過，因為任何擁有分支寫入權限的人理論上都能改寫檢查規則。真正的安全邊界是**誰能 push**，目前這個專案只有一個人。如果未來有第二個人取得寫入權限，[威脅模型（Threat Model）](Threat-Model.md) 已經寫明事前必須補上哪些控制。

## 為什麼連文件都放進 Git 裡？

因為這樣文件就能享有跟程式碼一樣的保護：看得出改動差異的 Diff、自動掃描確認沒洩漏機密、誰在什麼時候為什麼改的完整歷史，以及正式審查。直接在網頁編輯器修改的 Wiki 完全沒有這些保障，在公開專案裡很容易不小心把帳號識別碼或 Token 貼上去卻沒人發現。因此 `docs/wiki/` 才是唯一權威來源（source of truth），GitHub Wiki 只是發布後的副本；在網頁 Wiki 編輯器裡直接做的修改，下次發布時都會被覆蓋。

## 如何替這份 Wiki 提交修正

你不需要擁有寫入權限，流程跟任何開源專案完全相同：

1. **Fork** 這個儲存庫（點右上角 Fork 按鈕，在你的帳號下建立自己的副本）。
2. 在你的 Fork 裡修改 `docs/wiki/` 下的頁面（用網頁編輯器或 clone 到本機皆可）。
3. 從你的 Fork 向原儲存庫發起一個 Pull Request，並在說明裡寫清楚改了什麼、為什麼改。
4. CI 會自動跑檢查。如果機密掃描或格式檢查報錯，修正後再 push 即可。
5. 作者審閱後會合併、請你調整，或說明不採納的原因。

本專案的兩條投稿守則：絕對不要放進任何能識別真實帳號、家用網路或個人的資訊（雖然這是公開 repo 且有掃描器把關，但也別讓它們白忙一場）；並保持一致的文風：句子平實、先講「為什麼」再講「怎麼做」、提到供應商資訊一律標上查核日期。

## 這些概念在 repo 裡的哪裡？

| 概念 | 所在位置 |
|---|---|
| CI 工作流 | `.github/workflows/ci.yml`，僅呼叫作者共用儲存庫 [git-your-ship-together](https://github.com/ChiefGyk3D/git-your-ship-together) 的標準工作流 |
| 以 Commit Hash 鎖定 Actions | 該檔案中每一行 `uses:` 都以 40 字元雜湊結尾，並在註解寫 `# vX.Y.Z` |
| 單一總閘道工作 | 工作流最底部的 `CI green` job |
| Wiki 自動發布工作流 | `.github/workflows/wiki.yml`（呼叫 GYST 的 `wiki-publish.yml`；由 `scripts/gen-wiki.sh` 產出頁面） |
| 合併後如何實際變成雲端基礎設施 | [Spacelift](Spacelift.md) |

## 動手試試看

- 隨便打開本儲存庫任何一個已合併（merged）的 Pull Request，先讀說明文字，再切到「Files changed」分頁看 Diff，最後看底部的檢查清單——整個審查循環一覽無遺。
- 打開 `.github/workflows/ci.yml`，找一行 `uses:`，點進那串 40 字元雜湊看看實際執行的程式碼；再想像一下如果那裡寫的是 `@v1`，下個月誰有權決定 `@v1` 指向什麼？
- 在這份 Wiki 裡隨便找一個錯字，試著送出一個 Pull Request 修掉它。第一次最難，跨出第一步之後就會變成習慣。

下一篇：[容器與 Docker 基礎](Containers-and-Docker-Basics.md)。
