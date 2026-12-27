# Genesis Solomon (`cy53rg`)

**AI Developer Tooling, Web3 Verification & Full-Stack Engineer** | Builder at [**MeshFrontLab**](https://github.com/MeshFrontLab)

I build zero-dependency developer CLIs, Model Context Protocol (MCP) servers, supply-chain security linters, and Solidity verification infrastructure for AI agents and Web3 applications.

---

### Shipped Open-Source Tooling (`MeshFrontLab`)

| Project | What It Does | Key Engineering Details |
| --- | --- | --- |
| [**Celo Preflight**](https://github.com/MeshFrontLab/celo-preflight) | Pre-registration security verifier, MCP counterparty guard, x402 middleware, and on-chain attestation registry on Celo Mainnet | Sourcify `exact_match` Solidity contract (`0xBa5eA9218D11BA02Ea2Df7d1eD70e991843c252C`), pure-JS Keccak-256, zero runtime deps, 11 passing EVM & MCP tests, 15+ live mainnet attestations |
| [**prompt-lint**](https://github.com/MeshFrontLab/prompt-lint) | Static linter for `SKILL.md`, `CLAUDE.md`, `AGENTS.md`, and prompt files | Catches leaked secrets, broken `{{variables}}`, dead links, and context bloat in CI |
| [**secret-sweep**](https://github.com/MeshFrontLab/secret-sweep) | Pre-commit and CI scanner for leaked API keys, tokens, and credentials | Zero-dependency Node.js CLI with `--staged` git hook support |
| [**envguard**](https://github.com/MeshFrontLab/envguard) | Environment parity and type validator for `.env` vs `.env.example` | Prevents missing config variables, type drift, and accidental secret commits |
| [**mapin**](https://github.com/MeshFrontLab/mapin) | Repo-native project map and task system for human devs and coding agents | Outline, constellation, board, timeline, and budget views with agent XP tracking |

---

### Core Stack
- **Languages:** TypeScript, JavaScript (Node.js >= 20 ESM), Solidity (`solc 0.8.x`), Python, SQL, C/Rust fundamentals
- **AI & Agent Tooling:** MCP (2024-11-05 JSON-RPC stdio), `SKILL.md` / `AGENTS.md` workflows, x402 payment guards, CI quality gates
- **Web3 & Security:** EVM internals, ABI encoding/decoding, ERC-8004 identity & attestation patterns, Self Agent ID (SAID), Celo Mainnet, Sourcify verification, `@ethereumjs/vm`, `viem`

---

### Links
- **GitHub Org:** [github.com/MeshFrontLab](https://github.com/MeshFrontLab)
- **Live Explorer:** [meshfrontlab.github.io/celo-preflight](https://meshfrontlab.github.io/celo-preflight/)
- **X:** [@O_optiq](https://x.com/O_optiq)
- **Web:** [meshfrontlab.com](https://meshfrontlab.com)
