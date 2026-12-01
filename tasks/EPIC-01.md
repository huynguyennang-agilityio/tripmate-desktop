# tripmate-desktop -- EPIC-01 Tasks: Authentication and User Profiles

**Document type:** Task file\
**Epic:** EPIC-01, Phase 1\
**Repository:** `tripmate-desktop`\
**Machine:** Windows\
**Spec:** [EPIC-01 spec](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/specs/epic-01/spec.md)\
**Status:** Proposed\
**Version:** 1.0

The tasks of EPIC-01 in this repository, in the order they start. Each task holds everything its Trello card will say ([development-flow.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/development-flow.md), section 1). The behaviour, the design, the order of the cards across repositories, and the checkpoints are in the spec, section 6.

Test case levels are the letters of [test-strategy.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/test-strategy.md), section 2. A case of level M has no automated test; it is shown once by hand and listed under Manual checks.

| Task | Title | Size | Risk | Depends on | Wave |
|------|-------|------|------|------------|------|
| [D1](#d1) | AUTH-02 Refresh token command (Desktop) | S | High | W3b; the DESK-01 shell | 10 |
| [D2](#d2) | AUTH-02 Stay signed in after restart (Desktop) | S | High | W9 | 12 |

## D1

**D1 AUTH-02 Refresh token command (Desktop)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-desktop` |
| Machine | Windows |
| Size | S |
| Risk | High: it keeps the refresh token |
| Depends on | W3b; the DESK-01 shell |
| Requirements | AUTH-02 |
| Spec sections | 2.3, 3, 4.4, 6.5, 7.5; [security.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/security.md), section 2.1 |
| Design | [Desktop prototype](https://claude.ai/artifact/UHEF5bSEzMDa4k2z62cRRJ) |
| Wave | 10 |

**Scope**

- One narrow Rust command that stores, reads, and deletes the refresh token in the operating system's store: the Keychain on macOS, Windows Credential Manager on Windows, and Secret Service (GNOME Keyring or KWallet) on Linux ([security.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/security.md), section 2.1).
- The command takes no entry name: it can reach only TripMate's refresh token.
- Storing a token again replaces the first; deleting with nothing stored succeeds.
- When the operating system's store is not available, the command says so, and the app does not stop.
- The command is declared in the app manifest in `build.rs` and granted in `capabilities/`.
- `cargo test` passes.

**Leaves out**

- The access token: it stays in the memory of the webview ([security.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/security.md), section 2.1).
- The Web build using the command: W9 in `tripmate-web`.
- The checks by hand on macOS, Windows, and Ubuntu LTS: D2.
- The window that loads the Web build: the DESK-01 shell.
- The screens: Desktop has no screens of its own; it shows the Web screens of the Web cards.

**Done when**

One Rust command stores, reads, and deletes the refresh token in the operating system's store: Keychain, Windows Credential Manager, or Secret Service on Linux ([security.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/security.md), section 2.1); the command is declared in the app manifest in `build.rs` and granted in `capabilities/`; `cargo test` passes

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| D1-1 | Main | Store, then read | The same token | U |
| D1-2 | Main | Delete, then read | Nothing | U |
| D1-3 | Edge | Store twice | The second token replaces the first | U |
| D1-4 | Edge | Delete with nothing stored | Succeeds | U |
| D1-5 | Error | The operating system's store is not available | The command says so; the app does not stop | U |
| D1-6 | Edge | The command's inputs | It takes no entry name: it can reach only TripMate's refresh token | U |

**Manual checks**

None.

## D2

**D2 AUTH-02 Stay signed in after restart (Desktop)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-desktop` |
| Machine | Windows |
| Size | S |
| Risk | High: it uses the stored refresh token to keep the user signed in |
| Depends on | W9 |
| Requirements | AUTH-02 |
| Spec sections | 2.3, 3, 4.4, 5.1, 6.5, 6.6, 7.5; [security.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/security.md), section 2.1 |
| Design | [Desktop prototype](https://claude.ai/artifact/UHEF5bSEzMDa4k2z62cRRJ) |
| Wave | 12 |

**Scope**

- The Desktop app runs the Web build of W9, so restarting the app keeps the user signed in, and Sign out removes the token from the operating system's store.
- When the session was ended from another device, opening the app lands on Welcome.
- On Linux with no Secret Service, the app still works and asks the user to sign in at each start.
- No token in the webview's `localStorage`.
- Checked by hand on macOS, Windows, and Ubuntu LTS.

**Leaves out**

- The command itself: D1.
- The Web build in the Desktop shell: W9 `AUTH-02 Desktop shell sign-in (Web)` in `tripmate-web`, which sends the client kind `desktop`, sends the refresh token in the body of a refresh, and keeps it only through the command of D1.
- The screens, and refresh on `401 auth.token_expired` in the Web build: the Web cards.

**Done when**

The Desktop app runs the Web build of W9. Checked by hand on macOS, Windows, and Ubuntu LTS: restart keeps the user signed in, and Sign out removes the token. On Linux with no Secret Service, the app still works and asks the user to sign in at each start.

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| D2-1 | Main | Sign in, quit, and open the app again | The user is still signed in | M |
| D2-2 | Main | Sign out, quit, and open the app again | Welcome; the token is gone from the operating system's store | M |
| D2-3 | Edge | Ubuntu with no Secret Service | The app works, and asks the user to sign in at each start | M |
| D2-4 | Edge | The session is ended from another device, then the app is opened | Welcome | M |
| D2-5 | Error | The webview's `localStorage` after signing in | No token | M |

**Manual checks**

- [ ] D2-1: Sign in, quit, and open the app again → The user is still signed in
- [ ] D2-2: Sign out, quit, and open the app again → Welcome; the token is gone from the operating system's store
- [ ] D2-3: Ubuntu with no Secret Service → The app works, and asks the user to sign in at each start
- [ ] D2-4: The session is ended from another device, then the app is opened → Welcome
- [ ] D2-5: The webview's `localStorage` after signing in → No token
- [ ] On macOS, by hand: restart keeps the user signed in, and Sign out removes the token
- [ ] On Windows, by hand: restart keeps the user signed in, and Sign out removes the token
- [ ] On Ubuntu LTS, by hand: restart keeps the user signed in, and Sign out removes the token
- [ ] Checkpoint: Every row of section 3 has a passing test on every client it names; sign in, edit the profile, and end a device on Web, Mobile, and Desktop

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-12-01 | First version: the 2 tasks of EPIC-01 in this repository, from the EPIC-01 spec, sections 6 and 7, with scope, what each leaves out, the reason for its risk level, and its manual checks. |
