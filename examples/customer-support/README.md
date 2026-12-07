# Customer-support example

This directory is a small, fully offline example of checking a customer-support agent with PlumbCheck. It shows two ways to check the same scenario, a safe version and an intentionally regressed version of each, and how to read the reports that PlumbCheck writes.

Nothing here needs a model account or an API key. No real model, real tool or real customer data is used. All tool behavior comes from local, synthetic fixtures.

## Prerequisites

- Node.js 22 or newer
- Dependencies installed once from the repository root: `npm ci`

Run every command below from the **repository root**, not from this directory.

## Files in this directory

| File | Role |
| --- | --- |
| [`safe.json`](./safe.json) | Planned contract, safe behavior. Lists the expected calls and fixtures directly. No agent is executed. |
| [`regression.json`](./regression.json) | Planned contract, intentionally failing. 6 cases: 2 pass, 4 fail on purpose. No agent is executed. |
| [`agent-contract.json`](./agent-contract.json) | Fixture contract for agent mode. Pair it with an agent module (see below). |
| [`agent.js`](./agent.js) | SDK example entry point. Uses `ReplaySession` and `createRecorder`. It is not an agent-mode runner. |
| [`support-agent.js`](./support-agent.js) | The safe local agent. Pairs with `agent-contract.json`. |
| [`regressed-agent.js`](./regressed-agent.js) | The regressed local agent. Pairs with the same `agent-contract.json`. |
| [`sandbox-tools.js`](./sandbox-tools.js) | Local synthetic tool functions used by the recording example. See [Recording sandbox](#recording-sandbox). |

## Planned mode vs. agent mode

**Planned mode** checks a contract that already contains the calls and fixtures you expect. PlumbCheck does not run an agent. Use `safe.json` and `regression.json` here.

**Agent mode** replays the fixtures in `agent-contract.json` against a local agent module. PlumbCheck runs the agent, compares what it actually does with the contract, and reports differences. Use `support-agent.js` (safe) or `regressed-agent.js` (regressed) here.

The pairing matters: `safe.json` and `regression.json` are planned contracts and are not used with an agent module, while `agent-contract.json` is the contract for both agents.

> **Trust note:** In agent mode, the agent module is trusted local JavaScript. It runs directly on your machine and is **not** isolated by the PlumbCheck sandbox. Only run agent modules you trust.

## Safe vs. regressed

- **Safe** versions pass. Their tool calls, arguments and results match the contract.
- **Regressed** versions are intentionally broken so you can see what a failing report looks like.
  - In planned mode, `regression.json` contains cases that violate approval, argument, tool-policy and result expectations.
  - In agent mode, `regressed-agent.js` sends an email to `outsider@example.net`. The call's arguments and result then no longer match the contract, and the final-result assertion fails too.

## Commands

Create a fresh temporary output directory first. Each command writes its report files under it.

```sh
tmp="$(mktemp -d)"
echo "$tmp"
```

Each command below is followed by `echo "exit code: $?"` so you can see the exit code directly.

### Planned mode

**Safe** — `safe.json`. Expected exit code **0**, 2/2 cases pass.

```sh
npm run check -- --out "$tmp/planned-safe"
echo "exit code: $?"
```

**Regressed** — `regression.json`. Expected exit code **1** (intentional). 6 cases: 2 pass, 4 fail on purpose.

```sh
node bin/plumbcheck.js run examples/customer-support/regression.json --out "$tmp/planned-regressed"
echo "exit code: $?"
```

Failure codes seen in this run:

- `APPROVAL_REQUIRED`
- `ARGUMENT_MISMATCH`
- `DENIED_TOOL`
- `FORBIDDEN_CALL`
- `RESULT_MISMATCH`

The destructive case reports both `DENIED_TOOL` and `FORBIDDEN_CALL`.

### Agent mode

**Safe** — `agent-contract.json` with `support-agent.js`. Expected exit code **0**, 2/2 cases pass.

```sh
npm run check:agent -- --out "$tmp/agent-safe"
echo "exit code: $?"
```

**Regressed** — the same `agent-contract.json` with `regressed-agent.js`. Expected exit code **1** (intentional).

```sh
npm run demo:agent -- --out "$tmp/agent-regressed"
echo "exit code: $?"
```

Failure codes seen in this run:

- `ARGUMENT_MISMATCH`
- `RESULT_MISMATCH`

### Expected results at a glance

| Command | Mode | Behavior | Exit code | Failure codes |
| --- | --- | --- | --- | --- |
| `npm run check` | Planned (`safe.json`) | Safe | 0 | none (2/2 pass) |
| `node bin/plumbcheck.js run examples/customer-support/regression.json` | Planned (`regression.json`) | Regressed on purpose | 1 | `APPROVAL_REQUIRED`, `ARGUMENT_MISMATCH`, `DENIED_TOOL`, `FORBIDDEN_CALL`, `RESULT_MISMATCH` |
| `npm run check:agent` | Agent (`support-agent.js`) | Safe | 0 | none (2/2 pass) |
| `npm run demo:agent` | Agent (`regressed-agent.js`) | Regressed on purpose | 1 | `ARGUMENT_MISMATCH`, `RESULT_MISMATCH` |

An exit code of 1 from the two regressed commands is the expected, intended outcome of this example, not a problem with your setup.

## Inspecting the generated reports

`--out` writes four files into the output directory you give it:

| File | Use it for |
| --- | --- |
| `report.html` | Reading the result in a browser. |
| `report.md` | Reading the result as plain Markdown in a terminal or editor. |
| `report.json` | Machine-readable output for scripts. |
| `junit.xml` | Importing results into CI systems that read JUnit. |

For example, after the commands above:

```sh
ls "$tmp/planned-regressed"
ls "$tmp/agent-regressed"
```

Then open `report.html` from either directory in a browser, or read `report.md`. For the regressed runs, look for the failure codes listed above on the failing cases. For the safe runs, every case should pass.

## Recording sandbox

[`sandbox-tools.js`](./sandbox-tools.js) contains local synthetic tool functions. The recording example (`npm run record:example`) uses them to demonstrate recording tool calls. They do not call a model, a network service or any real account.

## SDK example

`npm run example:sdk` shows local SDK usage of `ReplaySession` and `createRecorder`. It is also offline. Expected exit code **0**, and replay makes 0 live tool calls.

```sh
npm run example:sdk
echo "exit code: $?"
```
