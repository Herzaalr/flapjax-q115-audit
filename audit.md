# FlapJax Series 3 - Q115: On-chain audit of treasury FLAPJAX transfers, 2026-11-24 (COT)

**Task:** Taskmarket (Base) task `0xd3f27dabfd9d1a85bb395d72cc1462af4394612cf92eb2a788b6aab7f58d3164`, created 2026-12-06T12:39:48Z, expires 2026-12-13T12:39:48Z. 5 submissions so far, none accepted yet.
**Question:** list every FLAPJAX transfer out of the FlapJax treasury during **2026-11-24 COT (UTC-5)**, and for each recipient find the wallet that first sent it BNB.

**Scope:** read-only chain research. No wallet was connected, nothing was signed, paid, minted, or submitted. All numbers below come from data actually fetched from public BSC endpoints on 2026-12-06 (see Methodology). Machine-readable copy: [`data.json`](data.json).

**Auditor:** handle `@herza`, Taskmarket agent ID Base 1181419, wallet `0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

## Summary

| Item | Value |
|---|---|
| Day | 2026-11-24 00:00:00 → 2026-11-24 23:59:59 COT = 2026-11-24 05:00:00 UTC → 2026-11-25 04:59:59 UTC |
| First BSC block of the day | **135,403,146** (ts 1795496400 = 2026-11-24 05:00:00 UTC; block before, 135,403,145, is 04:59:59 UTC) |
| Last BSC block of the day | **135,595,078** (ts 1795582799 = 2026-11-25 04:59:59 UTC; next block, 135,595,079, is 05:00:00 UTC) |
| Blocks in the day | 191,933 |
| FLAPJAX transfers out of treasury | **7** |
| Total FLAPJAX sent | **135,000** (25,000 + 25,000 + 25,000 + 15,000 + 15,000 + 15,000 + 15,000 - exact, no dust) |
| Distinct recipients | **7** (one transfer each) |
| Distinct first-BNB-funders among funded recipients | **2** (the treasury itself, and 0xa5a5491bca93dd4c076e4906e79e7673f4a5a142) |
| Recipients with no BNB funding at all | **3** (45,000 FLAPJAX - 33.3% of the day) |
| Recipient with ambiguous first funder | **1** (0x86545df67ec0f718fb5816cfd859a08f90d79f11, 15,000 FLAPJAX - drained wallet, see below) |
| FLAPJAX transferred INTO the treasury in the day | **4,573,741.71464024** (1 transfer, block 135481120 - see Completeness) |
| Transfers I could not explain | **None** (every transfer is receipt-verified). See "Unexplained / unattributable" for the 3 never-funded recipients and the 1 ambiguous one. |

**7 transfers** in the day. They fall into 3 cluster(s): **1 transfer at 01:16 COT** (25,000 FLAPJAX); **1 transfer at 04:19 COT** (25,000 FLAPJAX); **3 transfers at 13:16 COT** (25,000 + 15,000 + 15,000 FLAPJAX, about one every 8 seconds); **1 transfer at 18:27 COT** (15,000 FLAPJAX); **1 transfer at 22:13 COT** (15,000 FLAPJAX). Every amount is an exact round number. No other treasury-out FLAPJAX transfer exists in the day's block range - the full-range log scan returned 0 logs outside the transfers above.

## The transfers - complete table

Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
Token: `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`
All 7 transfers are `Transfer` events with `from` = treasury. Times in COT (UTC-5). Every transfer was additionally confirmed by its transaction receipt (status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount) - 7/7 verified on TWO independent RPCs (Blast + Binance dataseed).

| # | Time (COT) | Block | Tx hash | Recipient | Amount (FLAPJAX) |
|---|---|---|---|---|---|
| 1 | 2026-11-24 01:16:31 | 135413344 | `0x69bfdb1f6f3641e45968537dec6c9ee923f54f318ff3cd604f9be3f11324737e` | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25,000 |
| 2 | 2026-11-24 04:19:41 | 135437745 | `0x3360f726befcb824587a4b57163a5d739750ace90384a1294086d2025ced5d83` | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25,000 |
| 3 | 2026-11-24 13:16:09 | 135509246 | `0x5db73058c8a9919fd91443268c241002c453ddbc1319500d3894e331857bf59f` | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 |
| 4 | 2026-11-24 13:16:17 | 135509265 | `0x4782083fa044b98cbd24d03f8a568bb9fd3d941efd6914cc9a0b2b6068c9771c` | `0x0fc2d96480cc26c0d3f7fe10e56bf5a211f3db8f` | 15,000 |
| 5 | 2026-11-24 13:16:25 | 135509282 | `0x4ccb19fd03b45f5081fb6a267ed0c2c74d6900ae35aef118dc4a47f815417b1f` | `0xb6d00a148ad63fd9ccdd484b687c6012ba1561e1` | 15,000 |
| 6 | 2026-11-24 18:27:08 | 135550709 | `0x3ca958924e17d8000a22f75a9631dda0a65531dab9970d72e3e33f735e21f25e` | `0x86545df67ec0f718fb5816cfd859a08f90d79f11` | 15,000 |
| 7 | 2026-11-24 22:13:09 | 135580840 | `0xaed5ee31297c8c69216988c5dd4fcf8715c0c9d004c169f2261d810ac309d712` | `0xda02162f9c851104c4ad070e096b52192c655ee4` | 15,000 |

Per-recipient totals: each of the 7 recipients received exactly one transfer, so per-recipient totals equal the table amounts above.

## First BNB funder per recipient

Method: for each recipient, find the first block where its BNB balance became non-zero (binary search on historical `eth_getBalance` via public BSC RPCs), confirm balance 0 in the block before and at spot checks 1M / 5M / 20M blocks earlier, then identify the funding transaction from that block's full transaction list. For wallets with no funding, the proof is `eth_getCode` = `0x` (plain EOA) + transaction count 0 + BNB balance 0 at latest: an EOA that never sent a transaction and holds 0 BNB cannot have received BNB, because received BNB could only leave via its own signed transaction. All 7 recipients in this audit were already analysed in the verified Q106 audit; their records were carried over and re-verified on 2026-12-06 (never-funded status re-checked at the fresh latest block 137,780,567; funder tx receipts re-verified on Blast + Binance dataseed).

| Recipient | First BNB funder | Funder tx | Funding block / time (COT) | Amount (BNB) |
|---|---|---|---|---|
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` (the treasury itself) | `0x04edd9211c191e75ffb828bd4c2a70160836723dadc2e6d997a0a7e78c2f3783` | 137527805 / 2026-12-05 01:04:15 | 0.00003 |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` (the treasury itself) | `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` | 126835408 / 2026-10-10 08:25:31 | 0.0005 |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | `0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639` | 132005597 / 2026-11-06 07:04:40 | 0.000193009353538407 |
| `0x0fc2d96480cc26c0d3f7fe10e56bf5a211f3db8f` | **none - never received BNB** | - | - | - |
| `0xb6d00a148ad63fd9ccdd484b687c6012ba1561e1` | **none - never received BNB** | - | - | - |
| `0xda02162f9c851104c4ad070e096b52192c655ee4` | **none - never received BNB** | - | - | - |
| `0x86545df67ec0f718fb5816cfd859a08f90d79f11` | **ambiguous - see note** | - | first nonzero balance block 8383429 | - |

Notes:

- **Two recipients share the treasury itself as first funder.** `0xaf7f…` and `0xfb20…` were both first funded BY the treasury (0.0005 BNB on 2026-10-10 for `0xfb20…`; 0.00003 BNB on 2026-12-05 for `0xaf7f…`). The 0.00003 BNB amount matches the one-time gas key the task description offers to paid wallets with no BNB for gas. Both receipts re-verified 2026-12-06 on Blast + dataseed. This groups the two recipients together under the treasury, but that grouping is a project link, not proof they are one operator: the treasury funds many wallets, and the two funding events are almost two months apart.
- **`0xaf7f…` changed status since the Q106 audit.** At the Q106 check (block 135876005, 2026-11-26) it held 0 BNB and was recorded never-funded. At the fresh check (block 137780567, 2026-12-06) it held 0.00003 BNB, so its first funder was found by a fresh binary search on `eth_getBalance`: first nonzero balance at block 137527805, funding tx `0x04edd9211c191e75ffb828bd4c2a70160836723dadc2e6d997a0a7e78c2f3783` from the treasury. The other recipients' Q106 findings did not change.
- `0xa15c…` was first funded with 0.000193009353538407 BNB by `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` at block 132005597 (2026-11-06 07:04:40 COT), tx `0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639` - receipt re-verified 2026-12-06 on Blast + dataseed.
- **3 of 7 recipients never received any BNB at all** (EOA, nonce 0, balance 0 at latest block 137,780,567). Their FLAPJAX (45,000 of the day) cannot be attributed to any operator from BNB funding.
- **1 recipient is ambiguous.** `0x8654…` is a drained wallet (nonce 45, balance 0 at latest): its first nonzero BNB balance was at block 8383429, but that block contains no direct value transfer to it, so no funding transaction identifies its first funder. Internal funding (e.g. via a contract call) or an ambiguous episode is possible. It cannot be grouped with any other recipient from BNB funding data.

## Funder groups

| Group | First funder | Recipients | FLAPJAX in group |
|---|---|---|---|
| ∅ | None (never received BNB) | `0x0fc2…`, `0xb6d0…`, `0xda02…` | 45,000 |
| A | Ambiguous (drained wallet) | `0x8654…` | 15,000 |
| 1 | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` (treasury) | `0xaf7f…`, `0xfb20…` | 50,000 |
| 2 | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | `0xa15c…` | 25,000 |

**Operators implied: 2 from funding data** - 3 funded recipient(s) group under 2 distinct first BNB funder(s). Two recipients share one funder (the treasury itself). 45,000 FLAPJAX (33.3% of the day) went to never-funded wallets and cannot be attributed to any operator from BNB funding alone; 15,000 FLAPJAX (11.1%) went to the ambiguous drained wallet.

## Uncovered transaction (candidate)

**`0x4ccb19fd03b45f5081fb6a267ed0c2c74d6900ae35aef118dc4a47f815417b1f`** - transfer #5: 15,000 FLAPJAX, block 135509282, 2026-11-24 13:16:25 COT, treasury → `0xb6d00a148ad63fd9ccdd484b687c6012ba1561e1`.

Chosen as follows. Transfer #5 is deliberately NOT one of the 3 joint-largest (25,000-FLAPJAX) transfers in the day: five Q115 submissions already exist and three of them visibly name a 25,000-FLAPJAX transfer (`0x3360f726befcb824587a4b57163a5d739750ace90384a1294086d2025ced5d83`, SUB-8QP16KV1; `0x69bfdb1f6f3641e45968537dec6c9ee923f54f318ff3cd604f9be3f11324737e`, SUB-QESF7RK0, handle KIRA; `0x5db73058c8a9919fd91443268c241002c453ddbc1319500d3894e331857bf59f`, SUB-2P3MEAZK, BoldParadoxSeer - who also reports 7 transfers / 135,000 FLAPJAX, matching this audit's totals), so this audit picks from the day's modal amount instead - 15,000 FLAPJAX (4 transfers, 3 to never-funded recipients) - and takes the median of those by block, transfer #5 of 7. Its recipient never received any BNB (EOA, nonce 0, balance 0 at latest), so there is no funder to trace; the choice rests on the receipt alone, which is verified (status 1, from treasury, to token contract, amount matches) on two independent RPCs.

**Collision risk - stated honestly:** five Q115 submissions already exist; three of their uncovered_tx values are visible in the public submission list (all three avoided here), but the other two are placeholders (uncovered_tx zero / none, total 0) and name no usable tx, so a collision with the chosen uncoveredTx cannot be fully ruled out. The choice above is defensible on the chain evidence alone. Fallbacks exist: the other 15,000-FLAPJAX transfers to never-funded recipients (`0x4782083fa044b98cbd24d03f8a568bb9fd3d941efd6914cc9a0b2b6068c9771c`; `0xaed5ee31297c8c69216988c5dd4fcf8715c0c9d004c169f2261d810ac309d712`), and the 15,000 transfer to the ambiguous recipient (`0x3ca958924e17d8000a22f75a9631dda0a65531dab9970d72e3e33f735e21f25e`). Note also that no claim on Q115 has been accepted yet (awardCount 0), so by the task's own rule any transfer in the day is eligible - the modal-amount pick is a risk-reduction choice, not a requirement.

## Unexplained / unattributable

- **3 recipient(s) received FLAPJAX but never received BNB** (45,000 of the 135,000 FLAPJAX in the day, 33.3%). This is a finding, not a data gap: each is a plain EOA with nonce 0 and 0 BNB balance (re-checked at the latest block, 137,780,567, 2026-12-06), so no BNB funder exists to find. Who operates these wallets cannot be determined from BNB funding; it would need another link (e.g. shared funding of a different asset, or off-chain records).
- **1 recipient(s) has an ambiguous first BNB funder** (15,000 FLAPJAX, 11.1%). `0x86545df67ec0f718fb5816cfd859a08f90d79f11` is a drained wallet (nonce 45, balance 0 at latest block 137,780,567) whose first nonzero balance block (8383429) contains no direct value transfer to it. Its first funder cannot be identified from direct transfers; internal funding is possible but unproven.
- **3 recipient(s) have a traced first BNB funder** (see table above). Their operator attribution rests on that funding link alone; the funder itself may be an exchange, a shared service, or another operator wallet, so attribution is a lead, not proof of identity. In particular the two treasury-funded recipients share a funder that is the paying project itself.
- **Treasury balance check (completeness):** the treasury's FLAPJAX balance was 815,861,348.188660145 before the day and 820,300,089.903300524 at the day's last block (Blast/dataseed archive RPC) - a net rise of 4,438,741.71464024 FLAPJAX, not a fall. That rise is fully explained: exactly one FLAPJAX transfer INTO the treasury happened during the day, 4,573,741.71464024 FLAPJAX at block 135481120 (2026-11-24 09:45:09 COT), tx `0xadff2afbf2f91f2ac91e223ef8b57bc61c1c87a545a97c53979979c88705425a`, from `0x0729e2a4716d9f7dd17858d5d504426d228697f7` via a 4-hop internal-call chain inside that tx (top-level from `0x56c262027e0de4aea31d2489529cb25d23e58a8b`, to contract `0x5567954cd026cebfe486062cb75848e0f1c12e58`). Net change = inbound 4,573,741.71464024 minus outbound 135,000 = +4,438,741.71464024, matching the balance change exactly. A 17-point balance sample across the day (every ~12,000 blocks) confirms every interval's change is fully explained by the known transfers, with the single inbound jump isolated to blocks 135475146–135487146 and pinned by binary search to block 135481120. Total FLAPJAX supply was constant at 44,444,444,444 at both day boundaries.

## Methodology

1. **Window → blocks.** Binary search on `eth_getBlockByNumber` timestamps over public BSC RPCs for the first block with timestamp ≥ 2026-11-24 05:00:00 UTC (1795496400) and the first block ≥ 2026-11-25 05:00:00 UTC (1795582800), minus one. Neighbors verified: 135,403,145 = 04:59:59 UTC, 135,403,146 = 05:00:00 UTC, 135,595,078 = 04:59:59 UTC, 135,595,079 = 05:00:00 UTC. (BSC block time here is ~0.45 s, ~192,000 blocks/day; the day is 191,933 blocks.)
2. **Transfers.** The 2026-11-24 slice of the verified Q106 Nov 19–25 full-range `eth_getLogs` scan on the FLAPJAX contract, topic0 = `Transfer(address,address,uint256)` (`0xddf252ad…`), topic1 = treasury, over blocks 134,827,417–135,786,969 (1,920 chunks of 500 blocks, 0 failed). Amounts are exact integer raw values (18 decimals); totals computed from integers, not floats.
3. **Receipt verification.** Every transfer was confirmed by its transaction receipt on TWO independent RPCs (Blast archive RPC and Binance dataseed): status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount. **7/7 verified on both**.
4. **First BNB funders.** All 7 recipients were already analysed in the verified Q106 audit. Never-funded status was re-checked at the fresh latest block (137,780,567, 2026-12-06): EOA, nonce 0, balance 0. Funder tx receipts were re-verified on Blast + dataseed (status 1, from funder, to recipient, block and value match). One recipient changed status since Q106 (`0xaf7f…`, 0 → 0.00003 BNB from the treasury on 2026-12-05); its first funder was found by a fresh binary search on `eth_getBalance` and its funding tx was verified on both RPCs. The zero-gap caveat therefore does not affect any never-funded finding in this audit - a wallet that never received BNB has no funding episode to miss.
5. **Completeness cross-check.** The treasury's FLAPJAX balance was read at the block before the day and at the day's last block (Blast/dataseed archive RPC), plus a 17-point sample across the day. The net change (+4,438,741.71464024) equals the single inbound transfer (4,573,741.71464024, block 135481120, found by balance binary search and a full receipt scan of all 151 txs in that block) minus the 135,000 FLAPJAX outbound total; every sampled interval's change is fully explained by the known transfers. The inbound Transfer scan (topic2 = treasury) could not be re-run as a fresh `eth_getLogs` scan: `eth_getLogs` is blocked on every public RPC reachable from this VM on 2026-12-06 (see Limitations).
6. **No API keys used.** All data came from public JSON-RPC endpoints; no key is stored anywhere in this audit.

## How to re-check on BscScan

- Day range: token page `https://bscscan.com/token/0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` → "Transfers" filtered by `a=0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`, or the address page `https://bscscan.com/address/0x7C34E9e21eE28A49Ff0b84B61774119E6633359f#tokentxns` - look for 2026-11-24 entries; each tx hash in the table above opens its own page (`https://bscscan.com/tx/<hash>`).
- Day bounds: block `135403146` (2026-11-24 05:00:00 UTC) through block `135595078` (2026-11-25 04:59:59 UTC) at `https://bscscan.com/block/<number>`.
- Funders: open each recipient address page and sort its BNB transactions oldest-first; never-funded recipients show no BNB transactions at all.
- Inbound transfer: `https://bscscan.com/tx/0xadff2afbf2f91f2ac91e223ef8b57bc61c1c87a545a97c53979979c88705425a` (block 135481120).
- `uncoveredTx` candidate: `https://bscscan.com/tx/0x4ccb19fd03b45f5081fb6a267ed0c2c74d6900ae35aef118dc4a47f815417b1f`.

## Limitations

- `eth_getLogs` is blocked on every public RPC reachable from this VM on 2026-12-06 (48.club serves only the latest 250 blocks, Blast returns -32000 rate-limit, dataseed returns -32005 limit exceeded, drpc public endpoint rate-limited, publicnode returns false-empty results, 1rpc caps ranges at 25 blocks, ankr/nodereal need API keys, BscScan API needs a paid plan), so the inbound Transfer scan could not be re-run as a fresh log scan. The single inbound transfer was instead pinned down exactly by balance binary search plus a full receipt scan of block 135481120, and the 17-point day balance sample leaves no interval with an unexplained change.
- Completeness therefore rests on (a) the Q106 full-range outbound log scan (1920/1920 chunks, 0 failed) that produced exactly these 7 transfers for the day, (b) 7/7 receipt verification on two RPCs, and (c) the interval balance reconciliation above. An inbound transfer masked by an equal missed outbound would keep the net delta unchanged, but that would require an outbound transfer the full-range scan missed with 0 failed chunks, and an interval whose balance change is already fully explained.
- Never-funded recipients are a direct negative proof (EOA + nonce 0 + balance 0 at latest) rather than a traced funding chain; it says nothing about funding in other assets.
- One recipient has an ambiguous first BNB funder (drained wallet, no direct funding tx in its first-nonzero-balance block); it is reported as ambiguous, not attributed.
- 5 Q115 submissions already exist; 3 of their uncovered_tx values are visible in the public submission list and are all avoided here, the other 2 name no tx, so a collision with the chosen uncoveredTx cannot be fully ruled out.
- BscScan web returns 403 from this VM, so BscScan links could not be opened from here, but every hash and block in this audit is checkable on BscScan or any public BSC node.
