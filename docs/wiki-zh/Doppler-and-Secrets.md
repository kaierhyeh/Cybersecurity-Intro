# Doppler 與機密管理（Doppler and secrets）

> 原文：[Doppler-and-Secrets.md](../wiki/Doppler-and-Secrets.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

> 閱讀本頁前：[身分、機密與零信任基礎](Identity-Secrets-and-Zero-Trust-Basics.md) 解釋了什麼是機密、為何會外洩，以及機密管理工具的用途。
> 如果對環境變數或 Shell 腳本不熟，請先看 [終端機與你的第一個腳本](../wiki/Terminal-and-Your-First-Script.md)（英文）。

規則很簡單：**這個儲存庫裡沒有任何一個字元是憑證**，也沒有任何能識別操作者帳號的資訊。所有真實數值全數放在 Doppler。這頁說明每項機密住在哪裡、如何傳進執行環境，以及如何定期輪換。

## 誰持有什麼

![圖示：機密流向——Doppler 的 clouds-against-humanity/prd 存放真實 Token 與識別資訊；Spacelift context cah-doppler 僅持有一把唯讀 DOPPLER_TOKEN；cah-00-foundation 只請求 DIGITALOCEAN_TOKEN，cah-10-access 請求全部所需項目](../wiki/images/doppler-and-secrets-diagram-1.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart LR
    subgraph doppler["Doppler：clouds-against-humanity / prd"]
        dot["DIGITALOCEAN_TOKEN<br/>自訂寫入權限範圍，90 天"]:::secret
        tgt["TWINGATE_API_TOKEN<br/>90 天"]:::secret
        tgn["TWINGATE_NETWORK<br/>tenant 名稱（非憑證但屬帳號識別）"]:::warn
        adm["ADMIN_SSH_PUBLIC_KEY<br/>ADMIN_SSH_KEY_NAME<br/>ADMIN_USER_IDS"]:::warn
    end
    subgraph spacelift["Spacelift context cah-doppler"]
        st["DOPPLER_TOKEN<br/>唯讀、單一環境、90 天、<br/>write-only 變數"]:::secret
    end
    subgraph runs["執行環境（Runs）"]
        r00["cah-00-foundation<br/>請求：DIGITALOCEAN_TOKEN"]:::cloud
        r10["cah-10-access<br/>請求：上述全部"]:::cloud
    end
    st -- "依名稱抓取" --> doppler
    dot --> r00
    dot --> r10
    tgt --> r10
    tgn --> r10
    adm --> r10

    classDef secret fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
    classDef warn fill:#2a2410,stroke:#facc15,color:#fef9c3
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
```

</details>

圖中每個 stack 的「請求（gets）」只是各自**向 Doppler 索取的名稱清單**——對誠實程式碼而言這是最小權限，但並非安全隔離。由於 `DOPPLER_TOKEN` 本身透過掛載的 context 存在於每次執行環境裡，任何能跑進執行環境的惡意程式碼都能直接讀取它並抓出整個 config 裡的所有機密（包含 stack 00 沒要求的項目）。真正擋住惡意程式碼進入執行環境的是 push policy 與寫入權限控管，詳見 [Spacelift](Spacelift.md) 與 [機密手冊第 8 節](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/spacelift-secrets.md#8-known-limits-and-open-checks)（英文）。

其中幾項雖然不是「攻擊者拿到就能登入」的憑證（例如 tenant 名稱、使用者 ID、SSH 金鑰名稱），但它們足以識別個人帳號，而本儲存庫是公開的，所以同樣收進 Doppler。

## 為什麼選 Doppler？

- **單一輪換入口**：在 Doppler 改完值，下一次執行就會立刻生效，不用到處翻 CI 設定與各個 stack 變數。
- **Spacelift 只保管唯一一把機密**：一把鎖定在本專案 `prd` 環境的唯讀[服務 Token](../wiki/APIs-and-Tokens-From-Zero.md#service-accounts-and-personal-tokens)（英文）。就算外洩，它也只能讀這幾個值且無法寫入。
- **跨專案一致性**：作者其他專案也採相同模式（在那些專案中 GitHub Actions 直接透過 OIDC 向 Doppler 領取機密，連 Actions Secrets 都不必存）。

> **建議自行留存的截圖檢查：** Doppler 的 `prd` 設定頁（只拍名稱，數值維持遮蔽）以及 Access 分頁裡的唯讀服務 Token 與到期日。
> 公開分享前務必遮蔽：所有機密數值（絕不要點開顯示再截圖）、Token 本體（建立時只會顯示一次，別截那個視窗）、workspace 名稱與個人 Email。

## 鉤子腳本（Hook）如何運作

`scripts/spacelift/doppler-env.sh` 是唯一會碰到 Doppler Token 的程式碼，以 POSIX `sh` 撰寫（Spacelift 執行器為 Alpine Linux），採「失敗即關閉（fail closed）」原則：

1. **非允許類型直接略過**：只在 `main` 分支的 tracked 或 destroy run 執行；proposed run 與 task run 一律什麼都不抓。
2. **檢查必要設定**：確認 `DOPPLER_TOKEN`、`DOPPLER_PROJECT` 與 `DOPPLER_CONFIG` 皆來自掛載的 context。
3. **安裝經過驗證的 CLI**：透過 HTTPS 下載鎖定版本的 Doppler CLI，並比對鎖定的 SHA-256 校驗碼；只要不符就立刻刪檔並中止執行。
4. **僅依名稱抓取並對應大小寫**：每個 stack 在 `.spacelift/config.yml` 精確列出要抓的名稱。寫成 `TF_VAR_foo=FOO` 代表從 Doppler 抓大寫 `FOO`，再匯出成小寫 `TF_VAR_foo`——因為 Doppler 只允許大寫名稱，而 OpenTofu 嚴格區分 `TF_VAR_` 後面的大小寫。
5. **自動遮罩（Mask）**：每個抓出來的值都傳給 Spacelift 的 `::add-mask`，確保不會以明文出現在執行日誌中。

這支腳本配有專屬測試（`tests/test_doppler_env.py`），在純 `sh` 下模擬 `doppler` 與 `curl`，證明 proposed run、非 `main` 分支、task run 與校驗碼錯誤時都不會洩漏任何機密。

## 哪些機密仍會落在 Doppler 之外？

誠實盤點這張表，比漂亮的架構圖更重要：

| 機密項目 | 還會出現在哪裡 | 緩解措施 |
|---|---|---|
| Twingate connector 的 access 與 refresh tokens | Spacelift 保管的 OpenTofu state，以及 Droplet 的 `user-data` | 標記為 `sensitive`；每台 connector 獨立一把且可撤銷；限制 Spacelift 內誰能讀取 stack state；已實作 metadata 鎖定（預設關閉，待滾動啟用） |
| 管理員 SSH 公鑰 | Droplet 的 `user-data` 與 state | 本身是公開金鑰；已剝除尾端註解，不帶使用者或主機名稱 |

## 金鑰輪換（Rotation）速查

**絕不要把任何 Token 貼到聊天室、Issue、Commit 或日誌裡。**

| 機密項目 | 輪換週期 | 操作步驟 |
|---|---|---|
| DigitalOcean Token | 90 天 | 用相同自訂 scopes 產生新 Token → 執行 `doppler secrets set DIGITALOCEAN_TOKEN`（互動輸入，不留 Shell 歷史）→ 跑一次 stack 00 確認無變更 → 撤銷舊 Token |
| Doppler 服務 Token | 90 天 | 針對 `prd` 產生新唯讀 Token → 替換 Spacelift context 裡的 `DOPPLER_TOKEN` → 跑 stack 00 確認日誌出現 `doppler-env: loaded DIGITALOCEAN_TOKEN` → 刪除舊 Token |
| Twingate API Token | 90 天 | 在 Doppler 替換即可，下一次 tracked run 會自動採用 |
| Connector Tokens | 視需要 | 透過 Spacelift 逐台替換該 connector 的 token 資源（會連帶重建該台 Droplet） |

到期日記錄在密碼管理器裡，不寫進儲存庫。Token 過期時不會有人提前提醒，下一次執行會直接失敗，可對照 [疑難排解對照表](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/spacelift-secrets.md#7-troubleshooting)（英文）快速定位原因。

## 第一次真實執行的兩項必做檢查

有兩件事只能在第一次真正跑 tracked run 時親眼確認：

- 在執行日誌裡搜尋 Doppler Token 前綴（`dop_v1_`），確認它從未出現。萬一出現，立刻撤銷 Token 並修正遮罩作法。
- 確認 hook 從 `/mnt/workspace/source/` 執行，且執行器內具備 `curl`、`tar` 與 `sha256sum`（若缺少會清楚報錯並中止）。

完整操作手冊（含新增機密與升級鎖定的 CLI 版本）見 [docs/spacelift-secrets.md](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/spacelift-secrets.md)（英文）。想把密碼管理器、`.env` 規則、機密掃描與外洩演練變成日常習慣，請看補充頁 [從第一天就管好機密](../wiki/Secrets-From-Day-One.md)（英文）。

下一篇：[CI、測試與成本閘道](CI-Tests-and-Cost-Gate.md)（核心路徑第 18 步）。
