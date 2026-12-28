# 本專案必備的網路基礎（Networking basics for this project）

> 原文：[Networking-Basics-for-This-Project.md](../wiki/Networking-Basics-for-This-Project.md) ｜ 不熟悉的專有名詞可查閱 [核心路徑術語表](Glossary-Core-Path.md) 或 [完整英文 Glossary](../wiki/Glossary.md)。

從零開始系列第 2 篇（共 8 篇）。上一篇：[什麼是雲端](What-Is-the-Cloud.md)。下一篇：[身分、機密與零信任基礎](Identity-Secrets-and-Zero-Trust-Basics.md)。

這頁只講理解本儲存庫所需的網路知識：IP 位址、連接埠（port）、「監聽（listening）」是什麼意思、防火牆在做什麼，以及為什麼一台主機明明有公網位址，外界卻完全連不到它。這不是一門完整的網路課，而是把最核心的必要觀念一次講清楚。

## 位址：公網與私網（Public and private addresses）

網路上的每台裝置都有一個 **IP 位址（IP address）**，這裡只需要區分兩種：

**私網位址（Private addresses）** 只在單一內部網路裡有意義。它們來自三個保留網段：`10.x.x.x`、`172.16.x.x` 到 `172.31.x.x`，以及 `192.168.x.x`。你家路由器發的 `192.168.1.xxx` 就是私網位址；全世界幾百萬個家庭都用同一組數字也沒關係，因為這些位址永遠不會離開你家，網際網路根本不會對私網位址進行路由。

**公網位址（Public addresses）** 在全球是獨一無二的。你家通常有一個，由網路服務商（ISP）指派給你的路由器，全家對外上網時共用這一個；而雲端上的 Droplet 則是每一台都有自己的公網位址。

本專案裡的 Droplet 同時擁有兩種位址：一個全世界都能寄封包來的公網位址，以及一個只有同一個私有網路裡其他主機才能連到的私網位址（位在 `10.78.0.x` 網段）。

## CIDR：斜線標記法

你在這個 repo 裡到處都會看到 `10.78.0.0/24`。這叫做 **CIDR** 網段：用「起始位址＋斜線數字」來表示一段 IP 範圍。斜線後的數字代表 32 個位元（bit）裡有多少位是固定不變的。（這裡講的是 32 位元的 IPv4；IPv6 是 128 位元，本專案刻意關閉它，原因見 [IPv6 導入與安全處置](../wiki/IPv6-Adoption-and-Handling-It-Safely.md)（英文）。）

- `/24` 固定了前 24 位元（也就是 `10.78.0` 這段），剩下 8 位元可變，所以範圍是 `10.78.0.0` 到 `10.78.0.255`：共 256 個位址，實際約有 250 個可用。
- `/16` 則是 `10.78.0.0` 到 `10.78.255.255`，共 65,536 個位址。
- `/32` 代表單一一個位址。
- `0.0.0.0/0` 代表「全世界所有位址」，只要在防火牆規則裡看到它，請務必多看兩眼。

如果想把這一段變成可以親手推算的方法，請看 [手算子網路、NAT 與防火牆](../wiki/Subnets-NAT-and-Firewalls-By-Hand.md#addresses-and-cidr-by-hand)（英文）。

## 連接埠與監聽（Ports and listening）

IP 位址把封包送到正確的「機器」，而 **連接埠（Port）** 把封包送到機器上正確的「程式」。連接埠是 `1` 到 `65535` 之間的數字，有些有慣例用途：`22` 給 SSH、`80` 給明文 HTTP 網頁流量、`443` 給 HTTPS、`53` 給 DNS。

想要接收連線的程式會在某個連接埠上**監聽（listen）**。SSH 監聽 22 埠，網頁伺服器監聽 80 與 443 埠。除非有程式主動要求，否則沒有任何東西會監聽連接埠。如果一個連接埠沒有程式在監聽，它的狀態就是**關閉（closed）**：機器收到 TCP 連線請求時會回一個拒絕訊號（reset），收到 UDP 時可能會回一個「unreachable（無法到達）」訊息。防火牆的行為則不同：它會靜悄悄地直接丟棄封包，發送端什麼回應都收不到。這正是掃描器區分「closed（關閉）」與「filtered（被過濾）」的方法，這頁最後還會再提到。

這是本頁最重要的一個觀念：**攻擊者只能和正在監聽的程式對話。** 一台從網際網路上看不到任何監聽程式的機器，在網際網路上就沒有任何可被攻擊的對象。本專案的連接器（connectors）正是具備這個特性，下面會解釋它們怎麼還能正常工作。

## TCP 與 UDP

把資料送到某個連接埠有兩種主要傳輸方式：

Transmission Control Protocol, **TCP** 會先建立連線（三向交握，three-step handshake），接著雙方按順序、有確認機制地可靠傳送資料。SSH、HTTPS 與你叫得出名字的大多數服務都用 TCP。正因為有交握流程，防火牆能分得清「別人主動向我們開啟新連線」和「回應我們自己開啟的連線」。

User Datagram Protocol, **UDP** 則是直接把封包丟出去，不交握、不保證送達。DNS、時間同步（NTP）與視訊通話都用它，因為速度比完美更重要。Twingate 的點對點（peer-to-peer）通道也會用到 UDP，這也是為什麼連接器的防火牆多了一條基礎防火牆沒有的 UDP 規則。

## 入站、出站，以及為什麼方向很重要（Inbound & Outbound）

站在機器的角度，每一條連線不是**入站（Inbound）**（別人主動發起、連向我們），就是**出站（Outbound）**（我們主動發起、連向別人）。

網際網路之所以能運作，靠的就是出站連線。你的筆電主動向網站開啟連線，網站的回應沿著同一條連線送回來；你瀏覽網頁時，筆電從不需要接受任何外部入站連線。你家路由器也是靠這個原理運作：允許所有出站、擋掉所有入站，而你平常根本沒感覺，因為幾乎所有日常操作都不需要入站。

**狀態式防火牆（Stateful Firewall）**會記住那些已被放行的出站連線，因此即使沒有明確的入站規則，也能讓對應的回應封包順利回來。DigitalOcean 的雲端防火牆對回應封包就是狀態式的。但這裡有個曾經害本專案耗掉整個晚上的陷阱：狀態式防火牆在機器想**主動發起一條新連線**之前，依然需要一條明確的 **出站（outbound）** 規則。回應封包免規則，但任何方向的新連線都需要規則。[踩坑與經驗教訓：「Connector 之間 SSH 逾時了兩次」](Lessons-Learned.md#2-connector-之間-ssh-逾時了兩次) 記錄了整件事的來龍去脈。

## 防火牆到底在做什麼

防火牆是一份決定哪些封包能通過的規則清單。每條規則會指定方向、協定（protocol）、連接埠或範圍，以及來源或目的地。凡是不符合任何允許規則的封包都會被靜默丟棄（對方永遠收不到回應，所以掃描器會回報 `filtered` 而不是 `closed`）。

在家裡，防火牆內建在路由器中，你通常不太需要管它。在雲端，防火牆是你必須自己建立並掛載的資源；在你掛上去之前，Droplet 是完全敞開的：只要上面有程式在監聽，全世界都連得到。

本專案使用的是 DigitalOcean 的**雲端防火牆（Cloud Firewall）**，它位在虛擬機外部、跑在供應商的網路層裡。這點很關鍵：就算機器內部的軟體設錯，這道防火牆依然有效，而且機器本身也無法從內部把它關掉。這裡的基礎防火牆（baseline firewall）設定為：

- **入站（Inbound）：完全沒有任何規則。** 任何來源、任何連接埠一律不准進來。
- **出站（Outbound）：五條精準的窄規則。** TCP 443（HTTPS，連往 Twingate 控制器與下載套件）、TCP 80（Ubuntu 套件鏡像站）、TCP 與 UDP 53（DNS）、UDP 123（時間同步）。絕不用「全部放行（allow all）」。

精確的規則內容與每條規則存在的理由，請見 [DigitalOcean 網路與防火牆](DigitalOcean-Network-and-Firewalls.md)。

## 零條入站規則的機器，怎麼還能正常運作？

```mermaid
flowchart LR
    inet["掃描器、機器人、<br/>網際網路上的所有人"]:::ext
    you["你"]:::you
    tg["Twingate<br/>(網際網路上的服務)"]:::ctrl
    subgraph do["Droplet（零入站規則）"]
        c["connector 程式<br/>不監聽任何公網連接埠"]:::cloud
    end
    inet -. "所有封包直接丟棄" .-x do
    c -- "主動開啟出站連線<br/>並保持連線開啟" --> tg
    you -- "也主動開啟出站連線" --> tg
    you == "你的流量搭著 Droplet<br/>主動開啟的連線進去" ==> c

    classDef you fill:#132a1f,stroke:#4ade80,color:#dcfce7
    classDef ext fill:#3b1d1d,stroke:#f87171,color:#fde2e2
    classDef ctrl fill:#1e1b3a,stroke:#a78bfa,color:#ede9fe
    classDef cloud fill:#0f2a3d,stroke:#38bdf8,color:#e0f2fe
```

<details>
<summary>原版英文圖示（PNG）</summary>

![圖示：零入站規則的機器如何運作——外部掃描器封包全被丟棄，Droplet 主動對外連線至 Twingate，使用者也對外連線至 Twingate 並沿著 Droplet 開啟的連線進入](../wiki/images/networking-basics-for-this-project-diagram-1.png)

</details>

Droplet 上的 connector 程式會主動向 Twingate 的服務建立一條**出站連線**並保持暢通，就像手機上的聊天 App 隨時與伺服器維持連線一樣。出站是防火牆允許的。當你想連上 Droplet 時，你的筆電同樣主動向 Twingate 建立出站連線。Twingate 會撮合這兩條連線、驗證你是否有權存取「這一台特定主機的這一個特定連接埠」，接著你的 SSH 連線就會搭著 Droplet 早已開啟的那條出站通道進去。整個過程中，網際網路上沒有任何東西主動**連入**過 Droplet。

這就是整套專案的核心巧思，也是你手機在擋掉所有入站流量的路由器後面卻依然能收到推播通知的原理。完整論述見 [為什麼選 ZTNA 而非 VPN](Why-ZTNA-Not-a-VPN.md)。

## VPC：資料中心裡專屬於你的私有網路

**VPC（Virtual Private Cloud，虛擬私有雲）**是一個只有你的機器能加入的私有網路。你決定它的網段（本專案是 `10.78.0.0/24`），每台放進去的 Droplet 除了公網位址之外，還會拿到一個該網段裡的私網位址。同一個 VPC 裡的機器可以直接透過私網位址互相溝通，流量完全不會離開資料中心。

關於 VPC 有兩件常讓人意外的事：

- **供應商的防火牆在 VPC 內部同樣生效。** 在 DigitalOcean 上，兩台待在同一個 VPC 裡的 Droplet 預設還是無法互相連線，除非有防火牆規則明確放行。這是一個安全特性：就算一台機器淪陷，也無法隨意橫向移動去碰鄰居。這也是為什麼本專案必須特別加上規則，讓兩台 connector 能連到彼此的 SSH 連接埠。
- **網段絕對不能與你要串接的其他網路重疊。** 本專案的 Stage 2 會把雲端網路連回家裡的 homelab。如果 VPC 用 `192.168.1.0/24`、家裡也用 `192.168.1.0/24`，封包就不知道該往哪邊走。請挑一個你生活裡其他網路都沒用過的網段。本 repo 選了 `10.78.0.0/24`，並只要求你確認「沒有重疊」，而不要把家裡的網段寫進 repo，因為這是個公開儲存庫。

**南北向流量（North-south traffic）**指你的網路與網際網路之間的進出流量；**東西向流量（East-west traffic）**指你內部網路中機器與機器之間的橫向流量。家用路由器只過濾南北向，而良好的雲端設計會同時過濾兩個方向——本專案正是如此。

## 簡談 DNS 與 NTP

**DNS** 負責把名稱轉換成 IP 位址（例如把 `packages.twingate.com` 轉成 IP；想了解誰在回應以及什麼是 TTL，請見 [網頁請求如何運作](../wiki/How-a-Web-Request-Works.md#step-1-dns-from-a-name-to-an-address)（英文））。每台機器都需要它，所以出站規則放行了 53 埠。**NTP** 則透過 UDP 123 埠維持系統時鐘準確。時鐘比你想像的更重要：一旦主機時間偏移，憑證（**Certificate**，TLS 連線驗證用的數位簽章聲明；見 [憑證與信任鏈白話解說](../wiki/How-a-Web-Request-Works.md#certificates-and-trust-chains-in-plain-language)（英文））、Token 與日誌時間戳記全都會失效或變得不可信。

## 一段話看懂 SSH

**SSH** 是用來取得遠端 Linux 機器命令列的程式，監聽在 TCP 22 埠。它可以用密碼或**金鑰對（Key Pair）**驗證身分；本專案只允許金鑰登入，因為密碼可以被猜出來，但金鑰不行（金鑰對原理見[身分、機密與零信任基礎](Identity-Secrets-and-Zero-Trust-Basics.md)）。在這些 Droplet 上，22 埠完全無法從網際網路連入；你必須透過 Twingate、走私網位址來連線。

## 這些概念在 repo 裡的哪裡？

| 概念 | 所在位置 |
|---|---|
| VPC 與其網段 | `modules/vpc/`，於 `stacks/00-foundation/main.tf` 中以 `10.78.0.0/24` 呼叫 |
| 零入站的基礎防火牆 | `modules/firewall/`，於 stack 00 中以 `baseline_firewall` 呼叫 |
| 含額外出站規則與 connector 互連 SSH 規則的防火牆 | 同一個模組，於 `stacks/10-access/main.tf` 中以 `connector_firewall` 呼叫 |
| 驗證 VPC 網段必為私有範圍 | `modules/vpc/variables.tf` 中的 `ip_range` 變數會拒絕任何非私網開頭的網段 |
| 證明基礎防火牆為零入站規則的測試 | `modules/firewall/tests/` |

## 動手試試看

- 在你自己的電腦上執行 `ss -tlnp`（Linux）或 `netstat -an | grep LISTEN`（macOS），看看有哪些程式正在監聽哪些連接埠——每一個都是一扇門。
- 如果你有自己的 Droplet（或取得對方授權），從外部執行 `nmap -Pn -p 22,80,443 <公網 IP>`。`filtered` 代表防火牆把封包丟掉了；`closed` 代表封包有送到但沒有程式監聽；`open` 代表有程式回應。本專案的 connector 所有連接埠都會回報 `filtered`。**請只掃描你自己擁有或取得明確授權的機器。**
- 拿紙筆算算看 `10.78.0.0/26` 總共有幾個位址。（答案：64 個。）
- 想做完整練習（包含免費在本機架設路由器、埠轉發與預設拒絕防火牆，再親手把它弄壞），請見 [手算子網路、NAT 與防火牆](../wiki/Subnets-NAT-and-Firewalls-By-Hand.md)（英文）。

下一篇：[身分、機密與零信任基礎](Identity-Secrets-and-Zero-Trust-Basics.md)。
