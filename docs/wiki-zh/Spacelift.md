# Spacelift

> 原文：[Spacelift.md](../wiki/Spacelift.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

> 閱讀本頁前：[什麼是基礎設施即程式碼](What-Is-Infrastructure-as-Code.md) 說明了 plan、apply 與 state，[Git、GitHub 與 Pull Requests](Git-GitHub-and-Pull-Requests.md) 說明了 Spacelift 執行前的 PR 與 CI 步驟。
> 想先在自己的帳號裡親手建拆一個 stack，可看實作補充頁 [Spacelift 從零開始](../wiki/Spacelift-From-Zero.md)（英文）。

Spacelift 是 `tofu plan` 與 `tofu apply` 真正執行的地方。它負責保管 state、在每次 apply 前停下來等人工核准，也是本專案永遠不從筆電或 GitHub Actions 套用變更的原因。

## 一次執行的完整生命週期

![圖示：Spacelift 執行生命週期——PR 階段由 GitHub Actions 跑模擬測試且不觸發 Spacelift；合併至 main 後若觸及該 stack 相關目錄則啟動 tracked run、從 Doppler 抓取機密執行 plan，因關閉 autodeploy 須經人工確認後才再次抓取機密並執行 apply](../wiki/images/spacelift-diagram-1.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 40, "padding": 8}}}%%
flowchart TD
    subgraph A["Pull Request 階段"]
        direction LR
        pr["開啟 Pull Request"]:::you
        prop["Push policy：PR 不觸發<br/>任何 Spacelift run"]:::ctrl
        ci["GitHub Actions<br/>tofu test（模擬 provider）、<br/>成本閘道、掃描器"]:::ctrl
        green{{"CI green？"}}:::warn
        pr --> prop
        pr --> ci --> green
        green -- "否" --> pr
    end
    subgraph B["合併階段（Merge）"]
        direction LR
        merge["合併至 main"]:::you
        affected{{"Push policy：此次合併是否改動<br/>此 stack、modules/、hook<br/>或 .spacelift/？"}}:::warn
        skip["不執行<br/>（純文件變更）"]:::ext
        merge --> affected
        affected -- "否" --> skip
    end
    subgraph C["Spacelift 規劃階段"]
        direction LR
        tracked["main 上的 Tracked run"]:::ctrl
        init["before_init hook<br/>從 Doppler 抓取指定機密"]:::secret
        plan["tofu plan"]:::ctrl
        tracked --> init --> plan
    end
    subgraph D["人工決策階段"]
        direction LR
        again["before_apply hook<br/>再次抓取機密<br/>（全新容器環境）"]:::secret
        apply["tofu apply"]:::cloud
        discard["捨棄（Discard）：不做任何變更"]:::ext
        wait{{"Autodeploy 已關閉：<br/>人工審閱 Plan"}}:::warn
        wait -- "確認（confirm）" --> again --> apply
        wait -- "捨棄（discard）" --> discard
    end
    A -- "CI green：是" --> B
    B -- "有改動：是" --> C
    C --> D

    classDef you fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef ext fill:#3b1d1d,stroke:#f87171,color:#fde2e2
    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef secret fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
    classDef warn fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

</details>

> **建議自行留存的截圖檢查：** Spacelift 主控台中某個 stack 的執行畫面（分別截取一次 tracked run 等待確認的畫面，以及若你的方案有啟用 proposed run 時的畫面）。
> 檢查重點：執行類型標示為 tracked 或 proposed、plan 摘要（新增／修改／銷毀數量），以及只有在關閉 autodeploy 時才會出現的 Confirm 與 Discard 按鈕。
> 公開分享前務必遮蔽：網址列與頁首的帳號／組織名稱、自訂 stack 與 space 名稱、commit 作者、Email，以及 plan 輸出中的任何資源 ID。

## 設計決策與理由

### 為什麼不直接在 GitHub Actions 跑 `tofu apply`？

技術上當然做得到，很多教學也這麼做，但有三個硬傷：

- CI 執行器必須持有具寫入權限的雲端 Token，repo 裡每一個工作流（包含未來新增的）只要一個疏忽就可能把它洩漏出來。
- State 必須另找地方存，代表還要額外管一個物件儲存桶與它的憑證。
- 要在 GitHub Actions 裡做出好用的「停下來讓人工審閱 plan 再確認」流程非常彆扭。

Spacelift 把 state 管理、執行 plan、暫停並呈現 Diff 給人類審閱這幾件事一次做好。GitHub Actions 從頭到尾只負責測試，永遠不碰任何雲端憑證（CI 工作流頂端甚至宣告了 `permissions: {}`，再逐一授予每個 job 最小權限）。

### 為什麼 Pull Request 的 plan 拿不到任何憑證？

因為這個儲存庫是公開的。Spacelift 的 proposed run（針對 PR 的規劃執行）跑的是 PR 分支裡的程式碼：provider 設定與 data sources 都能發起任意請求。如果 proposed run 持有 DigitalOcean Token，任何能觸發 PR 執行的人都能寫一段 HCL 把 Token 偷傳出去。

因此 Doppler hook 只有在 **`main` 分支的 tracked 或 destroy run** 時才抓取機密。代價是 PR 階段的 plan 連不上 DigitalOcean、在 provider 初始化就會失敗——但這部分已由 CI 裡使用模擬供應商的 `tofu test` 補上，而真實的 plan 會在合併到 `main` 後由人工審閱確認才套用。

### 為什麼 Pull Request 乾脆完全不觸發 Spacelift？

一個註定失敗的 proposed run 只是噪音：它會在每個 PR 上留下一顆紅燈，久了大家就會養成無視紅燈的壞習慣，比沒有檢查還糟；而且它還會把 PR 程式碼放到掛有 Doppler context 的環境裡執行。因此我們寫了一條 **Push policy**（`.spacelift/policies/push.rego`）來決定哪些 Git 事件才啟動執行：

- 只有推送或合併到 `main` 且改動了該 stack 目錄、`modules/`、機密 hook 或 `.spacelift/` 時，才觸發 tracked run；
- 其他一律不啟動：包括 PR、純文件合併、tag、其他分支與 fork。

這條政策以 [Open Policy Agent](https://www.openpolicyagent.org/) 的 Rego 語法撰寫，並附帶獨立測試（`push_test.rego`）由 CI 在每次 PR 驗證。注意 Spacelift 不會直接從 repo 讀取政策檔，必須在 Spacelift 後台建立並於修改合併後手動更新。

### Push policy 的現實限制：付費方案 vs. 免費方案

這頁把這項限制完整說清楚，其他頁面都會連回這裡：

**Push policies 屬於 Spacelift 的付費功能。** 在免費方案上，這項效果只能達成一半：Spacelift 內建就會忽略超出 stack `project root` 與 `project globs` 範圍的改動，把這些路徑收緊（該 stack 目錄加上 `modules/**`、`scripts/spacelift/**` 與 `.spacelift/**`）就能擋掉純文件 PR 觸發執行；但只要 PR 改到了 stack 程式碼，免費方案下仍會啟動一個因缺憑證而失敗的 proposed run。這是免費方案的真實限制，我們選擇誠實寫下而非隱瞞（設定步驟見 [機密操作手冊第 9 節](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/spacelift-secrets.md#9-the-push-policy)（英文），促成這項改動的紅燈故事見 [踩坑與經驗教訓第 10 則](Lessons-Learned.md#10-a-red-check-from-a-run-that-could-never-pass)）。

### Plan policy：禁止在 Plan 中開公網連接埠

第二條政策 `.spacelift/policies/plan.rego` 會在 apply 前檢查 plan 內容，只要試圖在核心主機上開洞就直接拒絕：包含帶來源位址或 `0.0.0.0/0` 的防火牆入站規則、來自 CIDR 的 AWS ingress 規則，或替 Droplet／AWS 網路開啟 IPv6（僅放行標籤來源的規則可通過）。它也會檢查出站規則：任何觸及整個網際網路的網段（依前綴長度判定，包含 `0::/0`、`0.0.0.0/00`、`/1` 半網段、`/2` 網段及任何 `/8` 或更短的前綴；`/9` 以上不算）除非列於經審查的 `outbound_allowlist` 否則一律拒絕，且永不允許通往全網的 ICMP 或全連接埠規則；在 apply 前值仍未知的規則清單也會被拒絕。防火牆模組測試會在 CI 攔截同樣錯誤，這條政策則是在真正套用前的最後一關再攔一次。

任何刻意例外都必須透過審查後的程式碼變更加入政策檔內的白名單並附上威脅模型說明，無法靠 stack 標籤或 plan 欄位偷渡。詳細白名單結構見下方小節（撰寫此段時該政策已寫完測試、尚未掛載，且同樣受 Spacelift 方案限制，設定步驟見 [機密手冊第 9a 節](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/spacelift-secrets.md#9a-the-plan-policy)（英文）；後續已於 Stage 1 掛載為 `cah-plan`，見 [開發藍圖](Roadmap.md)）。

### Plan policy：防誤刪與禁止 Autodeploy 護欄

同一份 plan policy 也把兩條工程約定變成硬規則：
- **防誤刪（Destroy guard）**：拒絕刪除或替換核心網路元件——包括 VPC、project、firewall、Twingate remote network、AWS VPC／security group，或任何帶 `protected` 標籤的資源。Connector Droplet 刻意不在名單內，因為輪換重建它們是正常受審操作。
- **禁止 Autodeploy**：只要 plan 輸入顯示該 stack 開啟了 autodeploy，直接拒絕套用（無例外；此檢查擋的是 apply，建 stack 的腳本也應一併強制關閉）。

防誤刪例外須以 PR 將 stack ID 與資源位址加入政策檔的 `destroy_allowlist`，套用後再移出。若 stack 採「一服務一 stack」整組拆除模式，可加入 `whole_service_teardown_stacks` 享有一項捷徑：同時刪除防火牆與其保護的 Droplet 時免填白名單（但單獨刪除防火牆或替換仍會被擋）。

### Plan policy 的白名單模型

Plan 裡的資源位址是相對於所屬 stack 的。若多個 stack 共用同一模組，單靠資源位址設例外會一次放行所有 stack。因此兩份白名單都採**先依 `stack id`、再依資源位址（或具名群組）**做鍵值（`stack id` 來自 plan 輸入，分支程式碼無法竄改）。

入站例外每條規則皆需明確列出範圍，不開全站空白支票：

| 欄位 | 意義 |
|---|---|
| `direction` | `inbound`（政策目前僅讀取入站方向） |
| `protocol` | 精確協定，例如 `tcp` |
| `ports` | 精確連接埠範圍，例如 `5201` |
| `sources` | 規則中每一個非標籤來源位址，例如單一 `/32`，或對外公開時的 `0.0.0.0/0` 與 `::/0` |

規則逐條審查，開兩個公網連接埠就得寫兩筆例外；任何缺少欄位或未列項目皆直接拒絕。目前所有白名單皆為空，確保現有 stack 維持最嚴格判定。

### 為什麼關閉 Autodeploy？

每一次 apply 都必須由人類讀過 plan 再按確認。面對會花錢又掌控存取權限的基礎設施，審閱 plan 就是最關鍵的把關——當你以為只是小改設定，plan 卻跳出「1 to destroy」要刪掉 connector 時，這正是需要人類攔截的時刻。

### 為什麼 `before_apply` 要再抓一次機密？

在等待人工按下確認之後，apply 階段可能會在一個全新的容器裡啟動，原本 plan 階段載入的環境變數早已消失。因此 `.spacelift/config.yml` 在 `before_init` 與 `before_apply` 都會載入機密，並由自動化測試確保兩邊清單完全一致。

### 在 Spacelift 內執行 OpenTofu

這些 stack 使用 Spacelift 的 Terraform workflow 搭配 `OPEN_TOFU` 設定，因為當初建帳號時尚未開啟獨立的 OpenTofu 選項。

## 真正的信任邊界是 Spacelift，而不是鉤子腳本

Hook 腳本裡的檢查只能防範無心之失。腳本與 `.spacelift/config.yml` 都是從當前執行的分支讀取的，任何能推送分支並觸發 Spacelift 執行的人都能直接改腳本印出 `$DOPPLER_TOKEN`。真正守住安全的是四件事：

- 儲存庫只有單一寫入者；
- `main` 分支保護（強制走 PR 且須通過 `CI green`）；
- 上述 push policy 徹底禁止 PR 觸發執行（前提是在 Spacelift 內確實掛載）；
- Doppler Token 本身是唯讀且僅限單一設定環境，就算外洩範圍也受限。

特別白紙黑字寫下來，是因為「腳本會檢查執行類型」聽起來像安全控制，但單獨存在時並不是。見 [威脅模型（Threat Model）](Threat-Model.md)。

## 此方案沒有 OIDC 的取捨

最理想的做法是 Spacelift 完全不存長效機密，而是出示短效 OIDC 身分 Token 讓 Doppler 信任。但在這個帳號方案上 Spacelift 並未核發執行身分 Token（經 task run 實測該變數不存在），因此折衷改用 90 天到期的唯讀 Doppler 服務 Token。未來若 OIDC 可用，只需要改動 `doppler-env.sh` 裡的登入步驟即可。

## 多雲環境的隔離原則

當加入 AWS、Azure 或 GCP 的 stack 時，每朵雲都要有各自獨立的 Doppler config 與各自的 Spacelift context（配各自的唯讀 Token），且只掛載到該雲的 stack 上。原因同樣是爆炸半徑：一把 Doppler Token 能讀整個 config，如果把多朵雲的鑰匙混在同一個 config，單一次被入侵的執行就會連帶淪陷所有雲端帳號。專案裡有一支測試專門檢查沒有任何 stack 在 `.spacelift/config.yml` 裡請求別朵雲的機密名稱（詳細說明見 [docs/spacelift-secrets.md](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/spacelift-secrets.md#8a-more-than-one-cloud)（英文））。

## 新增一個 Stack 的步驟

1. 在 Spacelift 建立 stack。DigitalOcean 的 stack 貼上 `cah` 標籤，就會自動掛上 Doppler context 與 push policy；AWS、Azure 或 GCP 的 stack **絕不可**貼 `cah`（否則會誤掛 DigitalOcean context），請改貼專屬雲端標籤，並先掛好 push policy 再掛機密 context。
2. 在 `.spacelift/config.yml` 中以 stack ID 為鍵新增設定，只列出它真正需要的機密。
3. 若相依其他 stack 的 outputs，設定 stack dependencies。
4. 發 PR、等 `CI green`、合併。

機密操作完整手冊見 [Doppler 與機密管理](Doppler-and-Secrets.md) 與 [docs/spacelift-secrets.md](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/spacelift-secrets.md)（英文）。

下一篇：[Doppler 與機密管理](Doppler-and-Secrets.md)（核心路徑第 17 步）。
