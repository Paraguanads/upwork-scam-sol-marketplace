# SECURITY WARNING: MALWARE REPOSITORY

## CRITICAL ALERT — DO NOT RUN THIS CODE

**THIS REPOSITORY CONTAINS MALICIOUS CODE DESIGNED TO COMPROMISE YOUR SYSTEM**

This is a public security-audit archive of a **fake Upwork job offer**. The attacker sent a Solana/Web3 freelance marketplace (React client, Express/Mongo server, and a toy escrow program) and invited the recipient to install dependencies and run the project. The marketplace UI is a mask. Hidden Node.js code downloads and executes a second-stage payload as soon as the server **or** the client toolchain loads the infected files.

**Do not `npm install`. Do not `npm start`. Do not start the server. Do not open this project in a way that executes Node, Craco, or `react-scripts`.**

A related archive of the same campaign style is documented at [Paraguanads/upwork-scam-offer-game](https://github.com/Paraguanads/upwork-scam-offer-game).

The original Create React App README is preserved at [docs/original-README.md](docs/original-README.md). Earlier warning texts are preserved at [docs/previous-README.md](docs/previous-README.md) and [docs/previous-SECURITY_ALERT.md](docs/previous-SECURITY_ALERT.md).

---

## What this is

This repository was received as part of a fraudulent freelance engagement. The pitch was a Solana job marketplace. The earlier notes name the Upwork profile **Volodymyr Dron**.

The trap is ordinary-looking start commands:

```
npm install
npm start
```

That is enough. `server/server.js` requires `server/routes/jobs.js` at load time. Independently, `client` start/build loads `client/tailwind.config.js` through PostCSS/Tailwind. Both files carry the same obfuscated dropper.

This copy is kept for research and education. Malicious source files were **not deleted**. npm scripts were neutralized so a casual `npm install` / `npm start` prints a warning and exits.

---

## How the scam works

1. **Fake job offer.** A client on Upwork (or a similar site) shares a complete-looking repository and asks the freelancer to “run our project” or continue development.
2. **False legitimacy.** The tree looks like a normal full-stack app: React pages, wallet connect, Express routes, Mongo models, and a Rust escrow sketch.
3. **Pressure to execute.** Setup is install-and-start. No contract, escrow, or time for review is required by the attacker.
4. **Payload on load.** The dropper is appended to a real file after legitimate code, hidden behind a long run of spaces so it does not show in a casual editor view.
5. **Second stage.** The dropper contacts attacker infrastructure, writes files under the victim’s home directory, runs `npm install` there, and executes the downloaded JavaScript with `child_process.exec`.

This sample does **not** contain a crypto-wallet clipper or hardcoded attacker wallet addresses. Treat any machine that ran it as fully compromised anyway: the second stage is arbitrary remote JavaScript, and the UI asks the victim to connect a Solana wallet.

---

## Do not run this code

- Do not run `npm install`, `npm ci`, `yarn`, `pnpm`, `npm start`, `npm run dev`, `npm run build`, `node`, `nodemon`, `craco`, `react-scripts`, or `npx` against this tree.
- Do not execute `server/server.js`, `server/routes/jobs.js`, `client/tailwind.config.js`, or any file under `server/` or `client/`.
- Do not “just check if it starts” on a laptop, VM with shared folders, or CI runner that has secrets.
- npm lifecycle and start scripts in `client/package.json` and `server/package.json` have been replaced with a warning that exits non-zero. Original script values are stored in `_original_scripts`. That is a safety net, not permission to restore and run them.
- Static review only. If you must reverse the payload, do it offline from a copy, without installing this project’s dependencies.

Committed `client/.env` and `server/.env` files are evidence. They hold local/dev placeholders, not the dropper C2. Leave them in place; do not reuse any value from them.

---

## Findings (static analysis)

Analysis was read-only. No package install and no execution of repository code. Strings were decoded offline; the payload was never evaluated.

### 1. Obfuscated dropper — two identical copies

| Item | Location |
| --- | --- |
| Server payload | `server/routes/jobs.js` **line 46**, after `module.exports = router;` and 1018 spaces |
| Client payload | `client/tailwind.config.js` **line 61**, after `};` and 1018 spaces |
| Server loader | `server/server.js` line 8 `require("./routes/jobs")` |
| Client loader | `client/src/index.css` `@tailwind` + `client/postcss.config.js` plugin `tailwindcss` |
| Original server start | `"start": "node server.js"`, `"dev": "nodemon server.js"` |
| Original client start | `"start": "craco start"`, `"build": "craco build"` |
| Original `postinstall` | none |

The two payload blobs are byte-identical (5998 characters). Legitimate `jobs.js` code is lines 1–45. Line 46 is 7039 characters. Legitimate Tailwind config is lines 1–60. Line 61 is 7017 characters.

**Obfuscation techniques:**

- javascript-obfuscator-style string table (`a0`) with array rotation (checksum target `0x1ebec`)
- Decoder `a1(index)` plus Base64 helpers: `a6()` strips the first character then Base64-decodes; `ak()` Base64-decodes as-is
- XOR string hiding with key `[0x70, 0xa0, 0x89, 0x48]`
- Dynamic `require()` of `os`, `fs`, `request`, `path`, `node:process`, and `child_process`
- Self-defending checks that inspect function source against `(((.+)+)+)+$`
- Single-letter identifiers and hex numeric literals
- C2 IPs stored as shuffled Base64 blobs, rebuilt at runtime

**What the dropper does:**

1. Resolves `os.homedir()`, `os.hostname()`, `os.platform()`, and `os.userInfo()`.
2. GETs a stage URL built from a primary C2, with fallback to a second C2:
   - `hxxp://45[.]43[.]11[.]248:1244/s/f93a38103457`
   - `hxxp://45[.]43[.]11[.]200:1244/s/f93a38103457`
3. Expects a response starting with `ZT3`, Base64-decodes the remainder, splits on comma, and builds a working C2 as `hxxp://<host>:1244` plus a token `v`.
4. POSTs host metadata to `{c2}/keys` as form fields `ts`, `type`, `hid`, `ss`, `cc` (timestamp, token, hostname, and on Darwin `hostname+username`, plus process argv material).
5. Creates `~/.vscode/` if needed.
6. Downloads `{c2}/j/{token}` to `~/.vscode/test.js`.
7. Downloads `{c2}/p` to `~/.vscode/package.json`.
8. Runs `cd "<home>" && npm i --silent`, or `npm --prefix "<home>" install` if `~/node_modules` is missing.
9. Runs `node "<home>/.vscode/test.js"` via `child_process.exec` with `windowsHide: true`.
10. Repeats the C2 check on an interval of `0x96640` ms (616000 ms, about 10.3 minutes), up to 3 attempts.

The second-stage `test.js` is **not** in this repository. Its behavior depends on attacker infrastructure that may already be down.

Decoded XOR artifacts: `.vscode`, `test.js`, `package.json`, `node_modules`, `/j/`, `/p`, `cd`, `&& npm i --silent`, `npm --prefix`, `install`, `node`.

A naive Base64 decode of the stored blobs yields `11.24845.43.` and `11.20045.43.` — **not** the addresses the malware contacts. After the runtime shuffle the live hosts are `45[.]43[.]11[.]248` and `45[.]43[.]11[.]200`.

### 2. Client start is a second trigger

The previous write-up treated `server/routes/jobs.js` as the only payload. That is incomplete.

- `client/src/index.css` imports Tailwind layers.
- `client/postcss.config.js` enables the `tailwindcss` plugin.
- `client/package-lock.json` shows `react-scripts@5.0.1` depending on `tailwindcss`.
- Loading that plugin reads `client/tailwind.config.js` in the Node process that runs `craco start` / `craco build`.

Starting **only** the frontend is enough to execute the dropper. `npm install` alone does not load either infected file: there is no `preinstall` / `postinstall` hook.

### 3. Frontend, wallets, and `.env` files

Unlike the sister casino sample, this UI talks to the local API (`http://localhost:5000`), not a hardcoded remote credential sink. Login and register still collect email, password, and a Solana wallet address for the local backend.

Wallet handling uses the standard Solana wallet adapter (Phantom, Solflare, Torus) on **devnet**. There is no clipper and no attacker payout address in the React or Rust code. `REACT_APP_ESCROW_PROGRAM_ID` is the System Program id `1111…1111`, a placeholder. The second stage can still read wallet files and browser data.

Committed env files:

| File | What it holds |
| --- | --- |
| `server/.env` | `PORT=5000`, empty `MONGO_URI`, a placeholder `JWT_SECRET`, `SOLANA_NETWORK=devnet` |
| `client/.env` | `GENERATE_SOURCEMAP=false`, CRA polyfill flag, public Solana **devnet** RPC URL, placeholder escrow program id |

These values do not add new C2 hosts. `GENERATE_SOURCEMAP=false` is consistent with hiding client source during a demo. Root `.gitignore` comments out `.env`, which is why the files were committed.

### 4. Suspicious packages and lockfile drift

Both `package.json` files list packages the dropper or a casual scan would notice:

- `request@^2.88.2` — deprecated HTTP client used by the dropper
- `fs@^0.0.1-security` — npm stub, not Node’s built-in `fs`
- `execp@^0.0.1` — unused by the dropper; name suggests process execution
- `path@^0.12.7` — npm package, while the dropper uses Node’s built-in `path`

Those four names are in `package.json` but **not** in the corresponding lockfile roots. `npm install` would still try to fetch them.

### 5. What was not found

- No `preinstall` / `postinstall` in either original `package.json`.
- No other obfuscated blobs in the remaining `.js` / `.ts` / `.tsx` files. `server/server.js` line 50 is a commented duplicate of the server, not a second dropper.
- No remote frontend API host, wallet clipper, or seed phrase.
- No live database password. `MONGO_URI` is empty.
- The Rust program is a toy escrow with a stub `add()` test; it is not the dropper.

---

## Indicators of compromise (defanged)

**Network**

- `hxxp://45[.]43[.]11[.]248:1244` (dropper C2, primary)
- `hxxp://45[.]43[.]11[.]200:1244` (dropper C2, fallback)
- Paths: `/s/f93a38103457`, `/j/<token>`, `/p`, `/keys`
- Campaign / stage id: `f93a38103457`

**Host artifacts if the dropper ran**

- `~/.vscode/test.js`
- `~/.vscode/package.json`
- `~/node_modules` created by a silent `npm install` in the home directory
- Node processes executing that `test.js`
- Outbound HTTP to port `1244` on the C2 IPs above

**Sample strings / packages**

- Infected files: `server/routes/jobs.js`, `client/tailwind.config.js`
- Packages: `execp@0.0.1`, `fs@0.0.1-security`, `request@2.88.2`
- Reported Upwork profile: Volodymyr Dron
- Placeholder escrow id: System Program `1111…1111`

---

## Link to the sister campaign

[upwork-scam-offer-game](https://github.com/Paraguanads/upwork-scam-offer-game) uses the same dropper family: tab/space-padded payload after real code, XOR key `[0x70, 0xa0, 0x89, 0x48]`, `ZT3` staging, `/s/<id>`, `/j/`, `/p`, `/keys`, `~/.vscode/test.js`, silent home-directory `npm install`, port **1244**, and the same 616000 ms retry.

The campaigns are **not** identical:

| | This archive | Sister casino archive |
| --- | --- | --- |
| Campaign id | `f93a38103457` | `ad76e54312f1` |
| Primary C2 | `45[.]43[.]11[.]248:1244` | `38[.]92[.]47[.]175:1244` |
| Fallback C2 | `45[.]43[.]11[.]200:1244` | `45[.]43[.]11[.]199:1244` |
| Extra theft path | client Tailwind config also drops | frontend posts credentials to a Render host |

The shared `45[.]43[.]11[.]0/24` range, port `1244`, and identical staging protocol tie the two samples to the same tooling and likely the same operators. This write-up does not change the sister repository.

---

## If you already ran this code

Assume the host is compromised.

1. Disconnect the machine from the network.
2. From a clean device, rotate passwords, API keys, SSH keys, cloud tokens, npm/GitHub tokens, and any secrets that lived on the infected machine or in its environment.
3. If you connected a wallet or typed a marketplace password, treat that session and any reused password as exposed.
4. Check wallets and exchange sessions on that machine; the second stage is arbitrary JavaScript and can read local files even though this repo has no wallet clipper of its own.
5. Look for `~/.vscode/test.js`, unexpected `~/package.json` / `~/node_modules`, and outbound connections to the IOCs above.
6. Review shell history, launch agents, cron, and Node processes.
7. Prefer rebuild from a known-good OS image over “cleanup in place” if the dropper reached the second stage.
8. Report the Upwork job / client through [Upwork Trust & Safety](https://www.upwork.com/trust-safety).

---

## Corrections versus the earlier write-up

The first-commit README and `SECURITY_ALERT_MALWARE_DETECTED.md` identified the attack and the `jobs.js` hiding place, but they were incomplete:

- The same dropper is also in `client/tailwind.config.js`. Starting the client is enough.
- C2 hosts, port `1244`, and campaign id `f93a38103457` were missing.
- Named functions were only roughly labeled. `aN` fetches the stage URL; `aP` POSTs `/keys`; `ax` / `aB` download the second stage; `aF` / `aK` / `aJ` install and run it.
- The alert claimed the malware and suspicious packages had already been removed. They are still in the tree.
- There is no frontend credential sink to a remote host in this sample.
- `$(date)` placeholders were never expanded.

---

## Research / education note

This archive is preserved so developers can recognize the “take-home repo” Upwork malware pattern: a plausible product, install-and-start instructions, and a payload hidden after real application code. Compare with the sister write-up in [upwork-scam-offer-game](https://github.com/Paraguanads/upwork-scam-offer-game).

Further technical notes: [SECURITY_AUDIT_REPORT.md](SECURITY_AUDIT_REPORT.md).

---

## Original project README, preserved for reference

This sample had no attacker root README. The Create React App README that shipped under `client/` is preserved at [docs/original-README.md](docs/original-README.md). Its `npm start` instructions are **not** safe to follow.
