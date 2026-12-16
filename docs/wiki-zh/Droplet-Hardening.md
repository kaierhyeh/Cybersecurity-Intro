# Droplet 系統強化（Droplet hardening）

> 原文：[Droplet-Hardening.md](../wiki/Droplet-Hardening.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

> 閱讀本頁前：`cloud-init` 與 SSH 金鑰的概念已於 [什麼是基礎設施即程式碼](What-Is-Infrastructure-as-Code.md) 及 [身分、機密與零信任基礎](Identity-Secrets-and-Zero-Trust-Basics.md) 介紹。
> 如果對終端機（管線、結束碼、`PATH`）還不熟，請先看 [終端機與你的第一個腳本](../wiki/Terminal-and-Your-First-Script.md)（英文）；如果對 Linux 指令、使用者、`sudo` 或檔案權限陌生，可先看 [企業初學者的 Linux](../wiki/Linux-for-Enterprise-Beginners.md)（英文）。

雲端防火牆是外面的圍牆；這頁講的是房子內部——也就是 `modules/twingate-bootstrap/cloud-init.yaml.tftpl` 在一台 connector Droplet **首次開機、還沒任何人能登入之前**，對作業系統本身做的所有安全強化。

核心指導原則是：**防火牆絕不該是唯一一道防線**（縱深防禦，Defense in Depth）。就算某天防火牆規則寫錯，主機本身依然應該拒絕一切不在設計預期內的存取。

## 首次開機的執行順序

![圖示：首次開機強化流程——依序為身分與設定檔寫入、套件更新與 sysctl/sshd/chrony 套用、以及含金鑰指紋驗證與最多 10 次重試機制的 Twingate 安裝](../wiki/images/droplet-hardening-diagram-1.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}}}%%
flowchart TD
    subgraph A["身分與設定檔"]
        direction LR
        boot["Droplet 開機<br/>標籤已套用、防火牆已生效"]:::cloud
        users["建立 cah-admin<br/>僅限金鑰、無密碼、停用 root"]:::cloud
        files["寫入設定檔<br/>sshd、sysctl、apt、<br/>connector.conf (0600 root)、<br/>每週更新排程"]:::cloud
        boot --> users --> files
    end
    subgraph B["套件與核心參數（sysctl）"]
        direction LR
        pkgs["apt update + upgrade<br/>安裝 unattended-upgrades, chrony"]:::cloud
        sys["sysctl --system<br/>sshd -t 驗過再重啟 ssh<br/>啟用 chrony"]:::cloud
        pkgs --> sys
    end
    subgraph C["具重試機制的 Twingate 安裝"]
        direction LR
        key{"金鑰指紋符合<br/>鎖定值？"}:::warn
        inst["安裝 connector<br/>enable --now"]:::cloud
        act{"服務處於<br/>active？"}:::warn
        retry["等待 30 秒<br/>（最多 10 次）"]:::warn
        fail["明確報錯失敗"]:::ext
        log["寫入安裝日誌<br/>（絕不印出 Token）"]:::cloud
        key -- "是" --> inst --> act
        key -- "否" --> retry
        act -- "否" --> retry
        retry -- "尚有重試次數" --> key
        retry -- "次數用盡" --> fail --> log
        act -- "是" --> log
    end
    A --> B --> C

    classDef ext fill:#3b1d1d,stroke:#f87171,color:#fde2e2
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef warn fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

</details>

## 各項設定的目的

### 登入控管（Login）

| 設定 | 原因 |
|---|---|
| 僅建立單一使用者 `cah-admin` 並配置管理員公鑰 | 單一可稽核身分，不建立預設的 `ubuntu` 使用者。 |
| `lock_passwd: true`、`ssh_pwauth: false` | 沒有密碼可供猜測、釣魚或重複利用。 |
| `disable_root: true` 與 `PermitRootLogin no` | 取得 root 權限一律經由有日誌紀錄的 `sudo`。 |
| `cah-admin` 免密碼 `sudo` | 因為本來就不設密碼；真正的門檻是 SSH 金鑰加上 Twingate 授權。 |

把 SSH 公鑰存進 Doppler 前會先把尾端註解清掉（只留 `<type> <key>`），因為註解常帶著本機帳號與電腦名稱，而公鑰會進入 `cloud-init` 與 state 檔。就算傳進來的公鑰帶了一段註解字詞，模組也會接受並在渲染 `cloud-init` 前剝除，但 Doppler 和 plan 裡仍會留著原值，所以事先清掉依然是最佳做法。

### `sshd` 獨立強化檔（`/etc/ssh/sshd_config.d/99-cah-hardening.conf`）

內容包含：`PasswordAuthentication no`、`KbdInteractiveAuthentication no`、`PubkeyAuthentication yes`、`X11Forwarding no`、`AllowUsers cah-admin`、`MaxAuthTries 3`、`LoginGraceTime 20`。`cloud-init` 在重啟 `ssh` 服務前會先跑 `sshd -t` 檢查語法，避免因為一個打字錯誤就在首次開機時把主機鎖死。

### 網路核心參數（`/etc/sysctl.d/99-cah-hardening.conf`）

- 拒絕接收與發送 ICMP redirects、停用來源路由（source routing）：不讓路徑上的任何裝置竄改路由。
- 開啟 SYN cookies、記錄異常來源封包（martian packets）。
- 反向路徑過濾（Reverse-path filtering）設為**寬鬆模式（`2`）**而非嚴格模式：Droplet 同時有公網與 VPC 兩張網卡，嚴格模式可能會誤丟從第二張網卡回來的合法回應。
- 刻意不動 `ip_forward`：connector 可能需要它。

### 自動更新（Updates）

| 項目 | 排程（主機當地時間，預設美東時間） |
|---|---|
| 安全性更新（`unattended-upgrades`，僅限 security 來源） | 每日 |
| 重開機（僅在更新需要時） | 04:00（a）、05:00（b） |
| Connector 套件更新（cron，依 Twingate 更新指南） | 週日 04:30（a）、05:30（b） |

想從頭了解修補節奏、維護視窗或為什麼容器映像檔不在這些更新涵蓋範圍內，請見 [備份、復原與修補](../wiki/Backups-Recovery-and-Patching.md#patching-cadence-emergencies-and-windows)（英文）；想看背後的日誌、告警與回滾設計，請見 [修補管理與自動安全更新](../wiki/Patch-Management-and-Automatic-Security-Updates.md)（英文）。

Droplet 的時鐘由 `timezone` 變數決定（預設 `America/New_York`），`reboot_times` 與每週更新皆依該時區運作。`timezone` 必須列在 `modules/twingate-bootstrap/timezones.txt` 中（由 `python -I scripts/gen_timezones.py` 產出），拼錯時區會在 plan 階段就直接失敗，而不會開機後默默退回 UTC；改動 `timezone` 會改變 `cloud-init` 並觸發 Droplet 重建。使用 `cron.d` 而非 `cron.weekly`，是因為 `cron.weekly` 會讓兩台 connector 在同一秒鐘觸發更新——違背了雙機錯開永不同時重啟的初衷。

首次開機時常會跟 Ubuntu 自己的 apt 計時器搶 `dpkg` 鎖，設定 `DPkg::Lock::Timeout "300"` 可讓安裝程序乖乖等待而不是直接失敗。

### 時間同步（Time）

以 `chrony` 維持精準時鐘。一旦時鐘偏移，TLS 憑證、Token 有效期與日誌關聯全都會出錯，而且 Stage 2 會把日誌送到 SIEM，時間戳記準確度至關重要。

## 為什麼用 `cloud-init` 而不用 Ansible？

針對兩台完全相同且無狀態的 Droplet，用 `cloud-init` 代表系統強化直接屬於主機定義的一部分：它出現在 plan 裡、在 PR 裡被審查，重建出來的新主機也與舊機分毫不差。不需要第二套工具、不需要維護主機清單（inventory），也不必在強化完成前先開一條 SSH 通道讓外部連進來設定。等到 Stage 3 出現有狀態或會隨時間變動的主機時，組態管理工具自然就有上場的理由。

代價則是只要改動範本就會改變 `user_data`，**強制重建 Droplet**。對兩台無狀態的 connector 來說，一次換一台完全沒有問題。

## Metadata 端點鎖定（已實作，預設關閉）

Droplet 上的任何程序都可以向 `169.254.169.254` 讀取 `cloud-init` 的 `user-data`，而裡面正放著 connector Token。變數 `metadata_lock`（預設 `false`）會新增一張獨立的 `nftables` 規則表 `inet cah_metadata`，拒絕所有連往該位址的出站流量，唯獨放行以 `root` 或 `do-agent` 使用者執行的程序。這個例外很關鍵：DigitalOcean 的監控代理程式以 `do-agent` 執行並透過該位址轉發指標，把它擋掉會默默弄壞主機監控；腳本只在本機存在 `do-agent` 帳號時才放行它，因此同一份範本在沒有這個帳號的 AWS 上也能運作。一個排在 `cloud-final.service` 之後的 systemd 單元會在每次開機套用該規則表，並連動 Ubuntu 的 `nftables.service`（避免對方重啟刷新規則時把它沖掉；與下方主機防火牆相同機制，尚未在真實主機實測）。

開啟此功能會改變 `user_data` 並重建 Droplet，目前**尚未在真實 Droplet 上實測**。導入時請分批滾動：先設 `metadata_lock = true` 與 `metadata_lock_instances = ["a"]`，apply 後測試經 Twingate SSH 登入，確認無誤再改為 `["a", "b"]`。驗證與回滾指令見 [Stage 1 指南](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/stages/01-access.md)（英文）。

## 主機端防火牆（已實作，預設關閉）

目前線上只有 DigitalOcean 雲端防火牆一道入站防線。變數 `host_firewall`（預設 `false`）會在每台 connector 上多加第二道防線：獨立的 `nftables` 規則表 `inet cah_host`，其 input 鏈預設丟棄所有流量，只放行本機迴路（loopback）、出站連線回應、網卡必備的 ICMP/ICMPv6 鄰居探索、DHCPv4 回應、來自 `host_firewall_ssh_sources`（預設為三大私網網段，因為模組本身不知道 VPC 範圍）的 TCP 22，以及開啟遙測時的指標連接埠。不碰出站與轉發鏈，也不碰 metadata 鎖定表。腳本會檢查語法、套用規則、驗證 `sshd` 仍在監聽且 SSH 規則已載入，若失敗則自動刪除該表；同一份範本同時適用 DigitalOcean 與 AWS。（想逐行讀懂並在本機免費實驗室載入這份規則表，見 [手算子網路、NAT 與防火牆](../wiki/Subnets-NAT-and-Firewalls-By-Hand.md#a-rule-set-from-this-repository-the-host-firewall)（英文）。）

開啟同樣會重建 Droplet，且**尚未在真實 Droplet 上實測**。寫錯規則可能把自己鎖在 SSH 門外，因此務必先以 `host_firewall_instances = ["a"]` 單機試跑、驗證 Twingate SSH 正常後再擴展到 `["a", "b"]`。萬一真的失去 SSH，面板的 Droplet Console 理論上是帶外救援管道（未實測），有紀錄的正式退路則是把 `host_firewall` 改回 `false` 透過 OpenTofu 重建主機；若仍連得進去，可執行 `sudo nft delete table inet cah_host` 立即回滾。

`sshd` 刻意維持在 **22 埠**，不換埠號——因為改連接埠只是「靠隱藏求安全（security through obscurity）」，掃描器幾分鐘就能掃完所有連接埠，不會增加任何實質防護。真正的保護來自上述強化措施、零公網入站防火牆，以及只能透過 Twingate 連入私網位址（詳見 [什麼不算真正的防護](../wiki/Plan-for-Failure-Blast-Radius-and-Assuming-Breach.md#what-does-not-count-as-protection)（英文））。

由於 Ubuntu 內建的 `nftables.service` 在啟動、重啟或重載時會執行 `flush ruleset`（套件升級也可能觸發重啟），可能會默默清掉這兩張表，因此兩個自訂 systemd 單元都設定了 `After=nftables.service` 與 `PartOf=nftables.service`（搭配 `ReloadPropagatedFrom=` 與 `ExecReload`），讓系統重啟或重載 `nftables.service` 時自動重跑腳本把規則補回來（採軟相依，即使 `nftables.service` 未啟用仍能啟動；但手動下 `systemctl stop nftables` 仍會清空規則集。此段推論基於 systemd 語意與拆包檢查，尚未於實機驗證）。

## 確保 IPv6 維持關閉

只有連 IPv6 都關緊，「零入站」才算成立。因此 `tests/test_ipv6_closed.py` 會離線檢查 `modules/` 與 `stacks/` 的資源宣告：只要 Droplet 沒寫 `ipv6 = false`、防火牆入站規則出現 `::/0`、VPC/子網帶有 IPv6 設定，或出現 IPv6 相關資源，建置就會失敗（出站規則目的地的 `::/0` 不會報錯，因為主機根本沒有 IPv6 位址可送出）。注意這驗證的是程式碼宣告，線上實機檢查步驟見 [Stage 1 指南](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/stages/01-access.md)（英文）。

## 外部實測工具：零開放連接埠檢查

本頁其他檢查看的都是程式碼或主機內部；`scripts/zero_ports_check.py` 則是**從外部往內看**：在一台不在 VPC 內的機器上，對每台 connector 的公網 IP 嘗試 TCP 連線全部 1 到 65535 埠，只有每一次嘗試都逾時（timeout）才算通過——收到 TCP reset 也算失敗，因為在 DigitalOcean 上被防火牆擋下的封包不該有任何回應。這支腳本在變更防火牆或 Droplet 後由人工執行，CI 無法跑它（因為它需要線上 IP 與唯讀 API Token）。

這支腳本無法手動傳入任意 IP，目標只能從 DigitalOcean API 取得：主機必須帶有基礎標籤、屬於本專案，且數量符合 `--expect-connectors` 指定值；批次之間還會重讀清單，若掃描中途有主機被替換就會捨棄結果。操作細節見 Stage 1 指南。

它**無法證明**的事包括：UDP（沒回應代表 open 或 filtered，需手動用 `nmap -sU` 抽測）、單一來源網路以外的結果（需換另一個網路再測一次才算乾淨）、掃描結束後的未來狀態，以及 API 本身說謊的情況。目前邏輯已透過模擬與 loopback 測試，尚未對真實線上環境執行過。

## 還沒做完的事

- **稽核日誌（Audit logging）**：包含 `auditd` 與把驗證日誌送離本機（檔案完整性監控與告警工具見 [檔案完整性與告警](../wiki/File-Integrity-and-Alerting-Tripwire-AIDE-Wazuh.md)（英文），日誌與偵測規則入門見 [日誌、SIEM 與偵測基礎](../wiki/Logs-SIEM-and-Detection-Basics.md)（英文）），規劃隨 Stage 2 SIEM 串接一併導入。
- **鎖定 Connector 套件版本來源**：待 Twingate 官方提供對應文件後補上。

這些缺口都如實列在 Stage 1 指南與 [威脅模型（Threat Model）](Threat-Model.md) 中——因為只吹捧「做了什麼」、卻不提「還沒做什麼」的系統強化文件，只是行銷文宣。

如果你打算在 Droplet 上架設網站，應用層還需要額外強化，詳見 [WordPress、PHP 安全、WAF 與靜態網站](../wiki/WordPress-and-PHP-Security-WAF-and-Static-Sites.md)（英文）。

下一篇：[OpenTofu、Stacks 與 Modules](OpenTofu-Stacks-and-Modules.md)（核心路徑第 15 步）。
