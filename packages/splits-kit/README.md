# SplitsKit

> [!WARNING]
> **This package is no longer maintained.** Splits has shut down the protocol Explorer, the protocol docs site and the hosted data API (`api.splits.org`). The contracts are not affected: they still run onchain. For contract addresses, docs and step-by-step guides, go to [0xSplits/protocol](https://github.com/0xSplits/protocol).

## Install

### Install the package with yarn or npm:

```bash
yarn add @0xsplits/splits-kit

npm install @0xsplits/splits-kit

```

## What still works

SplitsKit is built on [splits-sdk-react](../splits-sdk-react/README.md#which-hooks-still-work), and parts of it rely on the data API:

- **`DisplaySplit`** loads the split and its balances through the API, so it no longer works.
- **`DisplaySplitViaProvider`** reads the split from the chain and still works, as long as your `SplitsProvider` config has no `apiConfig`. It doesn't support v1 splits on Ethereum mainnet.
- **`CreateSplit`** creates a v1 or v2 split onchain and still works.

The components link out to app.splits.org and the old protocol docs, which are no longer the place for protocol contracts. Pass `linkToApp={false}` to hide the app.splits.org links. For the contracts, use [0xSplits/protocol](https://github.com/0xSplits/protocol) instead.

## Documentation

The SplitsKit docs site has shut down, and the Storybook demo is no longer online. For how the contracts work, see the [protocol docs](https://github.com/0xSplits/protocol/blob/main/docs/README.md).
