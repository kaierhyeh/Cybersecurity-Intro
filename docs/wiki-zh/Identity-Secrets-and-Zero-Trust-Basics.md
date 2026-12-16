# 身分、機密與零信任基礎（Identity, secrets and zero trust basics）

> 原文：[Identity-Secrets-and-Zero-Trust-Basics.md](../wiki/Identity-Secrets-and-Zero-Trust-Basics.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

從零開始系列第 3 篇（共 8 篇）。上一篇：[本專案必備的網路基礎](Networking-Basics-for-This-Project.md)。下一篇：[什麼是基礎設施即程式碼](What-Is-Infrastructure-as-Code.md)。

現實世界中大多數的資安外洩一點也不高明——往往只是有人撿到了一組原本該保密的密碼、Token 或金鑰，然後拿去用了。這頁講的是這些東西是什麼、為什麼會外洩、能防止外洩的幾個關鍵習慣，最後再把行銷包裝撕掉，講清楚「零信任（Zero Trust）」到底是什麼意思。

## 身分驗證（Authentication）與授權（Authorization）是兩個不同的問題

**身分驗證（Authentication）**問的是「你是誰？」並核對你的證明：密碼、手機驗證碼、金鑰。

**授權（Authorization）**問的是「這個人被允許做什麼？」並對照權限政策檢查。

一個系統完全可能把第一題做對，卻把第二題做爛。傳統 VPN 最經典的失誤正是如此：進門時的身分驗證做得很嚴謹，但一旦進到裡面，授權就變成「網路連得到什麼你就能碰什麼」——通常權限大得過頭。在腦中把這兩個概念分開，很多資安設計瞬間就會變得很直覺。

## 什麼是機密資訊（Secret）？

**機密（Secret）**是指任何能讓持有者執行動作的字串：登入、呼叫 [API](../wiki/APIs-and-Tokens-From-Zero.md)（英文）、解密資料。如果 API、Token、Scope 或 JWT 對你來說是生詞，建議先看 [API 與 Token 從零開始](../wiki/APIs-and-Tokens-From-Zero.md)（英文）。常見類型如下：

| 類型 | 是什麼 | 長什麼樣子 | 在本專案中的位置 |
|---|---|---|---|
| **密碼（Password）** | 你記在腦中並手動輸入的字串 | `correct horse battery staple` | DigitalOcean、Twingate、Spacelift 與 Doppler 的帳號登入。Droplet 上完全沒有密碼：任何主機帳號都不設密碼。 |
| **API Token**（或 API Key） | 讓程式向服務證明身分的長隨機字串 | `dop_v1_a8f3...`、`dop_` 加上 40 個字元 | 讓 OpenTofu 建立主機的 DigitalOcean Token；Twingate Token；Doppler Token |
| **SSH 金鑰對（SSH Key Pair）** | 兩份成對的檔案：自己留著的**私鑰（Private Key）**，以及給出去的**公鑰（Public Key）** | 公鑰那一半像 `ssh-ed25519 AAAAC3...` | 讓作者登入 connector 的管理員金鑰 |
| **服務帳號 Token（Service Account Token）** | 給「程式」而不是「人類」用的 Token，權限通常很窄 | — | 讓每台 Droplet 向 Twingate 證明自身身分的 connector Token |

一把 Token 的威力跟密碼一樣大，對攻擊者來說往往還更好用：它不經過 MFA、很少被輪換，而且經常在檔案、聊天室與終端機之間被複製貼上。請把每一把 Token 都當成帳號密碼來對待，因為對程式而言，它就是密碼。

## 不談數學，搞懂金鑰怎麼運作

金鑰對（Key Pair）是兩個有特殊數學關係的數字。你保留其中一個（**私鑰，Private Key**），公開另一個（**公鑰，Public Key**）。拿著私鑰，你可以對任何資料產生一個**數位簽章（Signature）**；拿著公鑰，任何人都能驗證這個簽章是否為真，但沒人能偽造一個新的。

當你用 SSH 連線到一台存有你公鑰的主機時，你的用戶端會用私鑰對一筆「本次連線專屬」的資料簽章（它綁定在雙方剛建立的連線工作階段上，拿到別處完全無效）。伺服器再用你的公鑰驗算這個簽章：如果驗算通過，代表只有私鑰持有者才能做出這個簽章，因此伺服器就能確信真的是你。整個過程中，你的私鑰從未離開筆電、網路上沒有傳輸任何可重複利用的憑證，伺服器上也沒有值得偷的東西（公鑰本來就是公開的）。有些較舊的教學會說這是伺服器加密一道挑戰題讓你解密，但現代 SSH 金鑰（如 `ed25519`）靠的是「簽章」而非解密。想透過實作練習區分雜湊（hashing）、加密（encrypting）與簽章（signing），請看 [雜湊、加密與金鑰](../wiki/Hashing-Encryption-and-Keys.md)（英文）。

對比密碼：密碼每次登入都要透過連線傳送、可能被猜出來、可能因為你在別的網站共用密碼而遭外洩，強度完全取決於設定者的習慣。這就是為什麼本專案的 Droplet 只接受金鑰登入——沒有密碼可猜，網際網路上對著每個 SSH 伺服器狂轟的密碼暴力破解流量根本無從下手。

管理自己金鑰的實務守則：

- 使用 `ssh-keygen -t ed25519`。**每台你會打字的裝置配一把獨立金鑰**，不要一把金鑰到處共用。
- 用通行密碼（passphrase）保護私鑰。筆電被偷，不該等於金鑰也被偷。
- 公鑰尾端的註解欄（金鑰後面那串文字）通常包含你的使用者名稱與電腦名稱。在把公鑰放到任何公開處或可能進入日誌的地方之前，先把它清掉。本 repo 就是這麼做的，因為公鑰會寫進 Droplet 首次開機的設定裡。

## 機密為什麼會外洩？

幾乎從來不是因為被「破解」，通常是因為：

- **不小心 commit 進 Git 儲存庫。** 像是 `.env` 檔、含 Token 的設定檔、寫死密碼的腳本。就算下一個 commit 立刻刪掉，它還是永遠留在 Git 歷史紀錄裡，而且自動化機器人在你 push 後幾分鐘內就會把 GitHub 掃過一輪。
- **貼進聊天室、工單或截圖。** 像是終端機截圖裡指令列直接露出整串 Token。
- **被印在日誌（log）裡。** 例如建置工作把環境變數全印出來，或錯誤訊息把請求標頭（request headers）原封不動輸出來。
- **留在 Shell 歷史紀錄裡。** 在提示字元直接打 `export TOKEN=...`，會直接存進 `~/.bash_history`。
- **存在機器上任何人可讀的地方。** 例如權限設太寬的設定檔，或是放在 cloud-init `user-data` 裡、VM 上任何程式都能從 metadata 端點讀出的 Token。本專案的 connector Token 正好就有這最後一個問題，我們在 [威脅模型（Threat Model）](Threat-Model.md) 中如實寫出來，並將修正列為後續工作，而不是假裝沒看到。
- **從不輪換（Never rotated）。** 一把 2021 年發的 Token 如果今天還能用，代表從 2021 年以來的每一次外洩至今都依然有效。

本專案在機密管理上的每一項控制措施，都是衝著上述其中一點來的。

## 解法：機密管理工具（Secrets Manager）與配套紀律

**機密管理工具（Secrets Manager）**是一種只做一件事的服務：安全保管機密。程式在執行當下，拿著一把「只能讀取」的 Token 依名稱去領取所需數值。永遠不把機密寫進儲存庫裡的任何檔案。

本專案使用 Doppler，並執行以下規則：

| 規則 | 擋掉哪一種外洩 |
|---|---|
| **儲存庫裡絕不放任何憑證。** 不放 Token、不放 tenant 名稱、不放帳號 ID。這個 repo 從第一個 commit 起就是公開的，藉此逼自己絕不「暫時先 commit 進去」。 | 誤 commit 機密 |
| **只在 `main` 分支真正執行時才依名稱讀取機密。** Pull Request 的 plan 拿不到任何機密。 | 惡意 Pull Request 把 Token 印出來 |
| **每個讀出來的數值在執行日誌中都會被遮罩（masked）**，且在第一次真實執行時就驗證遮罩確實生效。 | 印在日誌裡 |
| **用互動式提示設定機密，不寫在指令列上。** 執行 `doppler secrets set NAME` 會彈出輸入提示。 | 殘留在 Shell 歷史紀錄 |
| **整條管線只用一把唯讀 Token**，範圍鎖定單一專案與單一環境，且每 90 天到期。 | 永不輪換，並縮小萬一外洩時的爆炸半徑（blast radius） |
| **到期日記錄在密碼管理器中**，輪換步驟白紙黑字寫清楚。 | 永不輪換 |

完整架構（包含哪些機密最後仍會離開 Doppler 落到別處、以及我們怎麼處理它）詳見 [Doppler 與機密管理](Doppler-and-Secrets.md)。那頁裡那張誠實的對照表比任何架構圖都值錢。

## 最小權限原則（Least Privilege）

給每個人和每個程式「剛好能完成工作所需的最小權限」，多一分都不給。這聽起來很理所當然，卻總是被人忽略，因為直接給「admin（管理員）」省事得多。

在本專案中：用來建環境的 DigitalOcean Token 使用的是自訂權限範圍（custom scopes）而非完整權限；有一次執行因為少勾一個 scope 而報錯 `403 You are not authorized`，這件事被記錄在 [踩坑與經驗教訓](Lessons-Learned.md) 裡，當作「這才是對的失敗方式」。Doppler Token 只能讀單一環境、不能寫入。Stage 0 stack 只拿到 DigitalOcean Token；只有 Stage 1 才拿得到 Twingate Token。CI 機器人則完全沒有任何雲端憑證。每一層都在落實最小權限。

## MFA 與身分提供者（Identity Providers）

**MFA（Multi-Factor Authentication，多因素驗證）**是在密碼之外加上第二重證明：驗證器 App 的動態碼、硬體金鑰或手機推播確認。它能把「我拿到你密碼了」變成「我拿到你密碼了，但沒用」。在做任何其他事之前，請先幫你所有雲端帳號開啟 MFA；優先選擇驗證器 App 或硬體金鑰，而非簡訊（SMS）。

**身分提供者（Identity Provider, IdP）**是統一幫你處理所有服務登入的核心服務，像是 Google、Microsoft、Okta——常見的「使用 Google 登入」就是 IdP 在運作。它的價值在於 MFA 政策、密碼規則與「這名員工離職了」的停權控制全部集中在一處。本專案裡的 Twingate 不自己管密碼，而是把登入交給 IdP，讓 MFA 在那裡被統一強制執行。想看一次登入背後實際交換了哪些訊息，請見 [企業身分驗證：SSO、SAML 與 OIDC](../wiki/Enterprise-Identity-SSO-SAML-OIDC.md)（英文）。

## 去掉行銷包裝後的「零信任（Zero Trust）」

舊時代的安全模型像一座城堡：外面築起高牆（防火牆、VPN），裡面卻軟綿綿的，所有機器彼此無條件信任，只因為「大家都在公司內網裡」。每一場「從一台被釣魚的筆電開始、最後整間公司被勒索軟體加密」的災難，都是這套城堡模型瓦解的結果。

**零信任（Zero Trust）**是一種設計原則，而不是某個買回來裝的產品：**永遠不要因為請求「從哪裡來」就給予存取權；要依據「誰在請求」、「請求什麼資源」以及「政策是否明確允許這件事」來決定。** 每次請求、每一次都檢查。

落實到實務上就是：

- 沒有「你連上內網了，所以全部都能連」。權限細分到單一資源（這台主機、這個連接埠）。
- 身分由啟用 MFA 的 IdP 驗證，而不是靠一組共用密碼。
- 身在私有網路（VPC）內本身不代表任何權限；防火牆一樣會過濾機器之間的流量。
- 每個程式持有的東西（Token、金鑰）權限都盡可能縮到最窄，就算程式被攻陷也搞不出大事。
- 所有操作都按「人」與「資源」留下紀錄，永遠能回答「是誰碰了什麼」。

包含真實事件報告的完整論述請見 [為什麼選 ZTNA 而非 VPN](Why-ZTNA-Not-a-VPN.md)。[NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) 是權威定義，該頁也把它逐條對應到本儲存庫上。

一句老實話：**零信任是「轉移信任」，而不是「消滅信任」。** 本專案依然信任 Twingate 的控制平面、Spacelift、Doppler 與 DigitalOcean。[威脅模型（Threat Model）](Threat-Model.md) 把這些都明確列為「接受的風險（accepted risks）」——面對無法消除的信任，這正是負責任的做法。

## 這些概念在 repo 裡的哪裡？

| 概念 | 所在位置 |
|---|---|
| 僅限金鑰、停用密碼、單一使用者、停用 root | `modules/twingate-bootstrap/cloud-init.yaml.tftpl`，詳見 [Droplet 系統強化](Droplet-Hardening.md) |
| 僅在真實執行時依名稱抓取機密並遮罩 | `scripts/spacelift/doppler-env.sh` 與 `.spacelift/config.yml`，詳見 [Doppler 與機密管理](Doppler-and-Secrets.md) |
| 哪個 stack 接收哪個機密 | `.spacelift/config.yml` |
| 逐主機、逐連接埠存取 | `stacks/10-access/main.tf` 中的 `twingate_resource` 區塊：單一位址、TCP 22 埠，不多給其他 |
| 以程式碼定義的管理員群組 | 同檔案中的 `twingate_group.admins`，含拒絕空成員清單的驗證 |
| 接受了哪些風險以及原因 | [威脅模型（Threat Model）](Threat-Model.md) 的接受風險清單 |

## 動手試試看

- 如果你還沒開，今天就立刻幫你的 GitHub 帳號和主要信箱開啟 MFA。
- 執行 `ssh-keygen -t ed25519 -C ""`（空的 `-C` 表示不加註解）產生一對 SSH 金鑰，觀察產生的兩個檔案。打開 `.pub` 結尾的那個——那是你可以分享出去的一半；另一個檔案永遠不要用任何會傳離你電腦的工具打開。
- 搜尋你自己公開的 GitHub repo，找找看有沒有 `password`、`token`、`secret` 這些字眼。如果真的找到，**先去輪換／作廢那把憑證，再從程式碼移除**；單純從 Git 刪除無法抹去歷史紀錄，也阻止不了早已抄走的掃描機器人。
- 想按順序建立上述好習慣，並搭配掃描工具與外洩演練實際練習，請見 [從第一天就管好機密](../wiki/Secrets-From-Day-One.md)（英文）。

下一篇：[什麼是基礎設施即程式碼](What-Is-Infrastructure-as-Code.md)。
