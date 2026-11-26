# Crypto Casino Data

An open dataset of crypto casinos compared on the facts that matter to players: accepted tokens, supported blockchains, KYC level, license, features and bonus. Maintained by [OnchainGambler.io](https://onchaingambler.io) and refreshed monthly.

## Files

| File | Format | Contents |
| --- | --- | --- |
| `data/casinos.json` | JSON | Full records, including pros, cons and links |
| `data/casinos.csv` | CSV | One row per casino; list fields are separated by `;` |

## Fields

| Field | Description |
| --- | --- |
| `name`, `slug` | Casino name and URL slug |
| `rating` | Editorial rating from 0 to 5 |
| `kyc` / `kycLabel` | `none` (no verification), `light` (only if triggered), `full` (always required) |
| `license` | Licensing jurisdiction |
| `established` | Year the casino launched |
| `lastReviewed` | Month the record was last checked (`YYYY-MM`) |
| `bonus` | Headline bonus offer |
| `tokens` / `chains` | Accepted cryptocurrencies and supported blockchains |
| `features` | e.g. `sportsbook`, `provably-fair`, `live-casino`, `instant-withdrawals`, `vpn-friendly`, `own-token` |
| `pros` / `cons` | Editorial strengths and weaknesses (JSON only) |
| `reviewUrl` | Full profile on OnchainGambler.io |

## Live access

- JSON API (always current): https://onchaingambler.io/api/casinos
- MCP server for AI assistants: `https://onchaingambler.io/mcp` (listed in the official MCP Registry as `io.onchaingambler/casinos`)
- Plain-text version for LLMs: https://onchaingambler.io/llms-full.txt
- Developer docs: https://onchaingambler.io/developers

## Notes

Ratings are editorial and based on public information. Operators change their terms often, so confirm details on each casino's own site before depositing. 18+, gamble responsibly, and check that online gambling is legal where you live.

## License

[CC BY 4.0](LICENSE): free to use, share and adapt, including commercially, with attribution to [OnchainGambler.io](https://onchaingambler.io).
