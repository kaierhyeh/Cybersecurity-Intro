# DigitalOcean 網路與防火牆（DigitalOcean network and firewalls）

> 原文：[DigitalOcean-Network-and-Firewalls.md](../wiki/DigitalOcean-Network-and-Firewalls.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

> 閱讀本頁前：[本專案必備的網路基礎](Networking-Basics-for-This-Project.md) 已涵蓋 IP 位址、CIDR、連接埠、入站與出站以及狀態式防火牆，以下皆建立在那些觀念上。如果想先親手算子網路、親眼看規則丟掉封包，可先看補充頁 [手算子網路、NAT 與防火牆](../wiki/Subnets-NAT-and-Firewalls-By-Hand.md)（英文）。

每一台 DigitalOcean Droplet 都會配發一個公網 IP 位址，而且無法移除。所以問題不是「怎麼讓它不上網」，而是「怎麼確保那個公網位址上沒有任何東西會回應」。答案就是一道在首次開機時就依標籤（tag）自動生效的**雲端防火牆（Cloud Firewall）**。

如果你是想在 Droplet 上架設公開網站，[DNS、Cloudflare 與自架網站](../wiki/DNS-Cloudflare-and-Hosting-Your-Own-Website.md)（英文）會教你怎麼只放行來自代理伺服器公開網段的網頁流量——那與本專案的零入站基線相反，且僅適用於你自己的帳號而非這套堆疊。

## 網路與防火牆元件一覽

| 元件 | 建立階段／模組 | 用途 |
|---|---|---|
| Project `clouds-against-humanity` | Stage 0 | 在主控台與帳單中將資源分組 |
| `tor1` 區域的 VPC `10.78.0.0/24` | Stage 0，`modules/vpc` | 專供 Droplet 使用的私有網路；每個區域一個 |
| 標籤 `cah-baseline-tor1` | Stage 0 | 只要貼上這個標籤，就自動套用基礎防火牆 |
| 基礎防火牆（Baseline firewall） | Stage 0，`modules/firewall` | 零入站規則、五條窄範圍出站規則 |
| 標籤 `cah-connector-tor1` | Stage 1 | 標記 connector Droplet |
| Connector 防火牆 | Stage 1，`modules/firewall` | 加上 connector 必要的出站連接埠，以及 connector 之間的 SSH 規則 |

## 依標籤疊加的兩道防火牆

![圖示：依標籤疊加的兩道防火牆——基礎防火牆確保公網零入站與五條基本出站；Connector 防火牆疊加僅限同標籤互連的 TCP 22 與 Twingate 所需出站連接埠](../wiki/images/digitalocean-network-and-firewalls-diagram-1.png)

<details>
<summary>圖表原始碼（Mermaid）</summary>

```mermaid
flowchart TB
    internet["公開網際網路"]:::ext
    subgraph droplet["Connector Droplet<br/>標籤：cah-baseline-tor1, cah-connector-tor1"]
        host["Ubuntu 24.04<br/>sshd 僅允許 cah-admin，僅限金鑰"]:::cloud
    end
    subgraph base["基礎防火牆（Stage 0）"]
        bin["入站（Inbound）：無"]:::ext
        bout["出站（Outbound）：tcp 443, 80, 53<br/>udp 53, 123"]:::cloud
    end
    subgraph conn["Connector 防火牆（Stage 1）"]
        cin["入站（Inbound）：tcp 22<br/>僅限來自標籤 cah-connector-tor1"]:::warn
        cout["出站（Outbound）：tcp 30000-31000, udp any,<br/>tcp 22 僅限連往標籤 cah-connector-tor1，<br/>加上同樣五條預設規則"]:::cloud
    end
    internet -. "靜默丟棄" .-x bin
    base --- droplet
    conn --- droplet

    classDef ext fill:#3b1d1d,stroke:#f87171,color:#fde2e2
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
    classDef warn fill:#3a2a0f,stroke:#fbbf24,color:#fef3c7
```

</details>

DigitalOcean 會把掛在同一台 Droplet 上的所有防火牆規則合併為單一集合：允許規則（allow rules）會彼此累加，只要有任一道掛載的防火牆允許且沒有拒絕規則（deny rule）命中，流量就會放行；不符合任何規則的流量則一律拒絕。根據供應商文件，自 2026 年 8 月 4 日起支援的拒絕規則優先級高於允許規則，即使兩者分屬不同防火牆亦然（「Configure Rules」頁最後驗證 2026-08-04，「Features」頁最後驗證 2026-09-03，皆於 2026-10-30 再次覆核）。本專案的防火牆全數只用允許規則（模組從不指定 `action`，供應商預設即為 `allow`；出處記於 [週末雲端 Cowrie 蜜罐](../wiki/Deception-and-Honeypots-Cloud-Cowrie-Weekend.md#the-plan-addresses-ports-and-two-firewalls)（英文））。這也是兩道防火牆可以乾淨疊加的原因：基礎防火牆保證「外部什麼都進不來」，Connector 防火牆則只額外補上 connector 必備的項目。

> **建議自行留存的截圖檢查：** DigitalOcean 控制面板中的 Networking → Firewalls 畫面。
> 擷取內容：兩道防火牆清單，以及其中一道的規則頁面（需同時拍到 Inbound 與 Outbound 分頁）。
> 檢查重點：Connector 防火牆沒有任何來自網際網路的入站規則、出站規則只開在狹窄連接埠，且套用對象是標籤（tag）而非個別 Droplet 名稱。
> 公開分享前務必遮蔽：團隊名稱、Droplet 名稱與 ID、IP 位址與 CIDR 網段（含 VPC 範圍），以及任何含隱私資訊的標籤。

## 設計決策與理由

### 在建立瞬間就依標籤掛載

如果等 Droplet 開好機才去掛防火牆，中間就會出現一段「大門敞開」的空窗期。這裡 Droplet 一建立就帶著標籤，而對應標籤的防火牆早就已經存在，因此沒有任何一秒處於無保護狀態。Stage 1 甚至明確宣告 `depends_on` 依賴 connector 防火牆，確保在 `cloud-init` 開始下載套件之前出站規則就已就位。

### VPC 內部用標籤（Tags），不用 IP 位址

Connector 之間的 SSH 規則指定的是 `source_tags` 與 `destination_tags`，絕不寫死 IP 位址。Droplet 重建時 IP 會變（輪換 Token 就會重建主機），但標籤不會變；而且對著標籤寫規則，也完全杜絕了手誤打錯 CIDR 把規則不小心放大成 `0.0.0.0/0` 的風險。

### 就算在 VPC 內部，入站與出站兩邊規則都要寫

這是建置過程中實際踩過的坑。DigitalOcean 雲端防火牆有三個特性：

- 它同時過濾**同一個 VPC 內部** Droplet 之間的流量，不只過濾網際網路流量；
- 對已放行連線的**回應封包（replies）**是狀態式的（不需要額外規則）；
- 但要主動發起一條**新的**出站連線，必須有對應的出站規則放行。

因此，想讓 `connector a` 用 SSH 連到 `connector b`，`b` 必須有入站規則（接受來自 connector 標籤），**同時** `a` 也必須有出站規則（允許連往 connector 標籤）。第一次修正時只加了入站規則，結果連線照樣逾時，詳見 [踩坑與經驗教訓](Lessons-Learned.md)。

### 針對窄連接埠設定出站至任意位址

以位址為對象的出站規則目的地寫的是 `0.0.0.0/0` 與 `::/0`。像 Trivy 這類靜態掃描器會對此發出警告（`AVD-DIG-0003`），我們用附帶理由的註解加以抑制：這些 Droplet 必須連線的外部對象（Twingate Relays、Ubuntu 套件鏡像站、DNS 與 NTP 伺服器）並沒有固定 IP 可鎖定，但每一條規則都嚴格限定在特定連接埠，絕不開「all」，且公網入站永遠為零。

其中最寬的一條是 connector 防火牆上的「UDP 任意連接埠」，這是 Twingate 點對點（P2P）直連所需。它只限出站，而且只掛在 connector 標籤上，不在基礎防火牆裡；Stage 3 的工作負載 Droplet 不會拿到這條規則。

### 關閉 IPv6

Droplet 建立時一律設 `ipv6 = false`。目前沒有任何服務需要它，沒啟用的協定家族就不可能設錯。防火牆出站規則仍一併涵蓋 `::/0`，確保未來若開啟 IPv6 時不會默默放大任何規則。

### 避開家庭實驗室的 VPC 網段

預設使用 `10.78.0.0/24`。Stage 0 指南會請你確認它沒有與任何未來要串接的網路重疊，並在 repo 裡只寫下「已確認無重疊」，絕不要把你家真實網段寫進公開 repo。只要兩邊網段重疊，等到 Stage 2 要互連時就會變成一場惡夢。

## 面向 Stage 3 與後續階段

未來新增的工作負載 Droplet，需要一條允許**來自 connector 標籤**存取其服務連接埠的入站規則——因為基礎防火牆的零入站規則對 VPC 內部流量同樣有效。架構模式已經就緒：再建一道新防火牆，依工作負載標籤掛載，並把來源鎖定為 connector 標籤即可。

## 自行驗證步驟

- 主控台裡的基礎防火牆不列出任何入站規則。
- 從外部執行 `nmap -Pn -p 22,80,443 <Droplet 公網 IP>`，全部回報 `filtered`。
- 透過 Twingate SSH 登入 `connector a` 後執行：`timeout 5 bash -c '</dev/tcp/<connector b 私網 IP>/22' && echo open || echo blocked`，應印出 `open`；反過來從 `b` 測 `a` 亦然。

下一篇：[Droplet 系統強化](Droplet-Hardening.md)（核心路徑第 14 步）。
