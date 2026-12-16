# 踩坑與經驗教訓（Lessons learned）

> 原文：[Lessons-Learned.md](../wiki/Lessons-Learned.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

> 先備條件：無硬性要求；讀完 [Spacelift](Spacelift.md) 與 [CI、測試與成本閘道](CI-Tests-and-Cost-Gate.md) 後再讀這頁會更有共鳴，這也是核心路徑把它排在這裡的原因。

這裡記錄建置過程中實際壞掉的東西（以及幾個指南特別警告的陷阱）、背後真正的成因，以及最後怎麼修好的。這些往往是一般教學刻意略過、卻最能幫你省下好幾個除錯夜晚的真實經驗。

## 1. `curl | bash` 回報成功，其實什麼有用的都沒裝好

**症狀：** 第一次建置用管線把 Twingate 的 `setup.sh` 餵給 `bash`。兩台 Droplet 開起來後 `twingate-connector` 套件有裝，卻沒有 `/etc/twingate/connector.conf`，服務也從未啟動，但 `cloud-init` 日誌居然寫著安裝成功。

**真正原因：** 兩個問題疊加：
- 透過管線灌給 `bash` 的腳本是邊讀邊執行的；只要過程中任何指令（例如 `apt` 套件設定）讀取了標準輸入（stdin），就可能把剩餘的腳本內容吃掉，導致後面的指令無聲無息沒跑（這是最可能的主因，尚未百分百實證）。
- 管線的結束碼取決於最後一個指令，它回傳 `0`，所以日誌照樣記成成功。

**解法：** 停止把安裝腳本直接 pipe 進 Shell。改由 `cloud-init` 親自寫出設定檔、比對鎖定金鑰指紋後加入 Twingate 的 apt 套件庫、安裝套件並啟用服務，而且只有在 `systemctl is-active` 確認服務真的活著才算成功；整段在 `bash -o pipefail` 下執行，失敗則每隔 30 秒重試，最多 10 次。

**教訓：** 「指令回傳 exit code 0」與「東西真的能運作」是兩回事——請檢查最終狀態，別只看結束碼。

## 2. Connector 之間 SSH 逾時了兩次

**症狀：** 透過 Twingate SSH 連 `connector a` 自己的位址沒問題，但連 `connector b` 時偶爾會在 SSH banner 交換階段逾時。

**真正原因：** Twingate 可能會把連往 `b` 的流量交由 `connector a` 轉送；接著 `a` 會在 VPC 內連向 `b` 的 TCP 22，而 DigitalOcean 防火牆同時過濾 VPC 內部流量。在零入站規則下，`b` 直接把封包丟掉了。

**第一次修正（不完整）：** 在 connector 防火牆加上一條入站規則（允許來自 connector 標籤的 TCP 22）——結果**還是逾時**。

**為什麼：** DigitalOcean 防火牆只對既有連線的「回應封包」是狀態式的；發起一條**新的**出站連線仍需要出站規則。Connector 防火牆只放行了出站 443、80、53、Relay 範圍與 UDP，沒開 TCP 22，所以 `a` 連 SYN 封包都送不出去。

**真正解法：** 補上一條對稱的出站規則（允許 TCP 22 連往 connector 標籤），且兩條規則都用標籤、絕不寫 IP。

**教訓：** 當雲端防火牆同時過濾東西向流量時，每條連線都要檢查「發送端准不准送」和「接收端准不准收」兩頭；並詳讀廠商的高可用建議：Twingate 明確指出同一個遠端網路裡的每台 connector 都必須對每個資源具備相同的可達性（[connector best practices](https://www.twingate.com/docs/connector-best-practices)）。

## 3. 早就存在的 SSH 金鑰

**症狀：** Apply 報錯 `422 "SSH Key is already in use"`。

**真正原因：** Stack 試圖新建註冊管理員公鑰，但同一把公鑰早就存在 DigitalOcean 帳號裡，API 拒絕重複註冊。

**解法：** 改用 `data` source 依名稱查詢既有金鑰，而不由 stack 建立。如此一來 stack 不擁有這把金鑰，拆除 stack 時也不會誤刪它。

**教訓：** 不是所有用到的基礎設施都該由這份程式碼建立；跨專案共用、長壽命的資源適合「引用（reference）」而非「擁有（own）」。

## 4. 手動建立的 Twingate Site 跟程式碼撞名

**陷阱：** 現在 stack 會自己建立 Twingate remote network；如果之前手動建過同名 site，apply 就會失敗或留下重複項目。

**解法：** Apply 前先刪除或改名手動建立的 `access-<region>` site，這一步已補進初始化操作手冊。

**教訓：** 把資源從「手動點擊」搬成「程式碼管理」時，記得先清掉手動版，否則就會出現雙胞胎。

## 5. 首次開機跟 Ubuntu 搶 `dpkg` 鎖

**症狀：** 首次開機安裝套件時偶發性失敗。

**真正原因：** Ubuntu 內建的 `apt-daily` 與 `unattended-upgrades` 計時器也會在首次開機啟動並佔住 `dpkg` 鎖。

**解法：** 在 apt 設定檔加上 `DPkg::Lock::Timeout "300";`，讓 `apt` 最多等五分鐘拿到鎖，而不是立刻失敗。

## 6. Doppler 變數名強制大寫，OpenTofu 卻區分大小寫

**陷阱：** 匯出大小寫錯了並不會報錯，OpenTofu 只會假裝沒看到它。OpenTofu 的變數 `foo` 只認精確的環境變數 `TF_VAR_foo`；但 Doppler 只允許大寫名稱，所以 `TF_VAR_FOO` 永遠對不上。

**解法：** 讓 hook 支援 `TF_VAR_foo=FOO` 映射語法：從 Doppler 抓大寫 `FOO`，匯出為小寫 `TF_VAR_foo`。

## 7. 原本設計要用 OIDC，結果帳號方案不支援

**症狀：** 原計畫讓 Spacelift 用短效 OIDC Token 向 Doppler 驗證，完全不存長效機密。

**真正原因：** 當前 Spacelift 方案不核發 run identity token——跑一次 task run 實測，該環境變數根本不存在。

**折衷解法：** 改用 90 天到期、限單一環境的唯讀 Doppler 服務 Token，並在 Spacelift context 設為 write-only；如實記錄為已知限制，並保留未來 OIDC 可用時只需改一行登入步驟的結構。

**教訓：** 圍繞某項平台功能做架構設計前，先在**你實際使用的方案等級**上驗證它真的存在；被迫折衷時要誠實寫成「備案」，別包裝成理想設計。

## 8. 「日誌會自動遮罩」必須親眼驗證，不能用猜的

Spacelift 文件提到 `::add-mask` 可遮罩數值，但沒說清楚那一行遮罩指令本身會不會露出來。因此在第一次 tracked run 刻意加上一道驗證：在日誌裡搜尋 Doppler Token 前綴，確認它完全沒出現。信任、然後驗證、然後把「已驗證」寫進文件。

## 9. 重建雲端帳號：你以為理所當然的四件事全都不再成立

當 DigitalOcean 帳號重建並重新部署時，有四件第一次成功的事全炸掉了，而且每一件只有打到真實 API 才會暴露：

- **Token 權限範圍（Scopes）要靠實跑驗證，不能只看筆記表**：第一次 plan 讀 SSH 金鑰就報 `403 You are not authorized`——新 Token 漏勾了 `ssh_key: read`，且 DigitalOcean Token 建立後無法修改只能重發。排錯要看真實錯誤碼（403 是權限，不是「找不到金鑰」）。
- **最便宜的 Droplet 規格不是每個區域都有**：報錯 `422 Size is not available in this region`。新帳號在 `nyc3` 買不到 \$6 的 `s-1vcpu-1gb`，而較新的美國機房（亞特蘭大、里奇蒙、堪薩斯城、曼菲斯）1 GB 起跳就要 \$18，所以最後改選多倫多（`tor1`）的 \$6。設計規格前先問 API：`GET /v2/sizes` 與 `GET /v2/regions`。
- **預設 VPC 不能刪，而且整個帳號跨區域的 VPC 網段都不能重疊**：換區域會觸發替換 VPC，結果報 `403 Can not delete default VPCs`（區域內第一個 VPC 會自動成為預設且不可刪；plan 裡早就有 `default = true` 的線索）。最後靠 `tofu state rm` 讓 OpenTofu 放手不管那個空且免費的舊 VPC，同時換一個全新網段（因為同網段就算跨區域也會報 `422` 重疊錯誤）。
- **Stack 相依會自動觸發下游執行**：當 `foundation` 跑完，Spacelift 自動幫 `access` 啟動了一次執行；人工又手動按了一次結果排進重複佇列。手動觸發前先看一眼執行清單。

**教訓：** 面對全新帳號，要有心理準備第一次 apply 就是拿來摸清帳號真實限制的；把每個階段切小、讓前面階段零費用，失敗成本才會低。

## 10. 一顆永遠不可能變綠的紅燈

**症狀：** 一個只改了 Wiki 和 README 的 Pull Request，收到了一顆紅色的 `spacelift/cah-10-access` 檢查。雖然所有 GitHub Actions 與 `CI green` 全綠、依然可以合併，但畫面看起來就是壞的。

**真正原因：** Spacelift 自動替該 PR 啟動了 proposed run 並回報結果；但本專案刻意不給 proposed run 任何憑證，所以它每次一定在 provider 階段失敗。這顆檢查什麼都沒測，只會穩定亮紅燈。

**解法：** 寫了 Spacelift push policy（`.spacelift/policies/push.rego`），徹底不對 PR 啟動執行，只在合併到 `main` 且觸及相關檔案時才跑 tracked run（PR 改由 GitHub Actions 的模擬 `tofu test` 把關），並把測試該 policy 的工作直接整合進共用函式庫 GYST 的 `tofu-ci.yml`。

**接著遇到第二個驚喜：** 進後台卻找不到 Policies 選單——翻文件才發現 push policies 屬於付費功能！免費方案上只能靠收緊每個 stack 的 `project root` 與 `project globs` 擋掉純文件 PR，卻擋不住改到 stack 程式碼的 PR 跑出紅燈 proposed run。

**教訓：**
- **註定失敗的檢查比沒有檢查更糟**——人會習慣無視紅燈，等到下次真的出事時也會順手忽略。
- **使用前先確認方案等級支不支援**（跟第 7 則 OIDC 一模一樣的教訓，學了第二次）。
- **不只測試政策本身，還要測試緩解行為**（測純文件 PR 確實不啟動，也測帶著 PR 資訊合併到 `main` 時確實會部署，免得把正式部署一起擋死）。
- **所有類似專案都需要的功能，直接放進共用函式庫**，別到處複製貼上導致漂移。

下一篇：[開發藍圖（Roadmap）](Roadmap.md)（核心路徑第 21 步，最終篇）。
