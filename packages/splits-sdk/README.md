# Splits Core SDK

> [!WARNING]
> **Splits no longer maintains this SDK, its hosted data API (`api.splits.org`), the protocol Explorer or the protocol docs site.** The contracts are not affected: they still run onchain. For contract addresses, docs and step-by-step guides, go to [0xSplits/protocol](https://github.com/0xSplits/protocol).

## Install

### Install the package with yarn or npm:

```bash
yarn add @0xsplits/splits-sdk

npm install @0xsplits/splits-sdk
```

## Which methods still work

Methods that read from or write to the chain still work, given a viem public client for the chain (and a wallet client to send transactions). Methods that go through the data API don't: they call the unmaintained GraphQL API, or throw `MissingDataClientError` when no `apiConfig` is set.

Don't pass `apiConfig`. With it, `splitV2.distribute` looks up recipients through the API instead of the chain.

### Stop working

These need the data API. The same goes for their `estimateGas.*` and `callData.*` versions.

| Client                             | Method                                                                                                                                                                                                                                                              | Instead                                                                                                                                                                                                                                                |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `DataClient` (`client.dataClient`) | Every method: `getSplitMetadata`, `getAccountMetadata`, `getRelatedSplits`, `getSplitEarnings`, `getContractEarnings`, `getUserEarnings`, `getUserEarningsByContract`, `getLiquidSplitMetadata`, `getSwapperMetadata`, `getVestingMetadata`, `getWaterfallMetadata` | `getSplitMetadataViaProvider`, `getSplitActiveBalances` and the getters on each client below. To find the contracts an address receives from, see [Find your contracts](https://github.com/0xSplits/protocol/blob/main/guides/find-your-contracts.md). |
| `SplitV1Client`                    | `distributeToken`, unless you pass `splitFields`                                                                                                                                                                                                                    | Pass `splitFields` (recipients and distributor fee), for example from `getSplitMetadataViaProvider`.                                                                                                                                                   |
| `SplitV1Client`                    | `batchDistributeAndWithdraw`, `batchDistributeAndWithdrawForAll`                                                                                                                                                                                                    | Build the calls with `callData.distributeToken` (with `splitFields`) and `callData.withdrawFunds`, and send them with `multicall`.                                                                                                                     |
| `SplitV2Client`                    | `distribute`, when `apiConfig` is set and `splitFields` isn't                                                                                                                                                                                                       | Leave out `apiConfig` (it then reads recipients from the chain), or pass `splitFields`.                                                                                                                                                                |
| `WaterfallClient`                  | `recoverNonWaterfallFunds`                                                                                                                                                                                                                                          | Call the contract: [Recover other tokens](https://github.com/0xSplits/protocol/blob/main/guides/waterfall.md#recover-other-tokens).                                                                                                                    |
| `LiquidSplitClient`                | `distributeToken`                                                                                                                                                                                                                                                   | Call the contract: [Liquid split](https://github.com/0xSplits/protocol/blob/main/guides/splits.md#liquid-split).                                                                                                                                       |
| `SwapperClient`                    | `uniV3FlashSwap`                                                                                                                                                                                                                                                    | `universalSwap`, or call the contract: [Swapper](https://github.com/0xSplits/protocol/blob/main/guides/swapper.md).                                                                                                                                    |

### Still work

These read from or write to the chain directly.

| Client                                                                                           | Methods                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `SplitV1Client`                                                                                  | `createSplit`, `updateSplit`, `updateSplitAndDistributeToken`, `withdrawFunds`, `initiateControlTransfer`, `cancelControlTransfer`, `acceptControlTransfer`, `makeSplitImmutable`, `getSplitBalance`, `predictImmutableSplitAddress`, `getController`, `getNewPotentialController`, `getHash`, `getSplitMetadataViaProvider`, `getSplitActiveBalances`, and `distributeToken` with `splitFields` |
| `SplitV2Client`                                                                                  | Every method, including `distribute` when `apiConfig` isn't set                                                                                                                                                                                                                                                                                                                                  |
| `WaterfallClient`                                                                                | Every method except `recoverNonWaterfallFunds`                                                                                                                                                                                                                                                                                                                                                   |
| `LiquidSplitClient`                                                                              | Every method except `distributeToken`                                                                                                                                                                                                                                                                                                                                                            |
| `SwapperClient`                                                                                  | Every method except `uniV3FlashSwap`                                                                                                                                                                                                                                                                                                                                                             |
| `VestingClient`, `TemplatesClient`, `PassThroughWalletClient`, `WarehouseClient`, `OracleClient` | Every method                                                                                                                                                                                                                                                                                                                                                                                     |
| `SplitsClient`                                                                                   | `getTransactionEvents`, `multicall`                                                                                                                                                                                                                                                                                                                                                              |

Notes:

- `getSplitMetadataViaProvider` rebuilds a split from event logs, so your RPC needs to allow large `eth_getLogs` ranges. For v1 splits it doesn't work on Ethereum mainnet; to get their recipients, see [v1 on Ethereum mainnet](https://github.com/0xSplits/protocol/blob/main/guides/splits.md#v1-on-ethereum-mainnet).
- `SwapperClient.universalSwap` reads through `publicClient`, so pass a `publicClient` on the swapper's chain; `publicClients` alone isn't enough.

## Documentation

The SDK docs site is no longer maintained. For how the contracts work, see the [protocol docs](https://github.com/0xSplits/protocol/blob/main/docs/README.md); for step-by-step guides, see the [guides](https://github.com/0xSplits/protocol/blob/main/guides/README.md).

### Viem vs Ethers

The Splits SDK uses Viem under the hood. There is an older version of the SDK that uses ethers-v5, also unmaintained.
If you would like to use that instead, you can install it with:

```bash
yarn add @0xsplits/splits-sdk@2

npm install @0xsplits/splits-sdk@2
```
