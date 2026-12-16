# 新手從這裡開始（Start here if you are new）

> 原文：[Start-Here-If-You-Are-New.md](../wiki/Start-Here-If-You-Are-New.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

如果你家裡有一台 Raspberry Pi 或舊電腦跑著幾個服務，聽過「雲端（cloud）」、「Terraform」、「零信任（Zero Trust）」與「CI」這些詞，卻從沒人好好向你解釋過，而這個儲存庫（repository）是你第一次接觸專業環境中基礎設施是如何建置的——那這頁就是寫給你的。這系列「從零開始」的頁面不假設你有 IT 工作經驗，只假設你有好奇心，而且會打指令。

Wiki 的其餘部分是寫給已經熟悉這些詞彙的讀者。那些內容依然是這套環境的真實文件，等你讀完這一系列入門頁之後，就能順利看懂它們。

## 「零起點」在哪裡（Where zero is）

本專案假設的「零起點」是基本進階電腦使用者（basic power user）：你知道電腦怎麼運作，可能自己組裝或修過電腦，也設定過家用路由器並做過基本網路設定。如果你的能力足以勝任基礎 Help Desk 或入門級 IT 職位（就算是在 Micro Center 或 Geek Squad 這類維修櫃檯工作），你就已經足夠從這裡開始了。

如果你還沒到這個程度也沒關係：先看 IT 101 等級的教材即可，包括但不限於 [CompTIA A+](https://www.comptia.org/en-us/certifications/a/) 的考試大綱——它通常是大家公認最貼近我所期待的最低起點。這並不是幫 CompTIA 或任何證照背書，只是業界普遍認得的基準線（已於 2026-10-22 核對公開頁面）。這裡的入門導讀（[什麼是雲端](What-Is-the-Cloud.md)、[本專案必備的網路基礎](Networking-Basics-for-This-Project.md) 與 [企業初學者的 Linux](../wiki/Linux-for-Enterprise-Beginners.md)（英文））是通往雲端與資安領域的橋樑，但不能取代對「電腦、路由器或 IP 位址是什麼」的基本認識。

## 用白話說：這個專案到底是什麼？

如果你想在看細節之前先了解專案背後的動機，[為什麼建立這個專案](../wiki/Why-This-Exists.md)（英文）是一篇簡短的補充頁面，不包含在下方主線步驟中。

作者自己有一套家庭實驗室（homelab）：家裡的電腦跑著機器人（bots）、儀表板與資安監控系統。這個專案向雲端供應商（DigitalOcean）租了兩台小型主機，把它們徹底鎖緊，讓網際網路上沒有任何東西能主動連進來，再建立一條私密通道來存取它們。後續階段則會把家裡的部分機器人搬到第三台租用的雲端主機上。

關於這些租來主機的一切設定，全都以程式碼形式寫在這個儲存庫裡：規格多大、放在哪個網路、防火牆允許哪些連線、哪位使用者可以登入。接著由一個託管服務讀取這些程式碼，並實際把環境建出來。想要修改環境，就得修改程式碼、經過自動化檢查，再由人工核准套用。沒有人會在網頁主控台裡到處手動亂點。

這就是整個專案的核心概念。剩下的都是細節，而這些頁面正是用來解釋那些細節的。

## 心智模型：把 Homelab 術語對應到雲端術語

大多數雲端概念在家庭實驗室裡都有對應物。從你已經熟悉的事物開始理解最容易：

| 你在家裡擁有的東西 | 在雲端裡叫做 | 有什麼不同 | 對應頁面 |
|---|---|---|---|
| 一台跑 Linux 的 Raspberry Pi 或舊電腦 | **虛擬機（Virtual Machine, VM）**；DigitalOcean 稱之為 **Droplet** | 按小時計費租用、透過 API 呼叫建立與銷毀，且從開機那一刻起就帶有公網位址（public IP） | [什麼是雲端](What-Is-the-Cloud.md) |
| 路由器後方的家用區域網路（LAN） | **VPC（Virtual Private Cloud，虛擬私有雲）** | 由你定義的私有網路與自選網段；資料中心裡沒有其他人的機器在裡面 | [本專案必備的網路基礎](Networking-Basics-for-This-Project.md) |
| 路由器內建、預設擋掉所有外部連線的防火牆 | **雲端防火牆（Cloud Firewall）** | 每條規則都要自己寫。全新雲端主機的預設狀態是「全部開放」，所以第一件事就是把它關緊 | [本專案必備的網路基礎](Networking-Basics-for-This-Project.md) |
| 用來連回家的 Tailscale、WireGuard 或 VPN | **ZTNA（Zero Trust Network Access，零信任網路存取）**（本專案使用 Twingate） | 任何地方都沒有開放連接埠（open port）。權限是「逐人、逐主機、逐連接埠」授予，而不是「連上網路就全通」 | [為什麼選 ZTNA 而非 VPN](Why-ZTNA-Not-a-VPN.md) |
| 在機器上手動下指令，然後靠記憶記得自己做了什麼 | **基礎設施即程式碼（Infrastructure as Code, IaC）**（本專案使用 OpenTofu） | 整個環境就是一組純文字檔。套用它們就能建出環境；執行 `tofu destroy`（或從檔案移除資源再套用）就能拆除。單純刪除文字檔不會刪掉任何雲端資源，帳單還是會照算 | [什麼是基礎設施即程式碼](What-Is-Infrastructure-as-Code.md) |
| 存著你 API 金鑰的 `.env` 檔案 | **機密管理工具（Secrets Manager）**（本專案使用 Doppler） | 所有機密集中存放在同一處，具備存取紀錄與到期控管。這個儲存庫裡沒有任何檔案存放機密 | [身分、機密與零信任基礎](Identity-Secrets-and-Zero-Trust-Basics.md) |
| Pi 上的 Docker 與 Portainer | 同樣的工具，跑在 Droplet 上 | 工具本身相同。差別在於你怎麼連上它們，以及如何保存狀態（state），讓主機本身可以隨時丟棄重建 | [容器與 Docker 基礎](Containers-and-Docker-Basics.md) |
| 把檔案複製到備份硬碟 | 程式碼用**版本控制（Version Control, Git）**，資料用**物件儲存（Object Storage）** | 每次程式碼變更都會記錄是誰改的、為什麼改；資料則放在能保留歷史版本的儲存桶（bucket）裡 | [Git、GitHub 與 Pull Requests](Git-GitHub-and-Pull-Requests.md) |
| 每個月的電費帳單 | **按量計費（Usage Billing）** | 只要資源存在就按小時或按秒計費，一個失誤就可能很快花掉大錢。本專案設有預算上限與成本檢查，會攔截讓預期帳單超標的變更。不過這項檢查只看得到程式碼建立的資源；按流量計費的項目（如頻寬、Functions）或手動在網頁點擊建立的東西，仍需到帳單頁面自行監控 | [雲端計費如何運作](How-Money-Works-in-the-Cloud.md) |

## 閱讀路徑（A reading path）

請按順序閱讀以下頁面。每一篇都很精簡，只講透一個概念，並在結尾指出這個概念在本儲存庫的哪裡出現。

| 步驟 | 頁面 | 讀完後你會懂什麼 |
|---|---|---|
| 1 | [什麼是雲端](What-Is-the-Cloud.md) | 你實際上租到了什麼、為什麼它有公網位址，以及「雲端就是別人的電腦」這句話漏掉了哪些關鍵 |
| 2 | [本專案必備的網路基礎](Networking-Basics-for-This-Project.md) | IP 位址、連接埠（port）、防火牆，以及為什麼一台主機可以上網，同時網際網路上卻沒人連得到它 |
| 3 | [身分、機密與零信任基礎](Identity-Secrets-and-Zero-Trust-Basics.md) | 什麼是機密（secret）、為什麼絕不能寫進檔案、MFA 與 SSH 金鑰的作用，以及去掉行銷話術後的「零信任」真正涵義 |
| 4 | [什麼是基礎設施即程式碼](What-Is-Infrastructure-as-Code.md) | Terraform 與 OpenTofu 是什麼、什麼是 plan 與 state，以及怎麼閱讀這個 repo 裡的程式碼 |
| 5 | [Git、GitHub 與 Pull Requests](Git-GitHub-and-Pull-Requests.md)（從沒用過 Git？先看 [Git 從零開始](../wiki/Git-From-Zero.md)（英文）） | 一個變更如何被提出、經自動化測試檢查、人工審查後合併，以及為什麼連文件都放在 Git 裡 |
| 6 | [容器與 Docker 基礎](Containers-and-Docker-Basics.md) | 容器是什麼、它跟虛擬機（VM）有何不同，以及把 Pi 風格的應用搬上雲端前必須改掉哪些假設 |
| 7 | [雲端計費如何運作](How-Money-Works-in-the-Cloud.md) | 哪些要錢、哪些免費、帳單為什麼會失控，以及本專案如何把帳單變成一個可審查的數字 |
| 8 | [企業工程習慣](Enterprise-Engineering-Habits.md) | 為什麼這個小型實驗室要採用看似「殺雞用牛刀」的做法，以及其中哪些習慣值得帶回自己的環境 |

讀完第 8 步後，請接著走核心路徑的後半段（可對照 [核心路徑繁中導覽](../../README.md) 或 [英文閱讀順序](../wiki/Reading-Order.md)，第 10 步是 [架構概覽](Architecture-Overview.md)，到那時候你就會完全看得懂）；遇到不懂的詞，隨時可以查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

## 跟著實作的三種投入程度

你可以依照三種不同程度來使用這個儲存庫：

**純閱讀，\$0。** 這裡的一切都是公開的，包括程式碼、測試與設計決策。你甚至不需要任何雲端帳號就能在自己電腦上跑測試，因為測試使用的是模擬供應商（fake providers）；[什麼是基礎設施即程式碼](What-Is-Infrastructure-as-Code.md) 會示範怎麼跑。

**建置 Stage 0，\$0。** Stage 0 會建立一個專案、一個私有網路（VPC）與一道防火牆。這些在 DigitalOcean 上都是免費的。你需要一個 DigitalOcean 帳號、一個 Spacelift 帳號與一個 Doppler 帳號，撰寫當下三者皆提供免費方案（請以各家官網定價頁為準，本 repo 不保證永久不變）。詳細步驟見 [Stage 0 指南](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/stages/00-foundation.md)（英文）。

**建置 Stage 1，每月 \$12。** 兩台裝有 Twingate 連接器（connector）的小型 Droplet。這是第一個會產生費用的階段，也是第一個你可以用 SSH 連進去的階段，同時還需要一個 Twingate 帳號。相關步驟見 [Stage 1 指南](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/stages/01-access.md)（英文），預期費用則列在成本頁面中。

無論選擇哪一種，**在註冊任何雲端帳號前，請先讀完 [雲端計費如何運作](How-Money-Works-in-the-Cloud.md)**，並且在建立任何資源之前先設好帳單警示（billing alert）。

## 如何閱讀這些頁面

- 首次出現以**粗體**標示的專有名詞，皆可在 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md) 查到定義。
- 圖表永遠不是唯一的說明。如果某張流程圖一時沒看懂，下方的文字一定會用白話把同一件事講清楚。
- 刻意「先講為什麼（Why），再講怎麼做（How）」。懂了為什麼需要某條防火牆規則，你就能自己寫出下一條；如果只知道怎麼做，你永遠只能照抄。
- 所有嘗試過卻失敗的經驗，全都記錄在 [踩坑與經驗教訓](Lessons-Learned.md) 中——把它當作一份你可以直接避開的清單來讀。
- 凡是頁面中提到供應商價格、額度限制或產品功能，都會標註查核日期。這些數字會變，但背後的推理邏輯不會變。

## 這個專案「不是」什麼

這不是一篇做完就能跑出一個網站的教學。這套環境刻意做得極小：兩台主機、零個對外開放連接埠、唯一一條進入通道。它的價值在於「怎麼建起來的」以及「為什麼這樣設計」，還有每一個決策（包含錯誤的決策）都被誠實記錄下來。如果你想透過做一個成品來學雲端，先挑個小專案動手做出來；然後再回到這裡，學習怎麼把它建到不會被駭（owned）、不會收到天價帳單，而且可以在一個下午內從零完整重建。

## 關於我刻意留白的部分，以及 AI

雖然這個專案是為了幫助你學習，但有些內容我刻意留白、濃縮，或只提供部分引導——因為我和真實業界一樣，不會把所有答案一口一口餵給你，而 AI 也沒辦法替你思考。先靠自己把原理弄懂，之後最多把 AI 當成由你主導與指揮的助手。

老實說，我到現在還是常用傳統方式自己 Google 查資料，因為那通常更快，而且我自己的推理能力比 AI 更好。多練習，你也會越來越上手。AI 是很好的工具，但它並不總是正確或完美，它會同時放大你的強項與弱點。把它當工具，不要當拐杖。

我並不反對 AI。[Scrum Around and Find Out](https://github.com/ChiefGyk3D/scrum-around-and-find-out)、[Department of Internal Arguments](https://github.com/ChiefGyk3D/department-of-internal-arguments)、[FrankenLLM](https://github.com/ChiefGyk3D/FrankenLLM)、[Stream Daemon](https://github.com/ChiefGyk3D/Stream-Daemon)、[Boon Tube Daemon](https://github.com/ChiefGyk3D/Boon-Tube-Daemon)、[Star Daemon](https://github.com/ChiefGyk3D/Star-Daemon)、[Penguin Overlord](https://github.com/ChiefGyk3D/penguin-overlord) 與 [Yo Mama as a Service](https://github.com/ChiefGyk3D/yomama-as-a-service) 全都有各種 AI 功能，我自己也架了 AI 伺服器，而且同時參與了 Anthropic 與 OpenAI 的網路安全計畫。

如果這裡有任何錯誤、令人困惑的地方，或在你的電腦上跑不起來，歡迎告訴我：[如何回饋與開 Issue](../wiki/Give-Feedback-and-Open-an-Issue.md)（英文）有詳細教學，而且完全免費。

下一篇：[什麼是雲端](What-Is-the-Cloud.md)（第一篇入門導讀）。完整中文核心路徑見 [Core Path 繁中導覽](../../README.md)，所有英文路徑與主題分類見 [Reading Order](../wiki/Reading-Order.md) 與 [Contents](../wiki/Contents.md)。
