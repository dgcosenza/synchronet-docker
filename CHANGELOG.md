# Changelog

All notable changes to the `dgcosenza/synchronet` Debian 13 container packaging and CI workflows are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Maintained by **Daniel G. Cosenza from FNX Labs**.

---

## [Unreleased]

### Fixed
- CI smoke test now waits for webv4 to accept requests (so initialization is complete), then bootstraps an initial user and the Guest account with the upstream `makeuser.js` / `makeguest.js` scripts before waiting for Docker `status=healthy`, so a fresh data volume can pass the real webv4 healthcheck.
- Added a single path-scoped Trivy secret-scanning allow rule for an upstream binary demo pixmap that matched a SendGrid token regex. All other secret rules and the all-severity fixable-vulnerability gate remain enabled.

### Changed
- Base image pin is now the numeric official tag `debian:13.8-slim@sha256:8aa5a7bf…`; the daily resolve step discovers and pins the newest Debian 13 point-release slim tag and digest automatically.

<!-- changelog:auto -->

## [3.22a-ab5f0be] — 2027-01-01

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (ab5f0be)`, Deno `2.9.10`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 42a90a2 to ab5f0be.
  - 835d400: Don't discard waiting messages after N or Q at a pause
  - a0076b6: Keep the line breaks of PETSCII files displayed line by line
  - 6e2d7cd: matrix.js: change the hint while at the "Fast logon" checkbox
  - ce44144: matrix.js: place the menu by the terminal's font size on a Sixel background
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (39 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:99cc80174246948bec98fdea67f53167c61e3fc156b34fe505613f9169d0f833` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-42a90a2] — 2026-12-31

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (42a90a2)`, Deno `2.9.10`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 65d217f to 42a90a2.
  - 2ea6cc9: playmidi.js: read more MIDI files, add -r to play on the user's terminal
  - d2d343d: fileinfo.js: use midi_lib.js, list the instruments of MIDI files
  - f5f2d66: cterm_lib.js: wait longer for a MIDI file to start playing
  - 89dd693: midi_lib.js: fix short drum notes that overlap, and use less memory
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (39 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:95cc11f917251262aa4be98fcd98567a27bd780dd126d8d926e9153cb0ccb5dc` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-65d217f] — 2026-12-30

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (65d217f)`, Deno `2.9.10`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 35dcf25 to 65d217f.
  - a91b3eb: jsdocs: regenerate docs/jsobjs.* from the current spec tables
  - f96848c: Cast Ballot loadable module, and votepoll.js to vote in polls with
  - 77e14bb: readmsgs.cpp: use MIN(), as MSVC can't parse std::min() here
  - 8d44ea1: CI: Merge windows-x86 [sbbs-cmake] into [sbbs]
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (39 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:0ccf037725124750cf4d0d136d2f38b4b26703569823e5df277f3aaf8a6fda37` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-35dcf25] — 2026-12-29

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (35dcf25)`, Deno `2.9.10`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 8031baa to 35dcf25.
  - 24ef71d: Game doors: download the Windows executables when installing
  - b6bca07: jsdocs: regenerate docs/jsobjs.* from the current spec tables
  - f7d7b47: avatar_lib: don't draw avatars on terminals without cursor positioning
  - db58787: Lightbar: support SyncTERM gamepads in lbshell
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (38 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:bf15f2e6a33ee2d860627988a34814241266b67d95c3d0a998420dcea2b03d2a` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-8031baa] — 2026-12-28

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (8031baa)`, Deno `2.9.10`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from ec922cc to 8031baa.
  - 3786d9c: SyncMOO1: Fix "V11.LBX not found!" at startup on Windows
  - a1aa577: Installers: leave out files that few or no sysops need
  - fdb90f0: Update DeuceSSH for orderly peer EOF and example server shutdown
  - 3382ee0: Distinguish orderly SSH peer closes from receive failures
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (38 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:acbcb933f657f14167a6d43d1d531f24c06ab921945364860fffaba2b3a461b5` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-ec922cc] — 2026-12-27

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (ec922cc)`, Deno `2.9.10`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 497459c to ec922cc.
  - d316d86: Chat channel list: no Cost column when no joinable channel has a cost
  - 191f1b7: Multinode chat: clearer menu, command prompt and channel list
  - 0af314b: Remove files committed by mistake in the chat channel list commit
  - 00006d2: jsdocs: regenerate docs/jsobjs.* from the current spec tables
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (38 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:303ec81f091467dfaa62f3c88810f97e7a43118db70ae825e89428b2e83ecd61` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-497459c] — 2026-12-26

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (497459c)`, Deno `2.9.10`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (38 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:b74e8a44ff25d26e2cafe25263a1e2533f7b7531d148e159c276aaed4d679833` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [3.22a-fffc0af] — 2026-12-25

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (fffc0af)`, Deno `2.9.10`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 219ad0a to fffc0af.
  - fffc0af: FTS1: Block high-cost modem destinations by default
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (38 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:3476fe67a4dd28687a5d5f1e530c63d1b7087b475532eaac0eaa49a22d4f5306` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [3.22a-5786b21] — 2026-12-24

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (5786b21)`, Deno `2.9.10`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 8d71273 to 5786b21.
  - b5d60e7: Let BinkIT borrow a SEXPOTS line and defer when it is busy
  - 7263bfd: Half-close SEXPOTS callout data on carrier loss
  - fed4136: Bound SEXPOTS callout drains and preserve final BinkIT acknowledgments
  - 50fb8e5: Fix Win32 ssize_t conflicts and match D-Modem's Botan linkage
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (38 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:b0435c0fb9178c34fd2236fe764cf71c4f32633ab427a6e1f1643d3f81858788` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [3.22a-3d018d9] — 2026-12-23

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (3d018d9)`, Deno `2.9.10`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from b0ecdfd to 3d018d9.
  - 3d018d9: Update DeuceSSH to fix Clang 21 narrowing warnings in ML-KEM and SNTRUP
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (38 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:08142a1b09681904969207af46efecc0e6d2a87d013f9c680c6d805e1c4ed56d` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [3.22a-3071f81] — 2026-12-22

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (3071f81)`, Deno `2.9.10`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 323b3d0 to 3071f81.
  - eecc0e3: Update DeuceSSH for channel setup status and critical diagnostics
  - cabed4b: menu_exists(): rule out a missing full-path file with one directory scan
  - e635549: Tidy the spacing of info screens and message-scan status lines
  - 1777d4c: Socket.listen(): honor the backlog argument
- CVEs resolved since previous scan: `CVE-2026-150135`.
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:d7a649ca0dfea8defb48420bb0119b1f724ddfed3c03ad673eb8ab57d55fdfb4` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [3.22a-ed1989e] — 2026-12-21

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (ed1989e)`, Deno `2.9.9`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from fd70ff3 to ed1989e.
  - 2ea858d: jsdocs: regenerate docs/jsobjs.* from the current spec tables
  - fc96a43: Update DeuceSSH to disconnect on repeated authentication service requests
  - ed1989e: Update DeuceSSH for server-side channel open refusal
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (36 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:0ef9947bc522b0c63c8e3aff71dfdef4029335b25f387fc3279c93fd6e594a56` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [3.22a-e257376] — 2026-12-20

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (e257376)`, Deno `2.9.9`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from dc3a159 to e257376.
  - 464f2fa: Move the system.lightbar_sounds note out of the get_hover() bullet
  - 8f40296: frame.js: throw RangeError naming the display size when a frame won't fit
  - 010ed27: Merge the Telnet terminal type and PETSCII window size waits
  - 134eead: Pause prompt: keep its color when animations are off
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (36 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:2d5a2673bf006520296e2a17175b3827dff0795d715cc000557e9273b1d8f269` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-dc3a159] — 2026-12-19

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (dc3a159)`, Deno `2.9.9`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from b3a657f to dc3a159.
  - 882d25d: uedit: the Spinning Cursor setting is now Animation
  - 7d4e7c7: UserEdit: name a mismatched sbbs.dll; close user.tab in the DLL
  - 88a7b41: UserEdit: Animation setting, Sound, QWK wrap/MIME and Language
  - 891b03d: Send CP437 to UTF-8 terminals as the standard Unicode characters
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (36 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:f291132fe0bc92afcad992a12664b48a7fca5c9996345b16637b2bbf287f441b` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-b3a657f] — 2026-12-18

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (b3a657f)`, Deno `2.9.9`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 49c5226 to b3a657f.
  - d3ceccb: A blank optional real name becomes the alias, on the web and at logon
  - 0bf045e: New user: check the real name rules when aliases aren't allowed
  - 7e2423f: Loadable modules: fall back to the built-in code when a module is missing
  - 183767c: Uedit: Enter redraws the user without a pause prompt
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (34 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:07fb7324dd3d95f385b035e00637e0bb74596972f60ce4619e35649eecbcd66e` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-49c5226] — 2026-12-17

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (49c5226)`, Deno `2.9.9`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from e17a584 to 49c5226.
  - 0e13d5b: New user prompts: say why an answer was refused, offer to cancel
  - 58b203a: New user: ask for a handle when the default one is taken
  - c80106d: Login: plainer default new-account offer
  - c3543ac: Tests: skip the login and new user prompt tests under jsdoor
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (34 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:6ebffdea42c40176e67a57501ffe290942a355c51128cc564ab9ecf2501a8c3d` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-e17a584] — 2026-12-16

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (e17a584)`, Deno `2.9.9`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from ec89870 to e17a584.
  - 16dadbe: Spinning cursor: the frame-time prefix is @SPINDELAY:ms@
  - a937e05: DD Audio Player: Added a new virtual MIDI keyboard/piano screen
  - 8db2ec8: Merge branch 'dd_audio_player_virtual_midi_keyboard' into 'master'
  - d960291: Use a null SMTP reverse-path for delivery failure notices
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (32 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:64a9ddd55b6585ae8b2ff0a5f2f04a0a18037fc953ac9d7d1384ab4a9a1dcdf9` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [3.22a-abd7ee7] — 2026-12-14

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (abd7ee7)`, Deno `2.9.9`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from f6a40f9 to abd7ee7.
  - d68968a: jsdocs: regenerate for console.midi asked on first use
  - b444566: Add @IF:ars@ and @ELSEIF:ars@ conditional display @-codes (#1491)
  - feb9ca8: xpbeep: wait for returned CoreAudio buffers in synchronous playback
  - 881e7ae: Bring the xptls library updates from replace-cryptlib to master
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (30 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:183413645c7777c9b87be7ebe46ce8ed6fdc20f0205b4dfa26efd33bd93a1337` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-f6a40f9] — 2026-12-13

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (f6a40f9)`, Deno `2.9.9`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (30 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:88dd91b7bdbad5c5869ce6227f9dad68c31e4ac02c12ef76184bc54a28f7fc7f` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [3.22a-75cc6cd] — 2026-12-12

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (75cc6cd)`, Deno `2.9.9`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 88538d7 to 75cc6cd.
  - ca36916: Logon: hide the avatar on terminals under 80 columns (#1474)
  - f42cb4c: Version display splits at narrow widths (#1474)
  - 33a8622: Word-wrap the message pointers reset notice (#1474)
  - 7963b16: Lightbar items hidden by @SYSONLY@ are skipped quietly
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (30 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:a97e8cc7e35b3d6b3731fbce0be397b405c079f2ee5e9c1f37ce14b753257299` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-88538d7] — 2026-12-11

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (88538d7)`, Deno `2.9.9`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from ebe17dc to 88538d7.
  - 49d2624: termgfx: play music through SyncTERM’s native MIDI backend
  - 6b2e79b: Merge branch 'termgfx-native-midi' into 'master'
  - ff8e5b0: Add spell checker to FSEditor
  - c79d046: Merge branch 'fseditor-spellcheck' into 'master'
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (30 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:b0d2a4fa2aba98ba192952364dfe20acb5adc342486435db91618d3d2535bfda` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-ebe17dc] — 2026-12-10

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (ebe17dc)`, Deno `2.9.9`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 7b183f8 to ebe17dc.
  - a0883e6: build: link the server libraries after libsbbs
  - 01ad4b2: Fix clang warnings on macOS outside of sprintf()
  - 6b256b4: Replace the remaining sprintf() calls in sbbs3 with snprintf()
  - e9a3e6e: html_encode(): fix heap and stack overflows on ANSI input
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (30 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:98f11bfa61a6c5af22eb9df4f2e7696a2a956d43ac8fd602adccbf422a8e2658` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-7b183f8] — 2026-12-09

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (7b183f8)`, Deno `2.9.9`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 1afc092 to 7b183f8.
  - 2c4066e: bbs_session.py: answer [Hit a key] and a wrapped yes/no bar
  - eb9528c: listfiles: show the system's Quit key in the default key tips
  - d54503f: testing skill: terminal size limits, logon pause, listen address
  - 7456d55: Terminal Server: let running events finish on a recycle or shutdown
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (30 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:70f8e1c3ee296a6155fa55fcbcfa4924a81f70710ca18803fae10b150e21dda9` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-1afc092] — 2026-12-08

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (1afc092)`, Deno `2.9.8`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 987f0ea to 1afc092.
  - 80b35d9: Add file_islink() and file_realpath() JS globals
  - 066260f: file_islink test: fix the directory-link target
  - 92abd03: logon.js: let Guests skip the name/e-mail/location/referral prompts
  - 332fa97: Guest logons use terminal type auto-detection, like new users
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (30 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:14390efcebda0bf3097e481dc5600fcdfc85fe9248ed3564b1c0a12083334901` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-987f0ea] — 2026-12-07

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (987f0ea)`, Deno `2.9.8`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 2abced1 to 987f0ea.
  - 6025422: SCFG: MX Relay Hosts setting; keep MXRelayHosts as a string list
  - f81a406: text.dat: Y/n and y/N prompt answer keys are mouse hot-spots
  - 03a480a: Message editor: re-wrap the paragraph after typing past the margin
  - e3bd1b1: Message editor: /L keeps the cursor's line and fits wide lines
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (30 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:36084dcbddf7bc6ce72354ed30940dd72f11cf35651861b8c63c70178d4eda1f` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-2abced1] — 2026-12-06

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (2abced1)`, Deno `2.9.8`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from c23b186 to 2abced1.
  - dde5750: Daily event: log dated-log maintenance sizes in human-readable form
  - 359edcd: Scan prompts: default to All; the Quit key aborts
  - 0f44008: Timestamped rotation of undated logs; dated log patterns relative to logs dir
  - ecdf9bc: main.ini: stock log rotation defaults use timestamped rotation
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (30 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:f4720ddf8d244d860f730b00c9ea932e071797da70bfe387e02dcdf6b6a7de94` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-c23b186] — 2026-12-05

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (c23b186)`, Deno `2.9.8`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from f90dc58 to c23b186.
  - 3e0efc5: Terminal: dumb-terminal cleartoeol() left the cursor one column left
  - c206055: yesnobar.js: prompt and lightbar colors are modopts.ini options
  - 1afc793: File.iniGetObject/iniGetAllObjects: add strings option; fast cfglib reads
  - ea56e8a: Mail replies follow a local message's Reply-To user (#1470)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (30 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:dffbb9363850b35e695d5032a8997f29d3f35783ef896e8e7d9b9c72c3584c3c` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-f90dc58] — 2026-12-04

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (f90dc58)`, Deno `2.9.8`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 77a0284 to f90dc58.
  - dad9bb4: text.dat: highlight the N of [Next] in the file info prompts
  - b7f3bfe: Terminal Server: mnemonic prompts are lightbars
  - 3cd3da9: listfiles.js, msglist.js: lightbar prompts
  - 9bcf7c1: Revert "text.dat: highlight the N of [Next] in the file info prompts"
- CVEs resolved since previous scan: `CVE-2026-107494`, `CVE-2026-124709`.
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:dc20d2171ae19921ff680ac1b4ad47ae09e4bfea56495a9a3e91d9d27955ac3d` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-77a0284] — 2026-12-03

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (77a0284)`, Deno `2.9.8`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from cdaab0f to 77a0284.
  - 560d29b: Web: add stock 413 and 503 error pages
  - 51079f0: install-sbbs.mk: detect GTK 3, not libglade 2, for the GTK sysop tools
  - 750f43b: install-sbbs.mk: apply setcap last, after the install step
  - 3a6d09b: websocketservice.js: send a well-formed PROXY header, from a trusted source
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (32 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:b18f5b7e746e8ef2181e58ccf9bae9ee5f3bab822b3831d368bfa369287d8110` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-cdaab0f] — 2026-12-01

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (cdaab0f)`, Deno `2.9.8`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (32 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/synchronet@sha256:93dad77814ca585139a59fd5c4cd63098682ae6783a30a39b9f52cff2a367d7d` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [3.22a-4b72c86] — 2026-11-30

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (4b72c86)`, Deno `2.9.8`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 95ac875 to 4b72c86.
  - 5ec213e: Mail Server: fix mimehdr_q_decode() over-read on encoded word ending in '='
  - 6c90930: v322_new.md: Mail Server MIME header decoder over-read fix (#1414)
  - 49ebc4b: smblib: retry a message index read that hit EOF under the header lock
  - 62d5ad9: v322_new.md: message index read during e-mail purge fix
- CVEs resolved since previous scan: `CVE-2026-86139`.
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/synchronet@sha256:ca4e754bd30a457b405b5e1ef681a591b1a6fed6f5499cc9168953d20e06bd81` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-95ac875] — 2026-11-29

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (95ac875)`, Deno `2.9.8`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (33 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/synchronet@sha256:4ca2cf6b3b9e11c80a8f2f165b3127d2005adf1af6f8271adb4d05088947bd3b` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-95ac875] — 2026-11-28

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (95ac875)`, Deno `2.9.8`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - Synchronet master advanced from 48bfa23 to 95ac875.
  - 85c37bd: Preserve CSI parameter values across colon subparameters
  - 95ac875: Preserve the selected cursor style across DECTCEM visibility changes
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (33 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/synchronet@sha256:a6b71b1d4337583107b333813f77d3b0989b938113cc7e3dcdc90348b19b66c9` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.22a-48bfa23] — 2026-11-27

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (48bfa23)`, Deno `2.9.8`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (33 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/synchronet@sha256:d9cf7fa11c2c4d05b0c764c3128b117c632316ad7d4f565c8ae49a1137bc6a83` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [3.22a-48bfa23] — 2026-11-26

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (48bfa23)`, Deno `2.9.8`, Base OS `Debian 13.8 (debian:13.8-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (33 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/synchronet@sha256:438aa8add0f9cb743e301316cf6f3339fee1e5416e06cf6928df7c9275870a57` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [3.22a-335365b] — 2026-11-25

### Automated Daily Build
- Verified components: Synchronet BBS `3.22a (335365b)`, Deno `2.9.8`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable Critical/High** in Trivy and Grype (SBOM scan) (33 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/synchronet@sha256:1e69b14aea1627253506c96bb75f6a4b829e1826c7193d0cd78d76f7afcfe899` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [3.22a] — 2026-11-24

### Added
- Automated container smoke test (`tests/smoke.sh`) running in CI to verify fresh `/sbbs-data` initialization, non-root `sbbs` (UID/GID `1000`) execution, `cap_net_bind_service` capability, HTTP webv4 readiness, and a negative closed-port probe.
- Full seven-step automated daily pipeline in `.github/workflows/daily.yml`: `pull_request` trigger, `workflow_dispatch` version overrides, `no-cache` on schedule, upstream diff tracking (`versions.json` + `upstream-changes.md`), Trivy + Grype blocking gates with CVE diffing and 90-day report artifacts, SARIF upload, Syft SPDX SBOM + provenance, date-stamped immutable tags (`<version>-<YYYYMMDD>`, `<version>-<commit>-<YYYYMMDD>`, `sha-<short>`), automated `README.md`/`CHANGELOG.md` bot sync + Docker Hub description sync, and `ci-failure` GitHub issue alerting with auto-close on recovery.
- Repository governance and documentation files: `CHANGELOG.md`, `LICENSE`, `SECURITY.md`, `docker-compose.example.yml`, `.github/dependabot.yml`, and automated public-content verification (`.github/workflows/public-check.yml`).

### Changed
- Authenticated GitHub API lookup (`Authorization: Bearer $GH_TOKEN`) when resolving the latest Deno release in CI.
- Refreshed Dockerfile default source pin to Synchronet `3.22a` commit `c20f7377662025b629978cfeade8563a6a7ac97e` on Debian 13 (`trixie-slim`, currently 13.8) with Deno `2.9.8`.
- Standardized OCI image labels (`org.opencontainers.image.*` and `io.github.dgcosenza.synchronet.*`) and maintainer attribution (`Daniel G. Cosenza from FNX Labs`).

---

## [3.22a-933e849] — 2026-11-20

### Changed
- Updated default source pin to Synchronet `3.22a` commit `933e8499ac81251da7929f16cdcff3ca71239cdb` following upstream signed-character fixes.
- Enabled main-branch builds and automated Docker Hub overview synchronization.

---

## [3.22a-6bd53d6] — 2026-11-20

### Added
- Initial multi-stage Debian 13 (`trixie-slim`) source build of Synchronet `3.22a` (commit `6bd53d6b60c4edaddead52a36be2c5479f1aeafb`) with checksum-verified Deno `2.9.8`, UID/GID `1000` runtime, webv4 HTTP healthcheck, and daily Trivy-gated builds.
