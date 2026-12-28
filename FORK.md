# frostyard/hotedge fork

This fork of `jdoda/hotedge` is built by Snow from a pinned `frostyard/hotedge` commit via `frostyard/snosi`.

## Upstream and fork point

The upstream repository is `jdoda/hotedge` on GitHub. The fork point (merge-base of `origin/main` and `upstream/main`) is `ca68bc5` ("Add preference to turn off animation"), dated 2025-10-23.

## Commits on this fork that upstream does not have

Before the fork added GNOME 51, one commit changed how the extension was packaged: `5411c3802803dbaafc6d8014b3a983027dab4704` ("Add compiled gschema file"), authored by Kyle Gospodnetich on 2025-10-29. It adds the binary `schemas/gschemas.compiled` (805 bytes). Upstream's `.gitignore` excludes `schemas/gschemas.compiled` and `build/`; upstream never commits this file. The other fork commits up to the pin change only documentation: `README.md` (1 line that links this file) and `FORK.md`. After the pin, the fork declared GNOME 51 support, added a teardown guard in `extension.js`, and added `.github/workflows/ci.yml` to package the extension and verify the committed compiled schema.

**Inferred reason, not recorded rationale:** Reading `shared/snow/scripts/build/hotedge.chroot` in snosi against upstream's Makefile suggests why the commit exists. The snosi script downloads the pinned source archive, runs `tar -xzf`, and copies the tree straight into the image with `cp -a`; it never runs `glib-compile-schemas`. Upstream's Makefile `install` target depends on `schemas/gschemas.compiled`, built via `glib-compile-schemas schemas/`, before `gnome-extensions install` runs. Because snosi skips that step, the extension's settings schema would not be usable at runtime unless the compiled schema file already ships in the tree. The gschema commit supplies that build artifact directly in git for the raw-copy install. No commit message, PR description, or issue explicitly states this rationale.

## Pinned commit

snosi's `shared/download/image-checksums.json` pins `861614636da151c3177b3c9c89bc9ddb217094c4`, a documentation-only update after `d65489c`. The pin predates the fork's GNOME 51 change. snosi's build copies the whole tree into the image's extension directory. When updating the pin, leave `.github/` out of that copy: it contains repository CI, not runtime extension files.

## How far upstream has moved

The fork point is dated 2025-10-23; upstream's `upstream/main` tip is `fdf64c7` ("Add Gnome 51 support."), dated 2026-08-29. Since the fork point, upstream has added Shell 50 and 51 support. The fork has added a compiled schema, declared Shell 51 support independently, and guarded teardown. The fork lacks these 11 upstream commits:

- `d500d9c` Add support for Shell 50
- `02e859b` feat: Suppress overview when right or middle mouse button held
- `83994f4` feat: Add separate settings entry for each mouse button
- `0612efe` feat: Group button preferences in expander
- `1647af2` style: Make preference titles simpler
- `a8689f8` refactor: Rename new preferences
- `ee8627f` docs: Update readme
- `b234c80` fix: Make global mouse suppression toggle work
- `90e9cdd` revert: Remove per-button config
- `1a92b82` fix readme for #44
- `fdf64c7` Add Gnome 51 support.

The fork has not taken the upstream mouse-button-suppression feature work. The pinned `metadata.json` declares `"shell-version": ["45", "46", "47", "48", "49"]`; upstream's current `metadata.json` declares `"shell-version": ["45", "46", "47", "48", "49", "50", "51"]`. Upstream added Shell 50 support in `d500d9c` and Shell 51 support in `fdf64c7`. The fork hasn't taken those commits. The fork now declares 51 independently; it still does not declare 50.

## Teardown rule

Keep the guard in `extension.js`. `disable()` must be safe when called twice or after a failed `enable()`. Disconnect only handlers that were registered, clear their IDs after disconnecting, and refresh hot corners only if the layout handler was registered.

## Why the fork exists at all

**Unknown/unrecorded.** No rationale for creating the fork rather than using upstream directly is recorded in the consulted material (`frostyard/hotedge`, `frostyard/snosi`, or elsewhere). Brian recalls only that Kyle did the original hotedge integration work and that it implements something also done in Bazzite; no more detail is available. That recollection is not a recorded explanation for creating the fork.

## Recommendation

Rebase the fork on current upstream to pick up Shell 50 and 51 support and the mouse-button-suppression changes. Keep both the compiled schema and the teardown guard; upstream’s metadata makes the fork’s separate Shell 51 declaration redundant. Changing snosi's build step to run `glib-compile-schemas` would remove the need to keep the compiled schema in git, but Snow should only switch to upstream once it also satisfies the teardown rule. Changing snosi's build step or its pin is out of scope for this document and must go through Murbella via Odrade.

## Repository baseline

The frostyard repository baseline ([ADR-0071](https://github.com/frostyard/core/blob/main/docs/adr/0071-hold-every-code-repository-to-one-baseline.md), [spec](https://github.com/frostyard/core/blob/main/docs/specs/repository-baseline.md)) exempts this fork from all of its rows, because the fork follows its upstream. The README standard ([ADR-0072](https://github.com/frostyard/core/blob/main/docs/adr/0072-write-every-readme-to-one-standard.md)) asks a fork only for 1 line at the top of `README.md` that links this file. Do not add baseline files here (`AGENTS.md`, `docs/`, `.github/`, `mise.toml`): they diverge from upstream, and snosi's build copies the whole tree into the image's extension directory. The sole exception is `.github/workflows/ci.yml`: it provides the packaging and compiled-schema check required by the delivery gate. Do not add any other `.github/` files.
