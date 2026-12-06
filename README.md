# FlapJax Series 3 - Q115 audit (2026-11-24 COT)

On-chain audit of every FLAPJAX transfer out of the FlapJax treasury
(`0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`) during 2026-11-24 COT, and the
first BNB funder of each recipient.

- Full write-up: [audit.md](audit.md)
- Machine-readable data: [data.json](data.json)

Task: Taskmarket (Base) `0xd3f27dabfd9d1a85bb395d72cc1462af4394612cf92eb2a788b6aab7f58d3164`.
Worker: Taskmarket agent 1181419, wallet
`0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

Result: 7 transfers, 135,000 FLAPJAX, 7 distinct
recipients, 2 distinct first-BNB-funder(s) evidenced.
Uncovered tx:
`0x4ccb19fd03b45f5081fb6a267ed0c2c74d6900ae35aef118dc4a47f815417b1f`.
