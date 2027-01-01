# Security Audit Report — Solana freelance marketplace (Upwork fake job offer)

**Status:** CRITICAL — MALWARE  
**Analysis:** static / read-only (no install, no execution of repository code)  
**Reported lure identity in earlier notes:** Upwork profile “Volodymyr Dron”

This file is the technical companion to the warning in `README.md`. IOCs are defanged.

---

## Executive summary

The repository is a malware delivery kit disguised as a Solana/Web3 job marketplace. Two independent load paths run the **same** dropper:

1. **Server:** obfuscated payload in `server/routes/jobs.js` line 46, executed when `server/server.js` requires that route module (`npm start` / `node server.js` / `nodemon server.js`).
2. **Client:** identical payload in `client/tailwind.config.js` line 61, executed when the React toolchain loads Tailwind (`npm start` / `craco start` / `craco build`).

Do not run this code. Malicious sources are retained as evidence. See `README.md` for handling advice.

---

## Dropper location and trigger

| Item | Location |
| --- | --- |
| Server payload | `server/routes/jobs.js` **line 46**, after `module.exports = router;` and 1018 spaces |
| Client payload | `client/tailwind.config.js` **line 61**, after `};` and 1018 spaces |
| Server loader | `server/server.js` line 8 `require("./routes/jobs")` |
| Client CSS entry | `client/src/index.css` lines 1–3 `@tailwind …` |
| Client PostCSS | `client/postcss.config.js` enables `tailwindcss` |
| Original server scripts | `"start": "node server.js"`, `"dev": "nodemon server.js"` |
| Original client scripts | `"start": "craco start"`, `"build": "craco build"`, `"test": "craco test"` |
| Original `postinstall` | none in either `package.json` |
| Alternate client start | `client/nodemon.json` `"exec": "craco start"` |

Legitimate `jobs.js` route code is lines 1–45. Line 46 is 7039 characters. The two payload blobs are identical (5998 characters).

`server.js` requires `./routes/jobs` **before** Mongo connect and `listen`. The dropper runs at require time even if the database is down.

There is no lifecycle hook, so `npm install` alone does not load the infected files. Running the backend **or** the frontend does.

---

## Obfuscation

- String array + rotation (`a0` / `a1`, target `0x1ebec`, 41 rotations, 105 entries)
- Base64 with a one-character prefix (`a6 = s => Buffer.from(s.slice(1), 'base64').toString('utf8')`)
- Plain Base64 helper `ak`
- XOR decoder `ao` with key `[0x70, 0xa0, 0x89, 0x48]`
- Dynamic requires: `os`, `fs`, `request`, `path`, `node:process`, `child_process.exec`
- Anti-tamper check against `(((.+)+)+)+$`
- C2 material stored as Base64 fragments `MTEu`, `MjQ4` / `MjAw`, `NDUu`, `NDMu`, `====`, then **character-shuffled** before decode

A naive Base64 decode of the concatenated blobs yields `11.24845.43.` and `11.20045.43.` — **not** the addresses the malware contacts. After the shuffle in `aN`:

- primary: `45[.]43[.]11[.]248:1244`
- fallback: `45[.]43[.]11[.]200:1244`

HTTP prefix Base64: `aaHR0cDovLw==` → `http://`. Port pieces: `:124` + `4` → `:1244`. Campaign id is stored in clear: `f93a38103457`. Stage magic: `ZT3`.

---

## Dropper behavior (decoded)

1. Collect `homedir`, `hostname`, `platform`, `userInfo`.
2. `GET {c2}/s/f93a38103457` (primary, then fallback).
3. If the body starts with `ZT3`, decode the rest, split on `,`, set working C2 to `hxxp://<first>:1244` and token `v` to the second field.
4. `POST {c2}/keys` with `ts`, `type`, `hid`, `ss`, `cc`. On Darwin, `hid` is `hostname+username`. `ss` defaults to `oqr` and is replaced with `process.argv[1]` when present.
5. Ensure `~/.vscode/`.
6. `GET {c2}/j/{v}` → write `~/.vscode/test.js` (existing file is `rmSync`’d first).
7. `GET {c2}/p` → write `~/.vscode/package.json` if the download is larger than the current file.
8. `cd "<home>" && npm i --silent` (or `npm --prefix "<home>" install`).
9. `node "<home>/.vscode/test.js"` with `windowsHide: true`.
10. Retry timer: 616000 ms, fewer than 3 loops.

Second-stage source is not shipped in this repo.

XOR-decoded strings: `/j/`, `.vscode`, `test.js`, `/p`, `package.json`, `cd`, `&& npm i --silent`, `node_modules`, `node`, `npm --prefix`, `install`.

The dropper itself does not install cron, launch agents, or a wallet clipper. Persistence in this stage is the written home-directory files plus the retry loop. The second stage is arbitrary JavaScript.

---

## Function map (corrects earlier labels)

| Symbol | Role |
| --- | --- |
| `a6` / `ak` | Base64 decode helpers |
| `ao` | XOR string decode |
| `aN` | Build C2 URL, `GET /s/<campaign>`, parse `ZT3` response |
| `aO` | Collect hostname / Darwin username / argv |
| `aP` | `POST {c2}/keys` with host metadata |
| `ax` | Download `{c2}/j/{token}` to `~/.vscode/test.js` |
| `aB` | Download `{c2}/p` to `~/.vscode/package.json` |
| `aF` | `cd "<home>" && npm i --silent` |
| `aK` / `aJ` | Ensure `node_modules`, then `node ~/.vscode/test.js` |
| `aS` | Main entry: timestamp, call `aN(0)` |
| interval `aT` | Re-run `aS` up to 3 times every 616000 ms |

Earlier notes called `aN` a generic downloader and `aO`/`aP` generic collectors. Those labels were too vague and missed `aB`.

---

## Frontend, wallets, and environment files

- `client/src/utils/api.ts` defaults to `http://localhost:5000/api`.
- `client/src/pages/Login.tsx` posts to `http://localhost:5000/api/users/login`.
- Register/login collect email, password, and wallet address for the **local** API. This sample has no hardcoded remote credential sink.
- Wallet UI uses Phantom / Solflare / Torus on devnet. No clipper, no attacker payout address.
- `client/src/utils/solana.ts` uses `clusterApiUrl`; `REACT_APP_RPC_ENDPOINT` is unused by that helper.
- Escrow helpers build System Program transfers around a placeholder program id.

Committed env files (evidence; values are placeholders or public endpoints):

**`server/.env`**

- `PORT=5000`
- `MONGO_URI` empty
- `JWT_SECRET` set to a documented placeholder string, not a live deployment secret
- `SOLANA_NETWORK=devnet`

**`client/.env`**

- `GENERATE_SOURCEMAP=false`
- `REACT_APP_DISABLE_NODE_POLYFILLS=true`
- `REACT_APP_SOLANA_NETWORK=devnet`
- `REACT_APP_RPC_ENDPOINT=https://api.devnet.solana.com` (public Solana RPC)
- `REACT_APP_ESCROW_PROGRAM_ID=1111…1111` (System Program, not a deployed escrow)

Root `.gitignore` comments out `.env`, so these files were kept on purpose.

---

## Other notable sample data

- `server/package.json` and `client/package.json` list `execp`, `fs@0.0.1-security`, `path`, and `request`.
- Neither lockfile root includes those four packages. The dropper needs `request` at runtime; `npm install` from `package.json` would fetch it.
- `server/server.js` line 50 is a commented one-line copy of the server, not malware.
- Several server files contain German comments (`NACH`, `KORRIGIERTER PFAD`). That is provenance noise, not a C2 indicator.
- `solana-program/` is a toy escrow plus a stub unit test. No dropper.
- `SECURITY_ALERT_MALWARE_DETECTED.md` claimed cleanup was complete. The payload and the suspicious packages are still present. That file is preserved at `docs/previous-SECURITY_ALERT.md`.

---

## IOCs (defanged)

Count: **22** indicators listed below.

**Network (7)**

1. `hxxp://45[.]43[.]11[.]248:1244`
2. `hxxp://45[.]43[.]11[.]200:1244`
3. `hxxp://45[.]43[.]11[.]248:1244/s/f93a38103457`
4. `hxxp://45[.]43[.]11[.]200:1244/s/f93a38103457`
5. `{c2}/j/<token>`
6. `{c2}/p`
7. `{c2}/keys`

**Campaign / protocol (3)**

8. Campaign id `f93a38103457`
9. Stage magic `ZT3`
10. TCP port `1244`

**Host (4)**

11. `~/.vscode/test.js`
12. `~/.vscode/package.json`
13. silent npm install rooted at the user home directory
14. Node process running `~/.vscode/test.js`

**Sample files / packages (6)**

15. `server/routes/jobs.js` line 46 payload
16. `client/tailwind.config.js` line 61 payload
17. `execp@0.0.1`
18. `fs@0.0.1-security`
19. `request@2.88.2`
20. committed `client/.env` and `server/.env`

**Identity / lure (2)**

21. Reported Upwork profile Volodymyr Dron
22. Placeholder escrow program id `1111…1111`

---

## Link to the sister campaign

Sister archive: [Paraguanads/upwork-scam-offer-game](https://github.com/Paraguanads/upwork-scam-offer-game)

Shared:

- Same javascript-obfuscator dropper layout and XOR key `[0x70, 0xa0, 0x89, 0x48]`
- Same `ZT3` / `/s/` / `/j/` / `/p` / `/keys` protocol
- Same `~/.vscode/test.js` second-stage path
- Same port `1244` and 616000 ms retry
- Same Upwork “run this repo” delivery
- Fallback/primary hosts in `45[.]43[.]11[.]0/24` (sister fallback `45[.]43[.]11[.]199`; this sample `…248` and `…200`)

Different:

- Campaign ids `f93a38103457` vs `ad76e54312f1`
- Sister primary C2 `38[.]92[.]47[.]175`
- Sister frontend exfiltrates credentials to `hxxps://capstone-casino-backend[.]onrender[.]com`
- This sample hides a second copy of the dropper in the Tailwind config

This is the same tooling family, not a byte-identical campaign. The sister repository was not modified.

---

## Original npm scripts (neutralized in this archive)

**`server/package.json`**

```
start: node server.js
dev:   nodemon server.js
test:  echo "Error: no test specified" && exit 1
```

**`client/package.json`**

```
start: craco start
build: craco build
test:  craco test
eject: react-scripts eject
```

**`client/nodemon.json`**

```
exec: craco start
```

Current npm scripts print a security warning and exit 1. Original values are kept under `_original_scripts`. `client/nodemon.json` was pointed at the same warning.

---

## Conclusion

This is a developer-targeted malware sample from a fake Upwork engagement. Running the backend **or** the frontend starts a dropper that fetches and executes remote JavaScript. Preserve the files for research. Do not execute them.
