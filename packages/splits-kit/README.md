# SplitsKit

> [!WARNING]
> **Splits no longer maintains this package, the SDK it is built on, the hosted data API (`api.splits.org`), the protocol Explorer or the protocol docs site.** The contracts are not affected: they still run onchain. For contract addresses, docs and step-by-step guides, go to [0xSplits/protocol](https://github.com/0xSplits/protocol).

## Install

### Install the package with yarn or npm:

```bash
yarn add @0xsplits/splits-kit

npm install @0xsplits/splits-kit

```

## What still works

SplitsKit is built on [splits-sdk-react](https://github.com/0xSplits/splits-sdk/blob/main/packages/splits-sdk-react/README.md#which-hooks-still-work), and parts of it rely on the data API:

- **`DisplaySplit`** loads the split and its balances through the API, so it no longer works.
- **`DisplaySplitViaProvider`** reads the split from the chain and still works, as long as your `SplitsProvider` config has no `apiConfig`. It doesn't support v1 splits on Ethereum mainnet. Without the API it shows balances only for the native token plus the tokens in `erc20TokenList`. It loads chain logos from kit.splits.org, which no longer serves them, so pass `displayChain={false}`.
- **`CreateSplit`** creates a v1 or v2 split onchain and still works.

The components link out to app.splits.org and the old protocol docs, which are no longer the place for protocol contracts. Pass `linkToApp={false}` to hide the app.splits.org links. For the contracts, use [0xSplits/protocol](https://github.com/0xSplits/protocol) instead.

## Documentation

The SplitsKit docs site is no longer maintained, and the Storybook demo is no longer online. For how the contracts work, see the [protocol docs](https://github.com/0xSplits/protocol/blob/main/docs/README.md).
