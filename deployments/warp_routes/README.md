# Warp Routes

The warp routes between Humanode and Base, on mainnet and testnet, one directory per route symbol:

| Route ID                                  | Chains                           | Token                                                                                                           |
| ----------------------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `HMND/base-humanode`                      | Base, Humanode                   | HMND: native on Humanode, synthetic on Base                                                                     |
| `USDC/base-humanode`                      | Base, Humanode                   | USDC: collateral on Base (Circle's USDC), synthetic on Humanode                                                 |
| `HmndUsdcLp/base-humanode`                | Base, Humanode                   | the LP token of the HMND/USDC Uniswap V2 pair on Base: collateral on Base, synthetic `HMND-USDC-LP` on Humanode |
| `HMND/basesepolia-humanodetestnet5`       | Base Sepolia, Humanode testnet 5 | the same, on testnet                                                                                            |
| `USDC/basesepolia-humanodetestnet5`       | Base Sepolia, Humanode testnet 5 | the same, on testnet                                                                                            |
| `HmndUsdcLp/basesepolia-humanodetestnet5` | Base Sepolia, Humanode testnet 5 | the same, on testnet, over a test pair                                                                          |

A route's `-config.yaml` gives its token addresses, names and symbols, which tell these tokens from others of the same name; its `-deploy.yaml` gives the configuration it was deployed with. A route's ID is its symbol and its chains in alphabetical order. The LP-token route's symbol, `HmndUsdcLp`, is not its token's: a route's symbol takes letters and digits only. The configs follow the WarpCore schema of the SDK, `@humanode-hyperlane/sdk`.

`warpRouteAllowlist.yaml` is empty: it lists bridge-only routes for an external routing engine, which these routes do not use.
