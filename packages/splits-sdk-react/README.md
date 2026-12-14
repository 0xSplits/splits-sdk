# Splits React SDK

> [!WARNING]
> **Splits no longer maintains this SDK, its hosted data API (`api.splits.org`), the protocol Explorer or the protocol docs site.** The contracts are not affected: they still run onchain. For contract addresses, docs and step-by-step guides, go to [0xSplits/protocol](https://github.com/0xSplits/protocol).

This is the react wrapper for the core splits sdk. It provides convenient hooks for easily
displaying 0xSplits data in a React app. The core sdk client is also available for performing
all contract transactions.

## Install

### Install the package with yarn or npm:

```bash
yarn add @0xsplits/splits-sdk-react

npm install @0xsplits/splits-sdk-react

```

## Which hooks still work

A hook works if the core SDK method it wraps still works: see [which methods still work](https://github.com/0xSplits/splits-sdk/blob/main/packages/splits-sdk/README.md#which-methods-still-work). Hooks that wrap API-backed methods stop working:

- **Data hooks:** `useContractEarnings`, `useUserEarnings`, `useUserEarningsByContract`, `useLiquidSplitMetadata`, `useSwapperMetadata`, `useVestingMetadata`, `useWaterfallMetadata`.
- **`useSplitMetadata` and `useSplitEarnings`**, unless you pass `{ requireDataClient: false }` and no API key. They then read from the chain instead. `useSplitEarnings` then returns only `activeBalances`, for the native token plus the tokens in `erc20TokenList`.
- **Transaction hooks:** `useDistributeToken` (unless you pass `splitFields`), `useDistributeTokenV2` (when an API key is set and `splitFields` isn't), `useDistributeLiquidSplitToken`, `useRecoverNonWaterfallFunds`, `useUniV3FlashSwap`.

`useSplitMetadataViaProvider` and the other transaction hooks talk to the chain and still work.

Don't pass `apiConfig` at all, so there is no data client. `SplitsProvider` builds a data client for any `apiConfig`, even `{ apiKey: '' }`; only `useSplitsClient` drops an `apiConfig` without an `apiKey`.

## Documentation

The SDK docs site is no longer maintained. For how the contracts work, see the [protocol docs](https://github.com/0xSplits/protocol/blob/main/docs/README.md); for step-by-step guides, see the [guides](https://github.com/0xSplits/protocol/blob/main/guides/README.md).

### Viem vs Ethers

The Splits SDK uses Viem under the hood. There is an older version of the SDK that uses ethers-v5, also unmaintained.
If you would like to use that instead, you can install it with:

```bash
yarn add @0xsplits/splits-sdk-react@0

npm install @0xsplits/splits-sdk-react@0
```
