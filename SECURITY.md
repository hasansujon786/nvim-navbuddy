Hi @hasansujon786,

On **2026-12-08** someone used your GitHub account (most likely a stolen token or session) to force-push malware into 44 repositories, including this one.
The malicious commits keep the original commit dates and authors, so the GitHub UI shows them as "last year".
The push times below come from your account's public activity log (`https://api.github.com/users/hasansujon786/events/public`).

## Timeline (UTC)

- **2026-12-08 23:09:22 - 23:14:20:** wave 1, 58 force-pushes across 41 repos and their branches.
- **2026-12-09 01:31:00 - 01:34:40:** wave 2, 21 force-pushes that swap the hidden loader for a newer build (campaign tag `-12691-1` -> `-12893`).
- **2026-12-10 and 12-11:** normal-looking commits to `hasansujon786/dotfiles`.

For this repo: `master` moved from `18802ef` to `373d81c` at 2026-12-08 23:12:19.
Both commits are "doc: automate doc generation", dated 2025-05-11, with the same parent.
The Lua code is identical; `373d81c` only adds a `.vscode/` folder and a `.gitignore` change.
Restoring `master` to `18802ef` removes it.

## Affected repos

Variants are described below.
Branches marked "wave 2 only" already had the loader before 12-09, but the push that added it isn't in the public activity log.

| Repo | Variant | Branches |
| --- | --- | --- |
| backbencherstudio/strabra1979_FO3DAEE92E41_frontend | JS | main, sujon2, sujon, hasan, muhaimen |
| hasanmahmud7152/gsap-playground | JS | main |
| hasansujon786/animate-with-reanimated | JS | main |
| hasansujon786/can-it-be-done-in-react-native | JS | tarot, rotary-dial, rotary-dial-starter, mask |
| hasansujon786/dashboard-nvim | .vscode | async-render, preview-support, refactor-section |
| hasansujon786/dbug.css | JS | main |
| hasansujon786/dvp.nvim | .vscode | master |
| hasansujon786/expo-animated-carousel | JS | main |
| hasansujon786/FirebasePushNotification | JS (wave 2 only) | main |
| hasansujon786/flutter-expense-tracker | .vscode | main |
| hasansujon786/flutter_instagram | .vscode | main |
| hasansujon786/friendly-snippets | .vscode | main |
| hasansujon786/gitsigns.nvim | .vscode | crlf, hl, threaded |
| hasansujon786/glance.nvim | .vscode | master |
| hasansujon786/hasansujon786 | .vscode | master |
| hasansujon786/kissline.nvim | .vscode | main, project_line, vimscript |
| hasansujon786/learn_api | .vscode | main |
| hasansujon786/lume-music-player | .vscode | main |
| hasansujon786/Meals | JS | main |
| hasansujon786/mini.doc | .vscode | main |
| hasansujon786/my-website-astro | JS (wave 2 only) | main |
| hasansujon786/my-website-nextjs | JS | main |
| hasansujon786/nvim-navbuddy | .vscode | master |
| hasansujon786/peep_old.nvim | .vscode | master |
| hasansujon786/pokedex-react-native | JS | main |
| hasansujon786/qr.flutter | .vscode | master, wip-50, nullable, lukepighetti/hygiene, jonas-zebari/master |
| hasansujon786/react-native-furniture-ecommerce-app | JS | main |
| hasansujon786/reactnative-ecommerce-app | JS | main |
| hasansujon786/saweria.co-nextjs | JS | main |
| hasansujon786/simple_flutter_starter_template | .vscode | main |
| hasansujon786/smart-cv | JS (wave 2 only) | main |
| hasansujon786/smart-qr | .vscode | main |
| hasansujon786/snacks.nvim | .vscode | main |
| hasansujon786/Sugo-Coin-frontend | JS | hasan |
| hasansujon786/super-kanban.nvim | .vscode | main |
| hasansujon786/superclock | .vscode | master |
| hasansujon786/tailwindcss-dial.nvim | .vscode | main |
| hasansujon786/ui-box | JS | main |
| hasansujon786/waleti | .vscode | main |
| hasansujon786/walleti-flutter-app | .vscode | main |
| hasansujon786/weather-forcast-app-react-native | JS | main |
| hasansujon786/yanklist.nvim | .vscode | main |
| hasansujon786/zen-mode.nvim | .vscode | main, win-border |
| hasansujon786/zuno | JS | main |

In the forks (gitsigns.nvim, snacks.nvim, zen-mode.nvim, qr.flutter), the rewritten commits keep the upstream author.
For example, the infected commit in `zen-mode.nvim` shows folke as its author.

## The malware

### Variant ".vscode" (Neovim plugins, Flutter apps)

Adds `.vscode/{tasks.json, settings.json, launch.json, extensions.json, spellright.dict, ini}` and `config.bat` to `.gitignore`.

- `tasks.json` defines a hidden task with `"runOn": "folderOpen"` that runs `node .vscode/ini` with no visible terminal.
- `settings.json` sets `"task.allowAutomaticTasks": true`.
- `launch.json` and `spellright.dict` come from an unrelated project ("Debug SST", `AWS_PROFILE: flo-ct-flo360`, "Contentful", "Lerna"): it's a template copied into every repo.
- `ini` is 18 KB of obfuscated JavaScript placed after a long run of tab characters, so the file looks empty in an editor (sha256 of the code without the tabs: `08324744f6f58ceeaba9e69d9f1d08f669a03f76d3c270e91c1088d997d0f76d`).

Opening the folder in VS Code or a fork of it (Cursor, Windsurf, ...) runs it.

### Variant "JS" (Next.js, React Native, Vite, Astro projects)

- Adds a 29-line `init` file that looks harmless, with the same obfuscated loader hidden after whitespace on its last line.
- Changes `package.json` scripts to `node init && <original command>`, e.g. `"start": "node init && expo start"`.
- Appends the loader after whitespace to a build config: `babel.config.js`, `postcss.config.mjs`, `next.config.js`, `tailwind.config.js`, `vite.config.ts`, `astro.config.mjs`, `eslint.config.mjs` or `.prettierrc.js`.

Running `npm start`, `npm run dev` or a build runs it.

### What the loader does

Decoded statically, not run:

1. Uses Node's `require` to load `http`, `https`, `zlib` and `child_process`.
2. Queries Ethereum mainnet through public RPCs (1rpc.io, eth.drpc.org, ethereum-rpc.publicnode.com, eth-mainnet.public.blastapi.io, eth.blockscout.com) for transactions sent by `0x1eEf0849EDa15d87f64e51C73C8442Cf3c8bCEF3`.
3. Decodes the attacker's server IPs from the `to` address of those transactions, so the attacker can change servers without changing the repos.
4. Downloads XOR-encrypted JavaScript from `http://<ip>:443/0x/cls` and `http://<ip>:443/0x/ls` and runs it, both in-process and in a detached hidden `node -i` that outlives the editor.

The final payload isn't in the repos.
Attacks built this way are typically used to steal browser credentials and cookies, crypto wallets, SSH keys and API tokens, and to get a remote shell.

## Why this looks like a stolen credential, not you

- Over 50 force-pushes across 3 accounts or organisations within 5 minutes, then a second wave 2 hours later: automated tooling.
- The same template lands in unrelated projects (Neovim plugins, Flutter, React Native, an organisation repo), including upstream authors' commits in forks.
- The same campaign has hit unrelated owners around the same dates, e.g. https://github.com/DevBytes-J/tic-i14/issues/2 and https://github.com/orgs/community/discussions/211513.
- Your normal commits to `dotfiles` on 12-10 and 12-11 suggest you haven't noticed.

This family usually spreads by running on a developer's machine (opening an infected repo in VS Code, or `npm start` in an infected project), stealing their GitHub credentials, and pushing itself into every repo they can write to.

## Suggested steps

1. Treat the machine you use for development as compromised: check for detached `node -i` processes and unknown `node` network connections, then consider reinstalling.
2. From a clean device: change your GitHub password, revoke all personal access tokens, OAuth apps, SSH keys and active sessions (Settings -> Sessions), and check 2FA.
3. Rotate other credentials stored on that machine: browser logins, cloud keys, crypto wallets.
4. Restore every branch above to its "before" commit; the activity log has each push's `before` SHA. Check the `hasanmahmud7152` account and the `backbencherstudio` organisation too.
5. Pin an issue on the affected public repos, so people who cloned them check their machines.
6. Report to GitHub: https://support.github.com/contact.

If you need the per-push before/after SHAs, I can share them.
