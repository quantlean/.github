<p align="center">
  <img src="./logo-white.png" width="256px" alt="quantlean">
</p>

**QuantConnect's LEAN engine as an npm package. Strategies in TypeScript. No Docker, no .NET SDK, no Python, no account.**

quantlean is the real LEAN engine, the C# code behind QuantConnect, compiled to WebAssembly and shipped inside a 20 MB npm package. You write the strategy in TypeScript, run a backtest in a minute, and take the same file live against a brokerage written in TypeScript. Everything runs on your machine; nothing asks for a login.

```bash
npm install -g quantlean
quantlean init --language typescript
quantlean create-project "My Project"
quantlean backtest "My Project"
```

Node 20 or newer on Linux, macOS or Windows. MIT licensed.

## Why it exists

- **You wanted to test an idea, not install 50 GB.** A local LEAN setup means Docker, the engine image, a .NET SDK and a Python environment. quantlean is one package: the engine is already inside it, compiled to WebAssembly, and Node is the only thing you need.
- **The open-source engine is behind a paywall.** `lean init` will not create a workspace without a QuantConnect account on a paid organization; cloud commands, data downloads and live trading go through the same API. quantlean has no login to abort.
- **A type system an AI agent cannot talk its way around.** The whole LEAN API is typed: 6.7 MB of signatures and doc comments generated from the engine's own assemblies. A misspelled method dies in the editor, before the engine starts, instead of twenty minutes into a backtest. For a coding agent that turns a feedback loop of minutes into one of seconds.
- **Not a port. The engine.** 768 of LEAN's own regression algorithms replay in the wasm build against their expected statistics; 342 of the 344 Python algorithms ported to TypeScript reproduce the C# reference line by line. The only patches swap blocking threads for a step loop, and all of them are published.
- **lean-cli commands, lean-cli files.** `backtest`, `optimize`, `research`, `report`, `live deploy`, `data import` and the rest, with the same project layout and the same result files, so existing tooling keeps working.
- **Backtest, paper and live from one file.** A brokerage is a TypeScript class with seven methods; the CLI derives its flags from the class, handles testnet, reconnects and reconciles orders. Paper-trade on replayed bars first, then point the same `main.ts` at the venue.

## In this organization

- [**leanjs**](https://github.com/quantlean/quantlean): the package. The engine build and its patches, the CLI, the typings, the regression harness, 27 example projects whose READMEs double as the test suite, and the design documentation.

## Where to start

- `examples/backtest-basic` is the smallest complete project and walks through the everyday commands.
- `examples/paper-replay` runs the live code path on replayed bars with every live command available.
- `examples/live-rest-brokerage-template` is a brokerage for a REST exchange, ready to copy into your workspace.
- `docs/` explains how the engine runs inside Node, how the bridge works and how the parity corpus is checked.

## TypeScript already trades real money

[TheOneTrade](https://theonetrade.github.io), a commercial quant trading company, has been running its strategies in production, on real capital, for more than a year on [backtest-kit](https://www.npmjs.com/package/backtest-kit), an MIT-licensed TypeScript trading runtime where backtest, paper and live execute the same code. quantlean makes the same bet with the LEAN API: one typed language, one file, from the first backtest to the broker. Exchange-listed markets, option chains, futures and forex are quantlean's ground; perpetuals with funding, staked assets and DEX pairs are what backtest-kit was built for.

## License

quantlean is MIT. LEAN is Apache 2.0, © QuantConnect Corporation; the engine bundle in the package is a build of LEAN with the patches listed in the repository. quantlean is an independent project and is not affiliated with QuantConnect.
