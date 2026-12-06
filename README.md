# CentriXNodes Rust server hosting: what the four plans cost, which one your wipe needs, and whether annual billing saves anything (full price table)

CentriXNodes sells Rust hosting in four configurations, and the cheapest fixed plan is **Wood at $20.25/mo** with 8GB DDR4, 75GB NVMe storage and a 300% CPU allocation on an AMD Ryzen 9 5950X. Every plan, including the build-your-own option, carries the same 14Tbps+ on-prem DDoS mitigation. The two larger fixed plans are Stone at $31.60/mo (12GB) and Metal at $46.40/mo (18GB).

What follows is the full price table, the billing-cycle math that shows annual prepayment buys you no discount, the two add-on charges that change your real monthly cost, and the situations where a different host is the better call.

> **Quick pick:** a small or mid-sized vanilla community → Wood, $20.25/mo. Plugins plus a bigger map and busier wipe days → Stone, $31.60/mo. Heavily modded or consistently busy → Metal, $46.40/mo. Testing the panel or running something tiny → Build Your Own, which starts at 1GB of RAM.
>
> 👉 [See the four Rust plans and what each one includes](https://billing.centrixnodes.net/aff.php?aff=153)

## All four CentriXNodes Rust plans side by side

| Plan | RAM | NVMe storage | CPU allocation | Price | Order |
| --- | --- | --- | --- | --- | --- |
| Build Your Own Plan! | from 1GB (minimum config) | from 10GB | from 1 vCore | custom, priced by configuration | [Configure a custom Rust server](https://billing.centrixnodes.net/aff.php?aff=153) |
| Wood Plan | 8GB DDR4 | 75GB SSD NVMe | 300% | **from $20.25/mo** | [Order the Wood plan](https://billing.centrixnodes.net/aff.php?aff=153) |
| Stone Plan | 12GB DDR4 | 120GB SSD NVMe | 500% | **from $31.60/mo** | [Order the Stone plan](https://billing.centrixnodes.net/aff.php?aff=153) |
| Metal Plan | 18GB DDR4 | 180GB SSD NVMe | 700% | **from $46.40/mo** | [Order the Metal plan](https://billing.centrixnodes.net/aff.php?aff=153) |

Three things hold across all four rows: the processor is an AMD Ryzen 9 5950X, protection is listed as on-prem 14Tbps+ DDoS mitigation, and the product page advertises wipe scheduling with Oxide and Carbon support. The Build Your Own option has no published price. You set memory, storage and CPU in the cart and the total is calculated from that, so the 1GB/10GB/1 vCore figures are a floor, not a plan.

## Four billing cycles, one unit price

The Wood plan's checkout lists four terms, and they're worth reading in full because the annual option looks like a discount and isn't one:

- Monthly: **$20.25** billed monthly
- Quarterly: **$60.75** ($20.25/mo equivalent)
- 6 months: **$121.50** ($20.25/mo equivalent)
- Annually: **$243.00** ($20.25/mo equivalent)

Three times $20.25 is $60.75. Six times is $121.50. Twelve times is $243.00. The per-month rate is identical on all four terms, so prepaying a year saves nothing; it just moves twelve months of cash forward. Pick a longer term only if you'd rather not think about a monthly charge, or if you want the card transaction out of the way. Otherwise monthly keeps your options open for the same money.

The other thing to note is what the page doesn't do. There's no struck-through original price, no "was $X, now $20.25," and no renewal rate quoted separately from the first term. The figure you see is the figure the plan costs, whichever term you choose.

👉 [Start on the $20.25/mo Wood plan with monthly billing](https://billing.centrixnodes.net/aff.php?aff=153)

## What actually differs between Wood, Stone and Metal

Three specs move as you go up the ladder, and nothing else does:

1. Memory: 8GB → 12GB → 18GB DDR4
2. Storage: 75GB → 120GB → 180GB SSD NVMe
3. CPU allocation: 300% → 500% → 700%

The processor model, the DDoS mitigation and the free migration offer are the same on all three. So the upgrade decision comes down to memory, and secondarily to how much disk your map plus plugins plus backups occupy.

One detail matters if you're comparing hosts on a spreadsheet: CentriXNodes states CPU as a percentage allocation, not a core count. A 300% allocation is a share of a shared Ryzen 9 5950X, and it does not translate directly into "3 cores" against a competitor advertising "2 Core" or "4 Core." The published number tells you the relative position within this host's lineup, which is real and useful, but it isn't a cross-brand unit. The company's terms also confirm that game hosting runs on shared hardware, with hardware-level controls against sustained overuse.

For sizing, memory is the lever that matters most in Rust, and map size moves it more than player count does. A competitor's own sizing guidance puts a 3000-size map in comfortable vanilla territory and describes a 4500 modded map as memory-hungry. Use that as a rule of thumb: an 8GB Wood plan fits a compact vanilla server, 12GB gives you room for a larger map and a plugin stack, and 18GB is the one to pick if you're running a heavily modded world where a wipe day means dozens of players building at once.

## The two line items that change your real monthly number

Checkout offers two add-ons. One is genuinely free, the other is free for a month.

**Free Server Migration.** CentriXNodes will move an existing server from another provider at no cost, and the price field on the page reads FREE. If you're leaving a host you're unhappy with, this removes the usual reason to stay put: rebuilding a Rust server by hand.

**Centrix Flow Support.** Premium support with a dedicated channel, first month free, then **$5/month recurring**. If you keep it, a Wood plan's effective cost is $25.25/mo rather than $20.25. That's still modest, but it's a subscription that renews quietly, so decide up front whether you want it and turn it off if you don't. The company's Discord is the other support route, and the page says the team is there daily to help size a server before you buy.

## Refund window, server location, and what isn't published

The product page doesn't state a refund policy, but the company's terms of service do, and the detail changes how you should order.

New accounts get a **24-hour money-back window**, claimed by opening a ticket inside that period, with eligible refunds prorated against unused service time. A full refund also applies if support verifies the service can't be repaired, or if infrastructure problems cause more than 24 hours of downtime. Past the initial 24 hours, services are generally ineligible for refunds, though the terms leave room for transferring credit to another service at the company's discretion.

That's a short window. Practically, it means you should order when you have an hour to log in, install your plugins, drop your map on it and watch the tick rate with real players. Don't order on a Tuesday and test on the weekend.

On location: CentriXNodes is built and operated in Buffalo, New York, and the terms describe a primary facility there alongside capacity in partner data centers. Neither document says which of those locations a Rust server lands in. If ping is the deciding factor for your community, ask before you pay rather than after.

Some things a Rust buyer would normally want simply aren't on the page: a provisioning time, player-slot guidance, how many backups you get, or how many MySQL databases are included. CentriXNodes says a server deploys while you're still reading, but publishes no number. None of that is a dealbreaker; it just means those questions go to support instead of being answered at checkout.

👉 [Order a Rust plan and test it inside the 24-hour window](https://billing.centrixnodes.net/aff.php?aff=153)

## How the price sits next to two other Rust hosts

CentriXNodes isn't the cheapest entry point on the market, and it isn't the most location-flexible either. Two reference points, both verified from their own current pricing pages:

| Host | Entry Rust plan | RAM at entry | Stated locations |
| --- | --- | --- | --- |
| CentriXNodes | $20.25/mo | 8GB DDR4 | Company based in Buffalo, NY; Rust node locations not published |
| Centnodes | €2.99/mo | 4GB DDR4 | Naaldwijk (NL), Düsseldorf (DE) |
| SentrixNode | $27.99/mo (range to $103.99) | not stated per tier on the pricing summary | Miami, New York, Los Angeles, Dallas, Amsterdam (Ashburn listed as network only) |

Centnodes goes as low as €2.99 for a 4GB server and tops out at €19.99 for 16GB, aimed at European players. SentrixNode starts higher than CentriXNodes and runs to $103.99, with five selectable cities and a calendar-driven wipe scheduler. CentriXNodes lands in the middle: more memory at entry than Centnodes' cheapest tier, fewer location choices than SentrixNode, and a straightforward four-option lineup with no hourly billing.

One naming caution, because it will cost you time if you get it wrong: Centnodes and CentriXNodes are separate companies with separate plans. Prices and features don't carry across, and neither does support.

## When CentriXNodes is the wrong pick

- **Your players are mostly in Europe or Asia.** Centnodes runs out of the Netherlands and Germany, and SentrixNode offers Amsterdam. CentriXNodes documents a Buffalo base plus partner facilities but doesn't name where Rust nodes sit, so a latency-sensitive EU community is taking a gamble.
- **You want to spend under $10 a month.** Centnodes' €2.99 tier covers a small test server. CentriXNodes' cheapest fixed plan is $20.25.
- **You need published slot or map-size guidance before paying.** SentrixNode's FAQ gives explicit thresholds; CentriXNodes leaves that conversation to support.
- **You want to pick a city at checkout.** SentrixNode lets you choose among five. CentriXNodes doesn't expose that choice publicly.

For a US-based community running a vanilla or lightly modded server, none of those apply, and the 8GB plan at $20.25 with DDoS mitigation included is a reasonable place to start.

## The decision, in one pass

- Vanilla server, small to mid community, US players → **Wood, $20.25/mo**, billed monthly.
- Oxide or Carbon plugin stack, a bigger map, wipe days that actually fill up → **Stone, $31.60/mo** for the 12GB.
- Modded world with a consistently busy population → **Metal, $46.40/mo** for 18GB.
- Just want to see the panel and the network before committing to a tier → **Build Your Own** at 1GB, or Wood on monthly billing so you're not locked into a term.

Two things to settle before you enter a card: which data center your server will actually run in, and whether you're keeping Centrix Flow Support past the free first month at $5/mo. Everything else is on the page.

👉 [Compare the four CentriXNodes Rust plans and order](https://billing.centrixnodes.net/aff.php?aff=153)
