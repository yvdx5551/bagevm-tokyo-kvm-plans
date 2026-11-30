# Japan KVM VPS: Which BageVM Tokyo Plan to Buy, What 5–20 TB of Transfer Really Covers, and What Happens After the Quota (Full Plan Table + Stock)

BageVM's Japan KVM line starts at **$3.99/month** for 1 vCPU, 1 GB RAM, 10 GB NVMe, 2 TB of transfer on a 5 Gbps port, one IPv4 and one IPv6. That plan showed **0 available** when the Japan list was last checked. Of the five plans, the **$8.99 STARTER** (1 vCPU, 2 GB, 20 GB, 8 TB) is the one most buyers should take, and the **$15.99 MEDIUM** (2 vCPU, 4 GB, 30 GB, 12 TB, 10 Gbps port) is the first tier that behaves like a production box rather than a toy.

What follows is the full five-plan table with current stock counters, an explanation of what the transfer quota actually covers, the port blocks and refund lines that decide whether the server is usable for your workload, and a short factual comparison with other Tokyo KVM offers so you can tell whether BageVM is the right pick at all.

> **Quick pick**
> - Single proxy or VPN endpoint, light traffic: **TINY at $5.99/mo** (5 TB, 5 Gbps)
> - Small site, API backend, anything you'll actually maintain: **STARTER at $8.99/mo**
> - Docker, database plus app, or a game server: **MEDIUM at $15.99/mo**
> - CPU-heavy or bandwidth-heavy single job: **LARGE at $25.99/mo** (4 vCPU, 20 TB, 10 Gbps)
>
> 👉 [Check which BageVM Japan plans are in stock right now](https://www.bagevm.com/aff.php?aff=71)

## All five BageVM Japan KVM plans

Every plan below sits on AMD Ryzen 7950X hardware with DDR5 memory and NVMe storage, includes one IPv4 and one IPv6 address, full root access and KVM virtualisation. Prices are USD, billed monthly, as displayed on the Japan product group.

| Plan | vCPU / RAM | Storage | Transfer @ port | Price (monthly) | Order |
| --- | --- | --- | --- | --- | --- |
| Japan – SMALL | 1 vCPU / 1 GB | 10 GB NVMe | 2 TB @ 5 Gbps | $3.99 | [Check stock](https://www.bagevm.com/aff.php?aff=71) |
| Japan – TINY | 1 vCPU / 1 GB | 10 GB NVMe | 5 TB @ 5 Gbps | $5.99 | [Order TINY](https://www.bagevm.com/aff.php?aff=71) |
| Japan – STARTER | 1 vCPU / 2 GB | 20 GB NVMe | 8 TB @ 5 Gbps | $8.99 | [Order STARTER](https://www.bagevm.com/aff.php?aff=71) |
| Japan – MEDIUM | 2 vCPU / 4 GB | 30 GB NVMe | 12 TB @ 10 Gbps | $15.99 | [Order MEDIUM](https://www.bagevm.com/aff.php?aff=71) |
| Japan – LARGE | 4 vCPU / 4 GB | 40 GB NVMe | 20 TB @ 10 Gbps | $25.99 | [Order LARGE](https://www.bagevm.com/aff.php?aff=71) |

Two structural oddities are worth noticing before you compare on price alone. SMALL and TINY have identical RAM and storage, and the only difference is the transfer allowance, 2 TB against 5 TB, for $2 more. LARGE doubles the vCPU count and the port speed over MEDIUM but keeps RAM at 4 GB, so it is a throughput plan rather than a memory plan.

Stock is the other variable. At the time of checking, the counters read 0 for SMALL, 3 for TINY, 1 for STARTER, 2 for MEDIUM and 1 for LARGE, and third-party stock trackers show the MEDIUM tier bouncing between sold out and restocked several times a month. The $3.99 entry price is real, but it is not reliably orderable, and planning a launch around it is a mistake.

## The transfer number is a quota, and it counts both directions

Each Japan plan carries a hard monthly figure: 2, 5, 8, 12 or 20 TB. The plan cards label it "In & Out", so inbound and outbound traffic both draw down the same allowance. A workload that pulls roughly as much as it pushes will exhaust the quota in about half the time a one-direction meter would allow, which matters if you are running a mirror, a media relay or a backup target rather than a normal website.

BageVM does not publish, on the Japan plan cards, what happens once that quota is used up. There is no stated throttle figure, no per-TB overage price and no suspension rule visible at the plan level. Ask support in writing before you commit a production service to it, and keep your own outbound monitoring in place from day one.

The contrast with other Tokyo providers is instructive, because the industry splits into two camps. One camp meters and then throttles: ByteVirt's Tokyo KVM plans list quotas from 500 GB to 100 TB and state plainly that the port drops to **1 Mbps** after the allowance is gone, which turns a fast server into a nearly unusable one at the worst possible moment. The other camp does not meter at all: KernelHost's Tokyo Edge plans carry no monthly quota and no throttle, at a considerably higher entry price. BageVM sits in the metered camp with generous ceilings, 12 TB on a $15.99 plan is far more than most sites will move, but without a published overage rule you should treat the quota as a wall rather than a soft limit.

👉 [See the current Japan plan list, prices and stock counters](https://www.bagevm.com/aff.php?aff=71)

## Four lines on the plan cards that decide whether you can use the box

**Outbound ports 22 and 25 are blocked by default.** Every Japan plan card lists a default outbound block on port 22 and a block on port 25. The practical effect is that you cannot send mail directly from the VPS, and outbound SSH from the server is closed, which breaks git-over-SSH pulls and any script that reaches other machines on port 22. If your deployment depends on either, confirm with support that the block can be lifted for your account before you pay.

**SMALL and TINY carry an explicit "No refunds" line.** The other three plans do not display one, and no trial is published for the Japan location. Ordering the cheapest tier to "test the network" is therefore a one-way spend. If you want a paid test, the STARTER at $8.99 is the lowest tier without that label, and you should still get the refund position confirmed in a ticket.

**There is no China mainland optimisation guarantee.** BageVM states this outright on the Japan product group, alongside the upstream carriers: NTT, Cogent, Lumen and HE. If your users are in mainland China and you need a premium return route, this is not the product being sold to you, and the same caveat applies to IP geolocation, which depends on third-party databases rather than the provider's promise.

**Streaming unlock is a stated feature, not a benchmark.** The product group advertises DNS-based unlocking for Netflix, Disney+, YouTube Premium and ChatGPT on the Japan hardware. Treat it as a vendor claim that can change with the platform's detection, and test on the plan you intend to keep, not on a screenshot.

One more practical point in BageVM's favour: a public looking glass is published for the Japan location, so you can check latency and routing from your own network before spending anything.

## Which plan fits which job

**A proxy or personal VPN endpoint.** TINY at $5.99 is the right buy. One user streaming video through a 5 Gbps port will not come close to 5 TB, and the 1 GB of RAM is enough for WireGuard or a lightweight proxy. SMALL would be cheaper at $3.99, but 2 TB shared between both directions is thin for video, and the plan is usually out of stock anyway.

**A small site or API serving users in Japan and Korea.** STARTER at $8.99. The jump from 1 GB to 2 GB of RAM is what lets you run a web server, a database and a cache on one box without swapping, and 20 GB of NVMe covers the OS plus a modest dataset. This is the tier where BageVM's pricing starts making sense against the €8–€12 entry plans elsewhere.

**Docker, multiple services, or a game server for a small group.** MEDIUM at $15.99. Two vCPU and 4 GB is the first configuration where a container stack and a game server daemon coexist without fighting for memory, and the port moves to 10 Gbps with 12 TB behind it.

**A bandwidth-heavy or CPU-heavy single job.** LARGE at $25.99 buys 4 vCPU, a 10 Gbps port and 20 TB for $10 more than MEDIUM. Choose it when the bottleneck is cores or transfer. Choose MEDIUM instead when the bottleneck is memory, since LARGE does not add any RAM.

**Windows.** The Japan plan cards list no Windows template and no Windows option, so do not assume one exists. Ask support first, and budget for your own licence if it does, because providers in this segment supply the OS template and not the key. Across the market, low-RAM tiers are a bad fit for Windows regardless of who sells them; HostDare, for example, recommends its 3-core/4 GB plan and above for Windows Server and still ships no licence.

👉 [Take the MEDIUM plan at $15.99/month with 12 TB and a 10 Gbps port](https://www.bagevm.com/aff.php?aff=71)

## How the five plans sit against other Tokyo KVM offers

Pure information, same checking date, no recommendation implied beyond what the numbers say.

| Provider | Where in Japan | Plans and entry price | Traffic model | Notable limits |
| --- | --- | --- | --- | --- |
| BageVM | Japan (Tokyo-class location) | 5 plans, $3.99–$25.99/mo | Metered 2–20 TB, in and out, 5–10 Gbps ports | Ports 22/25 blocked, no refunds on two tiers, overage rule unpublished |
| KernelHost | Tokyo | 11 Edge KVM plans, €31.99–€938.99/mo | Unmetered, no throttle, up to 1 Gbps | No IPv6 on Edge, no Windows on Edge, 20 GB SSD expandable to 300 GB |
| Colonel Server | Japan | 8 plans, €8–€75/mo | Unlimited, 1 Gbps port | Unmanaged Linux only, 1 GB RAM at the entry tier |
| ByteVirt | Tokyo | 9 standard NVMe plans plus a Lite SSD series | Quotas 500 GB–100 TB, throttled to 1 Mbps after quota | 100 TB plan non-refundable, Lite series showed 0 available |
| HostDare | Osaka, Softbank transit | 7 plans, $45.99/yr–$250.99/mo | Metered 250 GB–5.5 TB, 30–100 Mbps per plan | 3-day refund with a $0.50–$1 deduction and a 20% bandwidth condition |

Where BageVM is genuinely differentiated: port speed at this price band. 5 Gbps on a $5.99 plan and 10 Gbps on a $15.99 plan are unusual, and IPv6 is included on every tier rather than withheld from the cheap ones. Where it is not: the entry price is the least reliable thing about the lineup, since the $3.99 plan is frequently sold out, and the metered transfer with an unpublished overage rule is a worse fit for anything that might spike than KernelHost's unmetered model at four times the entry price.

Two caveats on the comparison. Currencies are not converted here, so a euro price and a dollar price are not directly rankable. And "Japan" is not one thing: HostDare's Japan plans are hosted in Osaka on Softbank transit with per-plan port limits as low as 30 Mbps, which is a different product from a 10 Gbps Tokyo box even though both are legitimately in Japan.

## Before you pay

Check these in order, because each one can invalidate the plan you picked:

1. **Stock.** The plan you want may not be orderable today. Have a second choice ready; in practice that means STARTER if you wanted SMALL, or MEDIUM if you wanted STARTER.
2. **The port blocks.** If you need outbound mail or outbound SSH, get written confirmation that ports 25 and 22 can be opened on your account.
3. **The overage rule.** Ask what happens at the transfer limit: throttle, suspend, or invoice. Get the answer before the traffic arrives.
4. **The refund position for your specific plan.** SMALL and TINY are marked no refunds. For the other three, nothing is published, so ask.
5. **Your actual monthly transfer, in both directions.** If your workload is symmetric, halve the quota when comparing it to a competitor's one-direction allowance.

Final rules, kept short:

- Only need a tunnel for yourself and you watch video through it → **TINY, $5.99**.
- Running a site, an API or anything with a database on the same box → **STARTER, $8.99**.
- Running several services in Docker or hosting a game server → **MEDIUM, $15.99**.
- Bound by cores or by transfer rather than by RAM → **LARGE, $25.99**.
- Need IPv6 and multi-gigabit ports at a low monthly cost, and can live with a hard quota → BageVM's Japan line fits.
- Need unmetered traffic or a mainland-optimised route → look elsewhere, and read the overage and routing terms before you compare prices.

👉 [Compare all five BageVM Japan KVM plans and current stock](https://www.bagevm.com/aff.php?aff=71)
