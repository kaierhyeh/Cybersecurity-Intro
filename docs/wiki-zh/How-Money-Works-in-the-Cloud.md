# 雲端計費如何運作（How money works in the cloud）

> 原文：[How-Money-Works-in-the-Cloud.md](../wiki/How-Money-Works-in-the-Cloud.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

從零開始系列第 7 篇（共 8 篇）。上一篇：[容器與 Docker 基礎](Containers-and-Docker-Basics.md)。下一篇：[企業工程習慣](Enterprise-Engineering-Habits.md)。

一台 Raspberry Pi 買斷就一次錢，之後只剩一點點電費。但雲端是只要資源存在，存在多久就收多久的錢，月底再把帳單寄給你。大多數新手上雲犯的第一個錯不是資安漏洞，而是忘了刪掉某個測試資源、月底收到 \$40 的驚嚇帳單。這頁教你怎麼避免踩坑，以及本專案如何把帳單變成一個像程式碼一樣被嚴格審查的數字。

## 哪些要錢、哪些免費？

以下價格為本專案擷取 DigitalOcean 價目表時的數字（2026 年 10 月，確切日期見 `docs/cost-prices.json`）。實際金額可能會變，但計費結構大同小異：

| 項目 | 費用 | 備註 |
|---|---|---|
| **Droplet（虛擬機）** | 最小規格每月約 \$4～\$6，依存在秒數計費 | 無論忙碌或閒置、**開機或關機都照算錢**。「關機（Off）」不等於「刪除（Deleted）」。 |
| **Droplet 備份（Backups）**（見 [備份名詞區分](../wiki/Backups-Recovery-and-Patching.md#four-words-that-sound-alike)（英文）） | 每週備份為 Droplet 費用的 20%，每日備份為 30% | 已於 2026-10-11 核對 DigitalOcean 定價頁 |
| **快照（Snapshots）** | 按儲存容量每 GB 計費 | 拍過一次就忘記的快照，會變成一張永遠不會停的小額帳單 |
| **區塊儲存（Block Storage，額外硬碟）** | 按每 GB 每月計費 | — |
| **物件儲存（Object Storage / Spaces）** | 每月固定 \$5（內含相當寬裕的額度） | 就算只放一個小檔案也是固定收 \$5 |
| **頻寬（Bandwidth）** | 每台 Droplet 皆內含大量免費額度且可合併計算；超額按 GB 收費 | 個人專案通常用不完，但寫壞的無限下載迴圈可能會超標 |
| **無伺服器函式（Serverless Functions）** | 每月提供免費額度，超過後按 GB-秒微幅計費 | 個人規模的定時任務通常能完全留在免費額度內 |
| **負載平衡器、託管資料庫、Kubernetes 節點** | 每一項起跳價大概都等於或高於一台 Droplet | 本專案刻意全部不用 |
| **Projects、VPC、防火牆、標籤（Tags）、SSH 金鑰** | **免費** | 這也是為什麼本專案 Stage 0 的費用是 \$0 |

關於 DigitalOcean 的特別說明：這是原作者的 DigitalOcean 推薦連結（[https://m.do.co/c/e3aaa65aed6b](https://m.do.co/c/e3aaa65aed6b)）。依 DigitalOcean 推薦計畫頁面（https://www.digitalocean.com/referral-program，2026-10-22 查閱），新帳號消費滿第一個 \$25 後推薦人可獲得 \$25，建議直接閱讀官方條款以確認新戶優惠內容。使用推薦連結完全自由選擇，不用也完全不影響專案的任何功能。

本專案使用的其他服務（Spacelift、Doppler、Twingate、GitHub）在撰寫當下皆有足夠支援單人實驗室的免費方案，唯獨 Stage 2 有一個 Twingate 例外：服務帳號（service accounts）列在 Twingate 的 Home、Business 與 Enterprise 方案，免費 Starter 方案不包含（見 [CAH 中的 Twingate 服務帳號](../wiki/Twingate-Service-Accounts-in-CAH.md)（英文））。本專案的 [成本文件](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/cost.md)（英文）刻意將多數免費額度標為「尚未驗證（not yet verified）」，因為任何打包票說「永遠免費」的 Wiki 在供應商改價那天就會立刻過時。真正依賴前，請務必自行核對各家定價頁。

## 帳單是怎麼失控的？

- **忘記刪資源。** 照著教學開了一台主機，測完就去做別的事，它就會一直燒錢直到被刪除。關機不會停止計費，只有銷毀（destroy）才會。
- **遺留的快照與外接硬碟。** 刪掉 Droplet 不會順便刪掉你替它拍的快照或掛載的額外磁碟——它們是獨立資源，會獨立計費。
- **規格少看一個字。** 規格名稱差一個字元，月費可能就從 \$6 變成 \$48。
- **聽起來很小的託管服務。** 一個「入門級」託管資料庫或負載平衡器，價錢往往比你所有 Droplet 加起來還貴。
- **外洩的 API Token。** 最經典的慘劇：把雲端 Token commit 進公開 repo，幾分鐘內就被自動化機器人掃走，拿去開幾十台超高規格主機挖礦，還沒發現帳單就飆破數千美元。**這既是資安問題，也是荷包問題**，所以這份 Wiki 每談機密安全，其實也都是在保護你的錢包。
- **頻寬或 API 無窮迴圈。** 寫壞的程式每秒狂下載同一個檔案，或無伺服器函式不小心不斷觸發自己。

## 六道防線（依生效時間從早到晚排列）

### 1. 在建立任何東西之前，先設帳單警示（Billing Alert）

每家雲端供應商都能設定金額門檻的 Email 通知。請在建立第一個資源**之前**就設好。本專案在 Stage 0 針對當前階段 \$30 的預算上限，設了 \$10 和 \$25 兩道警示。警示雖然不會自動幫你停機，但能把「月底才嚇一跳」變成「當天立刻收到信」。

### 2. 白紙黑字寫下預算上限（Ceiling）

先決定每個月最多只願意花多少錢，並把數字寫在顯眼的地方。本專案目前上限是 \$30，且按階段寫進 `docs/stages/approved.json`：每個階段都記錄自己的上限、為什麼定這個數字以及何時決定。後續階段想調高預算，只能透過 Pull Request 修改這個檔案並經審閱，讓數字只會「有意識地提高」，絕不會默默飄高。沒寫下來的數字，就等於沒人會遵守的數字。

### 3. 先核准，再建立（而不是建完看帳單）

本專案的每個階段都在第一次 apply **之前**就把費用算好並核准。Stage 1 的兩台 connector Droplet 是在建立前就核准每月 \$12；Stage 3 已經設計好並估價為 \$17，但尚未核准，所以目前根本不存在。順序才是關鍵：在 plan 裡看到「這將花費 \$12」是做決策；在月底帳單看到「這花了 \$12」只是收到壞消息。

### 4. 會直接讓建置失敗的自動化檢查：成本閘道（Cost Gate）

**成本閘道（Cost Gate）**是一支會在每個 Pull Request 上執行的短小程式 `scripts/cost_check.py`。它會做四件事：

- 讀取每個 stack 裡記錄付費資源的清單（`cost.json`），到價目表查價並加總；
- 如果總金額超過 `docs/stages/approved.json` 裡的核准上限，直接失敗攔截；
- 拒絕任何不在「已知免費清單」內的 DigitalOcean 資源類型，除非它是唯一被允許的付費類型（Droplet）且出現在指定檔案裡。只要有人在 PR 裡偷加一個託管資料庫，不用等人工發現，系統就會直接點名攔下來；
- 拒絕任何無法安全估價的項目（例如標為未驗證的備份方案）。已提交的價目表於 2026-10-19 驗證了基礎每週備份（Droplet 價格的 20%）；每日備份、按量備份、超額頻寬、快照與區塊儲存仍維持未驗證狀態，因此會被閘道擋下。

想提高預算必須是公開透明的變更：修改 `approved.json`，Diff 會清清楚楚秀出舊數字與新數字，像程式碼一樣接受審查。完整邏輯——以及更重要的「成本閘道**看不到**什麼」——請見 [CI、測試與成本閘道](CI-Tests-and-Cost-Gate.md)。

### 5. 讓「悄悄花大錢」在結構上做不到

本專案裡 Droplet 的規格並不是直接寫死在主機定義裡，而是直接從成本閘道用來算錢的同一份 `cost.json` 讀進去。如此一來，「閘道核准的價格」與「實際建出來的規格」永遠不可能對不上。這是一個非常實用的工程技巧：**只要兩件事必須保持一致，就把它們合而為一（單一來源）。**

### 6. 明確的拆除順序與「沒有不可替代之物」

因為每個階段都是程式碼，任何階段都能用一次執行照既定順序徹底拆除（先拆 `access`，再拆 `foundation`）。跟著練習的讀者可以建出 Stage 1、週末玩兩天再拆掉，兩台 Droplet 兩天只花幾毛美金。之所以能這麼無痛，正是因為 Droplet 上沒有任何非留不可的資料——這也是貫穿整份專案的設計主題。

## 養成每月對帳習慣

每個月打開一次雲端供應商的帳單頁面，對照你心裡認為存在的資源。帳單上的每一行你都應該叫得出名字；只要出現一行你認不得的，不是忘記刪的資源，就是帳號被別人盜用了——無論哪一種都需要當天處理。

本專案把總金額記在兩個地方方便互相比對：repo 裡的成本文件（核准要花的）與 DigitalOcean 帳單頁（實際發生的）。[威脅模型（Threat Model）](Threat-Model.md) 的 T11「帳單暴走（runaway bill）」明確列出了成本閘道防得住什麼、以及哪些只能靠帳單頁抓出來。

## 那些「免費」背後隱藏的代價

還有兩種不會出現在發票上的成本：

**供應商鎖定與免費方案變動。** 免費方案本質上是廠商的行銷預算，隨時可能喊停。本專案用到了四家廠商的免費方案，誠實的做法是把各家額度與查核日期白紙黑字寫下來，並先想好萬一收費要付多少，或要怎麼撤退。成本文件裡的「not yet verified」清單就是為了這個。

**你的時間與複雜度預算。** 架一座 [Kubernetes](../wiki/Kubernetes-for-Beginners-What-It-Adds-Over-Docker-and-Compose.md)（英文）叢集，從控制平面角度看好像 \$0，但實際上一點也不免費。[開發藍圖（Roadmap）](Roadmap.md) 現階段拒絕 Kubernetes，一部分是考量金錢，另一部分是考量「複雜度預算」——而時間與精力預算跟金錢預算一樣真實。如果好奇自動擴展（autoscaling）對帳單的影響，可看 [自動擴展與彈性](../wiki/Autoscaling-and-Elasticity-Scale-Out-Targets-Cooldowns-and-Cost-Caps.md)（英文）。

## 這些概念在 repo 裡的哪裡？

| 概念 | 所在位置 |
|---|---|
| 各階段預算上限與已核准總額 | `docs/stages/approved.json`（`phases`、`current_phase`） |
| 調高某階段預算上限的工具 | `scripts/cost_raise.py`（預設為 dry run 演練模式） |
| 每個 stack 會建立並花費什麼 | `stacks/*/cost.json` |
| 附帶擷取日期的價目表 | `docs/cost-prices.json` |
| 成本閘道本體與其測試 | `scripts/cost_check.py`、`tests/test_cost_check.py` |
| 從清單讀取 Droplet 規格而非寫死 | `stacks/10-access/main.tf` 中的 `cost` local 變數 |
| 累計總額與「尚未驗證」清單 | [docs/cost.md](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/cost.md) |

## 動手試試看

- 在你 clone 下來的 repo 裡執行成本閘道：`python3 -I scripts/cost_check.py --root .`，它會印出計畫總額、已核准總額與當前階段上限。接著試著把某個 `cost.json` 改成更大的規格再跑一次，看看它怎麼拒絕通過。
- 在任何雲端建立你的第一個資源前，先找到帳單警示設定並開啟它，接著才建立資源。
- 如果你已經有雲端帳號，現在就打開帳單頁面，確認每一行你都叫得出名字。

下一篇：[企業工程習慣](Enterprise-Engineering-Habits.md)。
