# A 3-Layer Preflight Workflow for Teams Shipping With AI Coding Agents

Coding agents (`Claude Code`, `Cursor`, `Codex`) have made writing code cheap. What got more expensive is catching the quiet failures agents introduce before code hits `main` or touches live infrastructure.

In practice, teams running agent-assisted workflows hit the same four failure modes repeatedly:

1. **Prompt and skill drift:** `SKILL.md`, `CLAUDE.md`, and `AGENTS.md` files accumulate pasted API keys, broken `{{variables}}`, dead links, and bloated instructions that silently degrade agent output.
2. **Environment and secret leaks:** An agent edits `.env`, hardcodes a test token, or adds a new required env var without updating `.env.example`.
3. **Context fragmentation between humans and agents:** Tasks live in five disconnected places, so every new agent session re-discovers repo state from scratch.
4. **Unverified runtime counterparties:** When autonomous agents call external MCP servers or settle x402 payments on-chain, there is no check that the counterparty's manifest or endpoint is still what was audited.

At **MeshFrontLab**, I built a zero-dependency, 3-layer preflight workflow to catch these failures deterministically in under 60 seconds.

---

## Layer 1: Repo-Native Context (`mapin`)

Before an agent writes a line of code, both human engineers and coding agents need a single source of truth for active tasks, priorities, and dependencies inside the repo itself.

```bash
npx --allow-git=all github:MeshFrontLab/mapin init
mapin open
```

Keeping the project map version-controlled alongside code removes the copy-paste tax between issue context and local execution.

---

## Layer 2: Pre-Commit & CI Hygiene (`prompt-lint`, `secret-sweep`, `envguard`)

Every pull request opened by a human or coding agent should pass three fast, zero-dependency static gates:

```bash
# 1. Audit SKILL.md, CLAUDE.md, AGENTS.md, and prompt templates
npx --allow-git=all github:MeshFrontLab/prompt-lint .

# 2. Block leaked keys, tokens, and credentials on staged files
npx --allow-git=all github:MeshFrontLab/secret-sweep --staged

# 3. Verify .env matches .env.example (missing vars, type drift, leaks)
npx --allow-git=all github:MeshFrontLab/envguard
```

Why zero runtime dependencies? A security and CI gate that pulls hundreds of transitive npm packages expands the exact supply-chain attack surface it is supposed to reduce.

---

## Layer 3: Live Runtime Verification (`celo-preflight`)

Static checks stop bad commits, but autonomous agents also interact with external endpoints at runtime.

When I scanned live ERC-8004 agent registrations on Celo Mainnet, I immediately caught real production defects in the wild:
- Literal `YOUR_USER/YOUR_REPO` placeholder URLs minted on-chain
- Comma-joined multi-domain hostnames breaking standard HTTP and MCP clients
- Unlinked `agentId: null` registration manifests
- Gzip-compressed inline `data:` URIs crashing naive JSON parsers

**Celo Preflight** (`@meshfront/celo-preflight`) closes the loop with both build-time CI checks and a live runtime MCP/x402 guard backed by a Sourcify-verified smart contract (`CeloPreflightRegistry.sol`):

```bash
# Inspect live Celo Mainnet ERC-8004 agents
npx github:MeshFrontLab/celo-preflight scan 0 10

# Audit a local agent repository
npx github:MeshFrontLab/celo-preflight audit .

# Run as a native MCP stdio server for Claude Code / Cursor / Codex
npx github:MeshFrontLab/celo-preflight mcp
```

Before an agent settles an x402 payment or delegates an MCP tool call, `verifyCounterparty()` checks live on-chain `ownerOf()` and `tokenURI()` against the audited `uriHash`. If a counterparty silently mutates its endpoint after an audit, verification fails immediately with `REASON_URI_DRIFT`.

---

## Try It Live
- **58-Second Product Demo & Live Explorer:** https://meshfrontlab.github.io/celo-preflight/#demo
- **Celo Preflight Repo:** https://github.com/MeshFrontLab/celo-preflight
- **Full MeshFrontLab Tooling Suite:** https://github.com/MeshFrontLab
