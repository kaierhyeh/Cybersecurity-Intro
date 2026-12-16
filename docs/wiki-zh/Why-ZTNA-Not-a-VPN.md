# 為什麼選 ZTNA 而非 VPN（Why ZTNA and not a VPN）

> 原文：[Why-ZTNA-Not-a-VPN.md](../wiki/Why-ZTNA-Not-a-VPN.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

> 如果「port」、「firewall」、「inbound」或「MFA」還是生詞，請先看 [本專案必備的網路基礎](Networking-Basics-for-This-Project.md) 與 [身分、機密與零信任基礎](Identity-Secrets-and-Zero-Trust-Basics.md)——這頁是論證，那兩頁是詞彙表。如果對「TLS」或「憑證（certificate）」還模糊，可先看 [網頁請求如何運作](../wiki/How-a-Web-Request-Works.md)（英文）。

想從家裡連上幾台雲端 Droplet，最直覺的做法就是架一個 VPN：裝上 WireGuard 或 OpenVPN、開一個 UDP 連接埠，一個下午就能搞定。但本專案刻意不這麼做。這頁會說清楚背後原因、這套推論在什麼範圍內成立，以及在哪些情況下並不適用——因為「VPN 很爛、零信任很棒」只是口號，而相信口號正是人們最後替舊 VPN 設備貼上一張「零信任貼紙」就草草了事的原因。

## 重點摘要（TL;DR）

- 傳統遠端存取 VPN 只回答一個問題：「這個人能不能進這個網路？」回答完就退場了；進去之後能碰什麼，全看內網剩下的防護。
- **ZTNA（Zero Trust Network Access，零信任網路存取）**在每一次連線時都回答不同的問題：「這個人**此時此刻**，有沒有權限連到**這一台主機的這一個連接埠**？」若答案是否，這台主機對他來說連路由都找不到。
- VPN 模型在真實資安事件報告中最常出現的幾種情境下潰敗得很徹底：帳密外洩、暴露於公網的 VPN 設備被入侵，以及攻陷一個立足點後的橫向移動（lateral movement）。
- 在本儲存庫裡，ZTNA 同時意味著**每台 Droplet 零公網入站連接埠**。Connector 主動向外撥號，外面沒有任何監聽程式可供掃描、暴力破解或丟漏洞利用程式。
- 我自己現在還是會用 VPN，但只做一件事：假裝人在另一個國家好讓串流平台播放區域限定內容。那是「切換地理位置」的工具，不是資安控制措施。

## 先分清楚：有兩種完全不同的東西都叫「VPN」

| 面向 | 遠端存取 VPN（Remote-access VPN） | 商業「隱私」VPN |
|---|---|---|
| 常見例子 | WireGuard、OpenVPN、IPsec、Cisco AnyConnect、GlobalProtect、Ivanti/Pulse、FortiGate SSL VPN | 贊助每個 YouTube 影片的那幾家 |
| 用途 | 把你的裝置放進某個私有網路裡 | 讓你的網路流量從別人的 IP 位址出去 |
| 你信任誰 | 維運 VPN 閘道器的人，以及閘道器後方的整個內網 | VPN 公司（取代原本的 ISP） |
| 與本專案有關嗎？ | 有，它是 Twingate 的替代方案 | 只在本頁最後討論 |

本頁絕大部分都在討論第一種。

## 遠端存取 VPN 實際上做了什麼

![圖示：遠端存取 VPN 架構——網路邊界的 VPN 閘道器在公網連接埠監聽，攻擊者可掃描或攻擊預驗證漏洞，而合法使用者驗證一次後就能取得通往整個私有子網的路由](../wiki/images/why-ztna-not-a-vpn-diagram-1.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart LR
    attacker["網際網路上的任何人"]:::ext
    user["你的筆電"]:::you
    subgraph edge["網路邊界（Network edge）"]
        vpn["VPN 閘道器<br/>在公網連接埠監聽"]:::warn
    end
    subgraph lan["私有網路（連上後幾乎全區可達）"]
        a["網頁主機"]:::cloud
        b["資料庫"]:::cloud
        c["管理後台"]:::cloud
        d["那台沒人記得打補丁<br/>的遺忘主機"]:::warn
    end
    attacker -- "掃描、暴力破解、<br/>利用未驗證前漏洞" --> vpn
    user -- "驗證一次" --> vpn
    vpn -- "給你通往整個<br/>子網的路由" --> lan

    classDef you fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef ext fill:#3b1d1d,stroke:#f87171,color:#fde2e2
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef warn fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

</details>

這張圖裡的兩個特性，幾乎造就了後面所有的問題：

1. **大門直接開在網際網路上。** VPN 閘道器必須接收來自全世界的封包，合法使用者才連得上。它的驗證程式碼是在「還不知道你是誰」之前就先執行的。
2. **驗證換來的是「網路可達性」，而不是「單一資源存取權」。** 通道建立後，裝置就身處「內部」；它能碰到什麼取決於路由表和內網主機間還有多少防火牆——而在多數網路裡，內網防火牆往往比大家以為的還少。

## ZTNA 改採什麼做法？

![圖示：ZTNA 架構——Connector 僅主動出站連線至 Controller、不對公網監聽；使用者向 Controller 取得簽章 ACL 後，建立僅針對單一資源與單一連接埠的 TLS 通道](../wiki/images/why-ztna-not-a-vpn-diagram-2.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart LR
    attacker["網際網路上的任何人"]:::ext
    user["你的筆電<br/>Twingate client"]:::you
    ctl["Controller<br/>身分、MFA、簽章 ACL"]:::ctrl
    subgraph lan["私有網路"]
        conn["Connector<br/>主動出站，不監聽公網連接埠"]:::cloud
        a["網頁主機"]:::cloud
        b["資料庫"]:::cloud
        c["管理後台"]:::cloud
    end
    user -- "我是誰？我能連什麼？" --> ctl
    conn -- "僅主動出站" --> ctl
    user == "單一資源專屬 TLS 通道：<br/>管理後台 TCP 443" ==> conn
    conn --> c
    attacker -. "沒有任何可連線目標" .-x lan

    classDef you fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef ext fill:#3b1d1d,stroke:#f87171,color:#fde2e2
    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
```

</details>

在 Twingate 的設計裡，Controller 會簽發一份具數位簽章的存取控制清單（signed ACL）給用戶端；用戶端只攔截清單內位址的流量；Connector 在轉發前會再次驗證用戶端簽章與 ACL 聲明。用戶端與 Connector 之間走的是憑證鎖定（certificate-pinned）的 TLS 通道；若無法點對點直連則由 Relay 中繼轉送，但 Relay 永遠不會解密這條加密連線。（參考 [How Twingate works](https://www.twingate.com/docs/how-twingate-works)、[Understanding relays](https://twingate.com/docs/understanding-relays)）

留意消失了哪兩樣東西：**公網監聽埠**，以及「只要在內網就全通」的概念。

## 逐一對照威脅模型

這才是整場論辯的核心。說誰「比較不安全」必須針對具體威脅才有意義，以下逐條對照：

| 威脅情境 | 使用遠端存取 VPN | 使用本專案建置的 ZTNA |
|---|---|---|
| **全網掃描與攻擊存取閘道器** | 閘道器是公開目標，跑著龐大的預驗證程式碼——這是近年遭利用最嚴重的邊界設備類別（見下方案例）。 | 沒有任何公網監聽器。Connector 只主動出站；Droplet 防火牆零公網入站規則，外部無從下手。 |
| **密碼遭竊或重複使用** | 密碼（加上 MFA，前提是*每個*設定檔都有強制開 MFA）即可換取整張內網的存取權。 | 帳密只能存取該使用者所屬群組被分配到的資源（這裡是單一主機單一連接埠），且登入交給 IdP 統一強制 MFA。 |
| **被遺忘的舊帳號／設定檔** | 一個過時設定檔就是整張內網的入口。 | 就算有過時帳號，權限依然被群組鎖死，而且群組以程式碼管理，移除權限就是一次可審查的 PR。 |
| **攻陷單點後的橫向移動（Lateral Movement）** | 遭入侵的主機或筆電能觸及路由表允許的所有目標。 | 用戶端只路由 ACL 內的資源；DigitalOcean 端防火牆也同時過濾 VPC 內部流量，除非有標籤規則放行，否則 Droplet 彼此不通。 |
| **端點遭入侵（筆電中惡意程式）** | 惡意程式搭著 VPN 通道獲得與使用者相同的整網存取權。 | 惡意程式只拿到該使用者的*單一資源*存取權，範圍小得多（但非零——ZTNA 無法讓中毒的筆電變安全）。 |
| **內部人員或權限過大的帳號** | 粒度粗：常常只有一個「VPN 使用者」大群組。 | 粒度細：權限定義到單一資源與單一連接埠。 |
| **稽核：誰碰了什麼** | 日誌只看得到某個通道 IP 在傳封包。 | 精準記錄到「哪位使用者存取了哪個資源」。 |
| **連線路徑的可用性（Availability）** | 完全由你自己掌控。 | 依賴廠商的控制平面。**這一點確實是 VPN 佔上風**（詳見下方誠實檢討）。 |

### 公網閘道器遭攻破絕非假設性問題

近幾年來，遠端存取 VPN 設備一直是國家級駭客與勒索軟體集團最穩定的初始入侵管道之一。以下僅列舉一小部分：

- **Ivanti Connect Secure（2024）**：身分驗證繞過（[CVE-2023-46805](https://nvd.nist.gov/vuln/detail/CVE-2023-46805)）串聯指令注入（[CVE-2024-21887](https://nvd.nist.gov/vuln/detail/CVE-2024-21887)）。CISA 於 2024 年 1 月 19 日發布緊急指令 ED 24-01 要求聯邦機構立即緩解、追查入侵並重置憑證，揭露後數週內研究人員估計全球約有 2,100 台設備受害（[The Hacker News 報導](https://thehackernews.com/2024/01/cisa-issues-emergency-directive-to.html)）。
- **Palo Alto GlobalProtect（2024）**：[CVE-2024-3400](https://nvd.nist.gov/vuln/detail/CVE-2024-3400)，閘道器的未經驗證指令注入漏洞，在修補程式發布前就已遭實際利用。
- **Citrix NetScaler「Citrix Bleed」（2023）**：[CVE-2023-4966](https://nvd.nist.gov/vuln/detail/CVE-2023-4966) 從閘道器洩漏工作階段 Token，讓攻擊者完全跳過密碼與 MFA。
- **Fortinet FortiOS SSL VPN**：[CVE-2018-13379](https://nvd.nist.gov/vuln/detail/CVE-2018-13379)，路徑遍歷漏洞可直接讀出設備上的帳密檔；修補多年後，靠它收割的憑證仍在公開外流（想學怎麼逐欄讀懂這筆 CVE 紀錄，見 [白話解說常見威脅](../wiki/Threats-in-Plain-Words.md#reading-a-cve-record-the-one-from-core-step-11)（英文））。
- **Pulse Secure（2019）**：[CVE-2019-11510](https://nvd.nist.gov/vuln/detail/CVE-2019-11510)，未經驗證任意檔案讀取，遭大量用來竊取帳密與工作階段資料。

背後共同的模式才是重點：那台負責驗證身分的設備，跑著大量匿名攻擊者在**驗證之前**就能觸及的程式碼。每一次出洞都是「立刻打補丁否則等著被駭」的緊急危機。完全沒有入站監聽器的架構，從根本上消除了這一整類問題。

### 憑證遭竊同樣不是假設性問題

2021 年 5 月的 Colonial Pipeline 勒索軟體攻擊，根據該公司執行長於 2021 年 6 月 8 日在美國參議院的證詞，起因就是一個原本早該停用、只靠密碼且沒有開啟 MFA 的舊版 VPN 設定檔（[Dark Reading 報導](https://www.darkreading.com/cyberattacks-data-breaches/colonial-pipeline-ceo-ransomware-attack-started-via-pilfered-legacy-vpn-account)）。一個被遺忘的帳號、一組密碼、整張內網失守——這就是傳統 VPN 失敗模式的最佳寫照。

### 政府機構的指導方向也一致轉向

- 2021 年 9 月，NSA 與 CISA 發布 [Selecting and Hardening Remote Access VPN Solutions](https://media.defense.gov/2021/Sep/28/2002863184/-1/-1/0/csi_selecting-hardening-remote-access-vpns-20210928.pdf)——光是需要出一份專文教大家怎麼強化 VPN，本身就說明了很多事。
- 2024 年 6 月，CISA、FBI 與紐西蘭、加拿大夥伴機構聯合發布 [Modern Approaches to Network Access Security](https://cisa.gov/resources-tools/resources/modern-approaches-network-access-security)，剖析傳統遠端存取與 VPN 的風險，並呼籲組織轉向 Zero Trust、SSE 與 SASE 模型（[公告](https://cisa.gov/news-events/alerts/2024/06/18/cisa-and-partners-release-guidance-modern-approaches-network-access-security)）。
- [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) 是零信任架構的權威定義，以下直接對應到本儲存庫。

## 本儲存庫如何對應 NIST SP 800-207

| 零信任核心原則（改寫自 NIST SP 800-207） | 在本專案中的落實位置 |
|---|---|
| 所有資料來源與服務皆視為獨立資源 | 每台主機都是獨立的 `twingate_resource`；沒有「放行整個 VPC」這種資源。 |
| 無論網路位置為何，所有通訊皆須加密與保護 | Client 到 Connector 採憑證鎖定 TLS；就算身在 VPC 內部也不具特權，防火牆照樣過濾內部流量。 |
| 權限以「單次工作階段、單一資源」為粒度授予 | Twingate 每次連線皆核對簽章 ACL，Connector 再覆驗一次。 |
| 存取由動態政策決定 | Twingate 群組成員在 `stacks/10-access` 中以程式碼管理。 |
| 持續監控資產的完整性與安全態勢 | Stage 2 會把 connector 與存取日誌送往地端 SIEM。尚未完成，誠實列於 [開發藍圖](Roadmap.md)。 |
| 存取前嚴格執行身分驗證與授權 | 先經 IdP 登入、再驗 ACL、最後用 SSH 金鑰驗證單一允許使用者。 |
| 盡可能收集資訊以持續強化安全態勢 | 同樣屬於 Stage 2。 |

## 誠實檢討：ZTNA 不是萬靈丹，哪些情況下 VPN 其實很好用

有價值的反對意見勝過一味自我肯定，對自己也一樣：

**WireGuard 不等於笨重的 SSL VPN 設備。** WireGuard 對未驗證封包完全不回應、程式碼精簡，安全紀錄遠勝上面那些企業設備。如果把 WireGuard 搭配嚴格的逐節點 `AllowedIPs` 和紮實的內網防火牆規則，就能補上很大一部分差距。但它沒改變的是底層**模型**：授權依然以「這個節點能路由到哪些子網」為單位、依然有一個監聽中的 UDP 連接埠，而且想把「逐人、逐資源政策＋身分提供者（IdP）」整合進去得靠自己手工打造。問題從來不在加密演算法，而在「連上來就在內網裡」的模型。

**點對點站台互連（Site-to-site tunnels）是另一種需求。** 用 IPsec 或 WireGuard 把你掌控的兩個網路（例如家裡實驗室與機房機櫃）接起來完全正常也很好用。ZTNA 解決的是讓「人與服務」存取「特定資源」，而不是把兩張網路黏在一起。

**你必須信任 ZTNA 廠商的控制平面。** Twingate 的 Controller 負責核發 ACL，理論上如果它遭入侵，就能核發不該核發的權限。本專案的緩解措施是：登入委派給 IdP（在那裡強制開 MFA，詳見 [企業身分驗證：SSO、SAML 與 OIDC](../wiki/Enterprise-Identity-SSO-SAML-OIDC.md#why-identity-is-the-new-perimeter-and-how-ztna-uses-the-idp)（英文））、每個資源鎖定單一主機與單一連接埠、資料路徑端對端加密直達我自己跑的 Connector，而且 Droplet 上的 SSH 金鑰是第二道獨立大門。如果你無法接受這種第三方信任取捨，也有自架方案可選：[OpenZiti](https://openziti.io/)、[NetBird](https://netbird.io/)，以及 [Headscale](https://github.com/juanfont/headscale)（Tailscale 用戶端的自架控制伺服器）——但代價是你要自己維運、修補並保護那台控制平面主機，那本身就是一份資安工作。

**可用性取決於廠商。** 如果 Twingate 的控制平面當天故障，這些 Droplet 的存取也會受影響。兩台 Connector 防得住其中一台主機掛掉，防不住廠商中斷。本專案在 [Stage 1 指南](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/stages/01-access.md)（英文）裡記載的救援方式，是直接透過 Spacelift 重建無狀態 Droplet（這條路完全不需要 Twingate）。在實驗室裡這是可接受的取捨；正式商用系統則可能會保留一條嚴格限縮的緊急破窗路徑（break-glass path）。

**ZTNA 救不了已經中毒的筆電。** 它能把[爆炸半徑（Blast Radius）](../wiki/Plan-for-Failure-Blast-Radius-and-Assuming-Breach.md#three-ideas-defined-once)（英文）縮減到該使用者原本有權存取的資源，但端點防護、系統更新與裝置健康檢查依然不可或缺。

## 為什麼具體選了 Twingate？

- **僅出站連接器（Outbound-only connectors）**：正是這個特性讓每台 Droplet 都能維持零公網入站規則。
- **逐資源權限即程式碼**：[Twingate OpenTofu/Terraform provider](https://registry.terraform.io/providers/Twingate/twingate/latest) 可管理 sites、connectors、groups 與 resources，讓存取政策也能像其他東西一樣在 PR 中審查。
- **不必自己看顧控制伺服器**：不需要多養一台控制平面 VM 去修補、備份與防禦。
- **貼近真實企業導入 ZTNA 的方式**：這正是教學儲存庫的初衷。

Twingate（以及 Spacelift 與 Doppler）的免費與付費方案限制在 [docs/cost.md](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/cost.md) 中刻意標為未驗證，使用前請務必自行核對官網。

## 為什麼我不再到處開 VPN（除了跨區）

我以前幾乎什麼事都掛 VPN，後來把每個用途重新拆解後變成這樣：

![圖示：依真實目的選擇工具——連自家服務選 ZTNA、公共 Wi-Fi 靠 HTTPS 與加密 DNS、躲 ISP 只是把信任從 ISP 轉給 VPN 公司、跨區看串流選商業 VPN、站台互連選 Site-to-site WireGuard/IPsec](../wiki/images/why-ztna-not-a-vpn-diagram-3.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart TD
    q{"你真正想達成的<br/>是什麼目的？"}:::you
    q --> r1["從外面連回自己的服務"]:::you
    q --> r2["在飯店或咖啡廳<br/>公共 Wi-Fi 保護安全"]:::you
    q --> r3["不讓 ISP 看到瀏覽紀錄"]:::you
    q --> r4["觀看只有其他國家<br/>有版權的影音內容"]:::you
    q --> r5["連接兩個自己掌控的網路"]:::you
    r1 --> a1["ZTNA。<br/>逐資源授權、零開放連接埠。"]:::ctrl
    r2 --> a2["HTTPS + 加密 DNS 已涵蓋大部分保護。<br/>VPN 大多只是多了一個看到你中繼資料的對象。"]:::cloud
    r3 --> a3["商業 VPN 只是把可見度從 ISP 轉移給 VPN 公司。<br/>挑你比較沒那麼不信任的那一方。"]:::warn
    r4 --> a4["商業 VPN。<br/>這正是它名副其實的用途。"]:::cloud
    r5 --> a5["Site-to-site WireGuard 或 IPsec。<br/>依然是非常優秀的工具。"]:::cloud

    classDef you fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef warn fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

</details>

- **從外部連回自家服務**：全面改用 ZTNA。適用於雲端 Droplet 的邏輯同樣適用於 homelab：管理介面本來就不該掛在全世界都能戳的監聽連接埠上。（至於本來就要公開的服務，例如 Mastodon 站台，那是另一種情境，有它專屬的強化做法；ZTNA 用於「永遠不該公開」的東西。）
- **咖啡廳公共 Wi-Fi 話術**：多半是全面 HTTPS 時代之前的遺留。在幾乎所有網站都用 HTTPS 且有加密 DNS 的今天，同一個咖啡廳網路上的人頂多看到你在連哪些 IP，看不到太多內容。開 VPN 不會消滅觀察者，而是把觀察者換成 VPN 廠商——而且變成它每天、無論你走到哪都看得到你的*所有*流量。當然存在真正需要它的例外（敵對網路、竄改流量的認證網頁、網路審查地區），這時 VPN 或 Tor 才是對的工具；那叫依威脅模型做決定，而不是預設永遠開著。
- **不想被 ISP 看到**：用商業 VPN 只是換另一家公司看同一份中繼資料（metadata），而且這家公司的整個商業模式就是靠「口頭承諾不留日誌」。有時候這確實是比較好的交換，但絕不是免費的午餐。
- **跨區解鎖（Geo-blocks）**：這是商業 VPN 唯一完全名實相符的用途——讓我的流量從另一個國家出去，不附帶任何資安宣稱，也是我電腦上至今還裝著它的唯一理由。

想看同一套邏輯套用到家庭實驗室、加上行動網路備援切換的設計，請見 [家庭環境的零信任：雙連接器與故障切換](../wiki/Zero-Trust-at-Home-Two-Connectors-and-Failover.md)（英文）。

## 延伸閱讀

- [How Twingate works](https://www.twingate.com/docs/how-twingate-works) 與 [Understanding relays](https://twingate.com/docs/understanding-relays)（Twingate 官方文件）
- [Connector best practices](https://www.twingate.com/docs/connector-best-practices)（Twingate 官方文件）
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [Modern Approaches to Network Access Security](https://cisa.gov/resources-tools/resources/modern-approaches-network-access-security)（CISA、FBI 與夥伴機構，2024 年 6 月）
- [Selecting and Hardening Remote Access VPN Solutions](https://media.defense.gov/2021/Sep/28/2002863184/-1/-1/0/csi_selecting-hardening-remote-access-vpns-20210928.pdf)（NSA 與 CISA，2021 年 9 月）
- [Colonial Pipeline CEO 參議院證詞報導](https://www.darkreading.com/cyberattacks-data-breaches/colonial-pipeline-ceo-ransomware-attack-started-via-pilfered-legacy-vpn-account)（Dark Reading，2021 年 6 月）
- [CISA Emergency Directive 24-01 報導](https://thehackernews.com/2024/01/cisa-issues-emergency-directive-to.html)（The Hacker News，2024 年 1 月）
- [CISA 已知遭利用漏洞清單（KEV Catalog）](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)：搜一下你用的 VPN 廠牌，看看清單有多長

下一篇：[Twingate](Twingate.md)（核心路徑第 12 步）。
