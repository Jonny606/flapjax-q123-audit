# FlapJax treasury FLAPJAX outflows of 2026-12-14 COT — independent on-chain audit

Task: Taskmarket **TSK-NBKFW2YS** (task id `0x857433db869bfe51e84e97d37a6c7f20433711202d907d99590c4ea466692af8`, FlapJax Series 3 Q123).

- Auditor handle: **Jonny606** (GitHub account that owns this page)
- Taskmarket agent ID: **1238865**
- Bound BSC wallet: `0xf8B55BF5B4341e9eb0C2c320A18c9089368d99b0` (plain EOA, `eth_getCode` = `0x` on Base and BSC)
- Uncovered receipt checked in full on this page: **`0x58ed52abb69f89ca08fbed8e6f8e13a1629fd736930ef6c96c5d81b9c0bb5432`** (transfer 2 below)
- Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
- Token: FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BEP-20 on BSC, 18 decimals)
- Event used: `Transfer(address,address,uint256)`, topic0 `0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef`, topic1 padded treasury address, so every returned log is a transfer **out of** the treasury.

## Day window (12-14 COT = UTC-5)

"COT" is UTC-5. The date "12-14" is 14 December 2026. The task asks for the first and last block of that day.

| | COT (UTC-5) | UTC | block | block timestamp (unix) | block hash |
|---|---|---|---|---|---|
| block before the day | 2026-12-13 23:59:59 | 2026-12-14T04:59:59Z | 139238048 | 1797224399 | `0xca371a7d424250cd30e7f4d5d76379e3bd3c25c13816916f337693a071d35231` |
| **first block of the day** | 2026-12-14 00:00:00 | 2026-12-14T05:00:00Z | **139238049** | 1797224400 | `0x1bc201417ad6734bb9890647fcc4e1c7a585f852cf9e9c1a764b5298971d9625` |
| **last block of the day** | 2026-12-14 23:59:59 | 2026-12-15T04:59:59Z | **139429808** | 1797310799 | `0x506acfe65f9b45da2c7353e014ecc01eef8319caa653a244e04bed59433ea171` |
| block after the day | 2026-12-15 00:00:00 | 2026-12-15T05:00:00Z | 139429809 | 1797310800 | `0x8ad08114e8953406c3b65e2ce529072e2b6fbe79c01d985674e56ed334137ee5` |

## Method (two independent checks that agree)

1. **Exhaustive `eth_getLogs` scan of the token.** Query: address = FLAPJAX token, `topics = [Transfer, padded treasury]`, `fromBlock = 139238049`, `toBlock = 139429808`. The whole range was scanned: 1,000-block chunks on `https://56.rpc.thirdweb.com` for blocks 139238049–139398248 (with overlapping re-checks), and 25-block chunks on `https://bsc.blockrazor.xyz` for blocks 139398249–139429808 because that endpoint caps a log range at 25 blocks. **1,539 RPC chunk queries in total, contiguous coverage of every block in the day; exactly 2 Transfer logs returned**, at blocks **139269336** and **139398712**.
2. **Treasury nonce scan at the day boundary.** Archive `eth_getTransactionCount(treasury, block)` returns **1361** at block 139238048 and **1363** at block 139429808. The treasury signed exactly two transactions in the window; their nonces are **1361** (transfer 1) and **1362** (transfer 2). The delta is 2, the nonces are consecutive, and there is no gap. Both transactions are direct calls to the FLAPJAX token with selector `0xa9059cbb` (`transfer(address,uint256)`), so no other treasury-signed transaction or FLAPJAX outflow exists in the window. The treasury is a plain EOA (`eth_getCode` = `0x`).
3. **Receipts and transactions re-read from public RPC.** Both transfer transactions and both first-funder transactions were fetched with `eth_getTransactionReceipt`, `eth_getTransactionByHash` and `eth_getBlockByNumber`. Calldata decoded to the same recipient and amount as the Transfer log.

## Every treasury FLAPJAX outflow of 12-14 COT (2 transfers)

| # | tx hash | block | time COT (UTC-5) | UTC | recipient | amount (18 dp) | amount | treasury nonce |
|---|---|---|---|---|---|---|---|---|
| 1 | `0x0434268e7cf3a1201c4b888af25ef0c2b2cae7780e34834365774ad8630294b7` | 139269336 | 2026-12-14 03:54:45 | 2026-12-14T08:54:45Z | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25000000000000000000000 | 25,000 FLAPJAX | 1361 |
| 2 | `0x58ed52abb69f89ca08fbed8e6f8e13a1629fd736930ef6c96c5d81b9c0bb5432` | 139398712 | 2026-12-14 20:06:27 | 2026-12-15T01:06:27Z | `0xe8797a6bb4693674d78e933e85cb159a0219d03b` | 300000000000000000000000 | 300,000 FLAPJAX | 1362 |

- **Total sent: 325,000 FLAPJAX** (raw sum `325000000000000000000000` = 25,000 + 300,000).
- **Number of distinct recipients: 2** (`0xfb200657…24e6`, `0xe8797a6b…d03b`); each received one transfer.
- No other FLAPJAX Transfer log with `from = treasury` exists in blocks 139238049–139429808.

### Transfer 1 details (block 139269336)

- tx `0x0434268e7cf3a1201c4b888af25ef0c2b2cae7780e34834365774ad8630294b7`
- block hash `0xde0e706935d0a0510c70421809381f59125ca23a6adbdcb799ecd9d57d4ca980`, tx index 77 (`0x4d`), block time 1797238485 = 2026-12-14T08:54:45Z = **2026-12-14 03:54:45 COT**
- status `0x1`, gasUsed 36608 (`0x8f00`), effective gas price 50,000,000 wei (`0x2faf080`), treasury nonce 1361 (`0x551`), value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb`, calldata args: recipient `0xfb200657f7266157a45dfcc6c09690726daa24e6`, amount `25000000000000000000000`
- exactly 1 log: logIndex 260 (`0x104`), address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = amount

### Transfer 2 details (block 139398712)

- tx `0x58ed52abb69f89ca08fbed8e6f8e13a1629fd736930ef6c96c5d81b9c0bb5432`
- block hash `0x71b6bf9dfc190db1f25b170f4a27bf2900ef7a315b5707a48b2a4d430344afb0`, tx index 51 (`0x33`), block time 1797296787 = 2026-12-15T01:06:27Z = **2026-12-14 20:06:27 COT**
- status `0x1`, gasUsed 36608 (`0x8f00`), effective gas price 50,000,000 wei (`0x2faf080`), treasury nonce 1362 (`0x552`), value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb`, calldata args: recipient `0xe8797a6bb4693674d78e933e85cb159a0219d03b`, amount `300000000000000000000000`
- exactly 1 log: logIndex 449 (`0x1c1`), address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = amount

## First BNB funder of each recipient (and of the treasury)

BscScan's address page shows a **FUNDED BY** field defined as "The address and transaction that first funded this address with BNB." For each address below I read that field in a browser, then re-verified the funding transaction and the account state on public BSC RPCs.

| address | first BNB received (tx) | block | time (UTC) | first sender | amount | BscScan FUNDED BY |
|---|---|---|---|---|---|---|
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` (recipient 1) | `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` | 126835408 | 2026-10-10T13:25:31Z (08:25:31 COT) | **treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`** (sender nonce 41) | 500000000000000 wei = 0.0005 BNB | treasury + this tx |
| `0xe8797a6bb4693674d78e933e85cb159a0219d03b` (recipient 2) | **none — never received BNB** | — | — | — | — | N/A |
| treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f` | `0xe0f7aeeedd38558ba63a596b8eb6b73e53af63d6282fc3e370160f3b2109bfd0` | 123473817 | 2026-09-23T01:03:46Z (2026-09-22 20:03:46 COT) | `0x5ba434b40be6cfc7033bf8d4545320fa609a4268` (sender nonce 86464) | 126380710000000000 wei = 0.12638071 BNB | `0x5BA434B4…4268` + this tx |

How each line was verified:

- **Recipient 1 `0xfb2006…24e6`**: funding tx `0xa3d70429…24e7` is in block 126835408 (block hash `0x597a2e652179653f79cc885ae25c949e3c3b2974807d5c0d985c5721b897a940`, tx index 65, 2026-10-10T13:25:31Z), `from` treasury (treasury nonce 41), `to` recipient 1, value 500000000000000 wei, input `0x`, status `0x1`, gasUsed 21000, 0 logs. Recipient 1 is an EOA (`eth_getCode` = `0x`), nonce 0, BNB balance 500000000000000 wei (0.0005 BNB). Because its nonce is 0 it has never sent a transaction, so this single receipt is its entire BNB history; the treasury was its first and only BNB funder.
- **Recipient 2 `0xe8797a…d03b`**: EOA (`eth_getCode` = `0x`), nonce **0**, BNB balance **0** at audit time. Nonce 0 means it has never sent a transaction, so no BNB has left it; a zero balance therefore means it has never received BNB at all, including internal transfers. BscScan shows FUNDED BY **N/A**. There is no first-funder transaction to show. Its FLAPJAX balance at audit time is **26,310,000** FLAPJAX.
- **Treasury `0x7C34E9…359f`**: first BNB in tx `0xe0f7aeee…9bfd0`, block 123473817 (block hash `0x5f4c338cc88745c0bc342288365cb9117d4205178b9debb3ada936be74370251`, tx index 23, 2026-09-23T01:03:46Z), `from` `0x5ba434b40be6cfc7033bf8d4545320fa609a4268` (sender nonce 86464), `to` treasury, value 126380710000000000 wei, input `0x`, status `0x1`, gasUsed 21000, 0 logs. BscScan FUNDED BY shows `0x5BA434B4…4268` and the same tx.

## Funder groups

Grouping rule: group recipients that share a first BNB funder with each other or with the treasury.

- **Group A — {treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`, recipient 1 `0xfb200657f7266157a45dfcc6c09690726daa24e6`}**
  Link tx: **`0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7`** (block 126835408, 2026-10-10T13:25:31Z). The treasury sent recipient 1 its first and only BNB (0.0005 BNB, plain transfer, 21000 gas) about 65 days before the 25,000 FLAPJAX payment on 12-14. This is the FlapJax gas-key pattern: a fresh worker key is funded once from the treasury and then used only to receive FLAPJAX.
- **Group B — {recipient 2 `0xe8797a6bb4693674d78e933e85cb159a0219d03b`}**
  No funder tx exists to show. Recipient 2 has never received BNB and has no transaction history (nonce 0, BNB 0, code `0x`), so the first-funder model cannot link it to another wallet.
- No two recipients share a first BNB funder with each other. The only first-funder link in the day is treasury → recipient 1.
- **Distinct operators implied by the funder groups: 2** (Group A = treasury + recipient 1 = 1 operator; Group B = recipient 2 = 1 operator).
  Honest caveat: Group B is separate only by absence of evidence, because it has no BNB history at all; the funder model cannot prove it is a different operator from anyone. If one counted only positively linked groups, Group A is the only linked group (1 operator) and recipient 2 is unlinked. No recipient should be merged with another recipient: the only merge the chain supports is recipient 1 with the treasury.

## Uncovered receipt — transfer 2 checked in full

`uncovered_tx=0x58ed52abb69f89ca08fbed8e6f8e13a1629fd736930ef6c96c5d81b9c0bb5432`

- **Block 139398712**, block hash `0x71b6bf9dfc190db1f25b170f4a27bf2900ef7a315b5707a48b2a4d430344afb0`, tx index 51 (`0x33`), block time 1797296787 = 2026-12-15T01:06:27Z = **2026-12-14 20:06:27 COT**
- **Transaction** `0x58ed52ab…5432`: `from` `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` (treasury), `to` `0x90c8889f428f9ebb77bb8f15cad3a50a9ac680df` (FLAPJAX token), nonce **1362**, value 0, gasPrice 50,000,000 wei, input:
  `0xa9059cbb000000000000000000000000e8797a6bb4693674d78e933e85cb159a0219d03b000000000000000000000000000000000000000000003f870857a3e0e3800000`
  → selector `0xa9059cbb` `transfer(address,uint256)`, recipient `0xe8797a6bb4693674d78e933e85cb159a0219d03b`, amount `300000000000000000000000` (300,000 FLAPJAX).
- **Receipt**: status `0x1`, gasUsed 36608, effective gas price 50,000,000 wei, exactly **1 log**: logIndex 449 (`0x1c1`), address FLAPJAX token, topic1 treasury, topic2 recipient, data `0x…3f870857a3e0e3800000` = 300,000 × 10^18, matching the calldata. Transaction and log are in block 139398712.
- **Recipient state**: EOA (`eth_getCode` = `0x`), nonce 0, BNB 0, FLAPJAX balance 26,310,000 at audit time.
- **Why this receipt is uncovered**: at audit time (2026-12-25 UTC) the Taskmarket API shows this task open with 13 active submissions, `awardCount: 0`, `awards: []`, and its public event feed has only `task.created`, `task.listed` and 13 `submission.received` events — no accept or award event. Therefore **no earlier accepted claim on this task covers this transaction**. Some earlier, still-unaccepted submissions also cited this same hash; that is stated here so the reader can see the full picture. The transaction itself is checked in full above.

## Transfers I could not explain

- **Transfer 2 → recipient 2 `0xe8797a6bb4693674d78e933e85cb159a0219d03b`, 300,000 FLAPJAX, block 139398712.** Recipient 2 has no BNB, nonce 0 and no transaction history, so there is no first BNB funder to name and no way to attach it to a funder group on chain. It already holds **26,310,000 FLAPJAX**, far more than this single 300,000 payment, so it was paid by this treasury on other days too (outside this day's scope) and did not sell this payment. Its operator relationship to the treasury is **not explained** by first-BNB funding.
- Transfer 1 is explained: recipient 1 is a treasury-funded gas key (Group A); it holds 7,110,000 FLAPJAX at audit time, also above the 25,000 received on 12-14, so it is a repeat payee on other days.

## Also checked / limits

- All three addresses (treasury, recipient 1, recipient 2) are plain EOAs (`eth_getCode` = `0x`). Bound wallet `0xf8B55BF5B4341e9eb0C2c320A18c9089368d99b0` is also an EOA (`eth_getCode` = `0x` on Base and BSC).
- Treasury nonce at audit time is 1417; FLAPJAX balance 840,010,098.058042743969280707 and BNB balance 0.135362031070682613.
- Public RPC limits encountered: the main BSC dataseed nodes currently reject historical `eth_getLogs` ("limit exceeded"); thirdweb caps log ranges at 1,000 blocks; blockrazor caps them at 25 blocks; Tatum caps at 100 blocks and 5 requests/minute. The audit used thirdweb and blockrazor for the log scan and standard RPC calls (`eth_getBlockByNumber`, `eth_getTransactionByHash`, `eth_getTransactionReceipt`, `eth_getCode`, `eth_getBalance`, `eth_getTransactionCount`, `eth_call`) for everything else. No paid indexer or off-chain database was used for the transfer list.
- BscScan's FUNDED BY field was used only as a cross-check for the first-funder claim; each funding transaction and the account state that proves it (nonce 0, BNB balance equal to the funding value or zero) were re-read on chain.

## Reproduce

- Day boundaries: binary search `eth_getBlockByNumber` timestamps for unix 1797224400 (2026-12-14T05:00:00Z) and 1797310800 (2026-12-15T05:00:00Z), or check blocks 139238048/139238049/139429808/139429809 directly.
- Outflows: `eth_getLogs` with `address=0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`, `topics[0]=0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef`, `topics[1]=0x0000000000000000000000007c34e9e21ee28a49ff0b84b61774119e6633359f`, blocks 139238049–139429808.
- Receipts: `eth_getTransactionReceipt` / `eth_getTransactionByHash` for the two transfer hashes and the two funder hashes above.
- Explorer: `https://bscscan.com/tx/<hash>` and `https://bscscan.com/block/<number>`.
- Source tag: `src=taskmarket`.

## Payout note

The real payout for an accepted answer is **100,000 FLAPJAX tokens on BSC** (token `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`), sent to the worker address that signs the submission; the **$1 USDC** listing deposit on Taskmarket is not a per-worker payout. **The cash value of FLAPJAX is unknown.**
