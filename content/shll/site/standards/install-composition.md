# Standard: install-composition

How the [HexoKit toolkit](https://hexokit.com/toolkit/) composes at install time. [`shll install`](https://hexokit.com/shll/install/) and [`shll update`](https://hexokit.com/shll/update/) install the whole roster directly from GitHub Releases into `${XDG_DATA_HOME:-$HOME/.local/share}/shll/` (overridable via `SHLL_HOME`), with zero Homebrew or `sudo` prerequisite.

**Policy A** governs runtime sibling probes, managed dependencies, and legacy formula independence. **Policy B** centralizes install documentation on hexokit.com. They implement principles №7 (composition) and №8 (graceful degradation) of the [toolkit CLI principles](principles.md).

Policy A binds all toolkit binaries and any transition Homebrew formulas. Policy B binds the roster tool repos and the tap README. The shll README and hexokit.com provide the centralized install documentation.

## Direct layout, managed `tmux >= 3.8`, managed `gmux`, stable `grid`, and legacy cleanup

- **Direct GitHub Release layout:** `shll install` and `shll update` download SHA256-verified `.tar.gz` archives in parallel, extract them into `libexec/<tool>/<version>/`, and atomically flip `libexec/<tool>/current` and `bin/<cmd>` symlinks via `rename(2)` — zero Homebrew, zero `sudo`, zero state database.
- **Managed `tmux >= 3.8` (`shllai/tmux`):** `shll install` and `shll update` download and SHA256-verify custom `shllai/tmux` unconditionally into `libexec/tmux/<version>/` + `libexec/tmux/current` + `bin/tmux` — even when stock system `tmux >= 3.8` is already on `PATH` — so HexoKit's `hexokit_features` (`option-notify`, `no-target`, `no-pty`) are always active; `shll update` upgrades managed `tmux` whenever a newer `shllai/tmux` release exists.
- **Managed `gmux` (`shllai/gmux`):** `shll install` and `shll update` download and SHA256-verify `shllai/gmux` (`gmux-{version}-{os}-{arch}.tar.gz` omitting the leading `v` in filenames, with root `gmux` and `gmuxd` plus `checksums.txt`) unconditionally into `libexec/gmux/<version>/` + `libexec/gmux/current`, atomically symlinking both `bin/gmux` and `bin/gmuxd` into `shll/bin/` (even on existing installs or when a system `gmux` is already on `PATH`). Upgrades are live-safe: `shll update` swaps the symlinks atomically and never signals or kills running per-workspace `gmuxd` processes mid-session.
- **Default stable `grid` (`shllai/grid`):** `grid` is a direct-managed `Roster` tool provisioned alongside stable `hexokit` on bare `shll install` and `shll update` (even on existing installs or when an unmanaged system `grid` is on `PATH`). It downloads and SHA256-verifies `grid-{version}-{os}-{arch}.tar.gz` (omitting the leading `v` in filenames, paired with `checksums.txt`) into `libexec/grid/<version>/` + `libexec/grid/current` (isolated from stable `hexokit`'s `bin/{hexokit,xk,rk,run-kit}` symlinks) and runs `grid update --post-swap` on upgrade. Dual-binary matched-pair archives (`grid`, `gridd`, `code-bridge/grid-code-bridge.vsix`, `code-bridge/VERSION`) auto-link both `bin/grid` and `bin/gridd` on whole-suite installs/updates, while legacy `grid`-only archives degrade cleanly to `bin/grid` unless `bin/gridd` is already active (which fails closed before swapping). Packaged desktop releases (`grid-desktop-{version}-{arm64,x64}.dmg` on macOS, `grid-desktop-{version}-{x86_64,arm64}.AppImage` on Linux) require fail-closed SHA256 digests in `checksums.txt`, `SHA256SUMS`, or `grid-desktop-checksums.txt`. Prior legacy `hexomux` / `hexokit-grid` (`xk-grid`) installs are never automatically removed.
- **Independent Grid install profiles:** `shll install`, `shll update`, `shll uninstall`, and `shll doctor` also accept standalone Grid profiles without pulling in unrelated HexoKit tools:
  - `grid` — standalone Grid CLI only (`bin/grid`, no `gridd`, `gmux`, `tmux`, or `grid-desktop`; keeps `gridd` aligned if already active on the host, and `shll uninstall grid` retains `grid` while `gridd` is installed).
  - `gridd` — headless Grid server (`bin/grid` + `bin/gridd` + `code-bridge/`, failing closed on legacy `grid`-only archives, plus live-safe managed `gmux`/`gmuxd`; no `tmux` or `grid-desktop`). `shll uninstall gridd` removes `bin/gridd`, retains `bin/grid`, and removes `gmux` only when no unrelated whole-suite tool requires it.
  - `grid-desktop` — packaged `Grid.app` (macOS) or `grid-desktop.AppImage` (Linux, skipped cleanly on headless Linux under `grid --all`) without local `grid`, `gridd`, `gmux`, or `tmux`.
  - `grid --all` — full Grid workstation (`grid` + `gridd` + `gmux` + `grid-desktop`, excluding `tmux` and unrelated toolkit tools). `--all` is restricted to `grid` alone (exit `2` otherwise).
- **Headless Linux `hexokit-desktop` skip:** `hexokit-desktop` delegates to `hexokit desktop install` / `hexokit desktop update`. On Linux hosts without a graphical display (`requires a graphical display on Linux`), `shll` skips `hexokit-desktop` cleanly with a note instead of failing.
- **Legacy Homebrew cleanup:** when `brew` is on `PATH` and legacy `sahil87/tap/<tool>` formulas are installed, `shll update` cleans them up best-effort (`brew uninstall --ignore-dependencies`) after installing the direct binaries so old `/opt/homebrew/bin` or `/home/linuxbrew/.linuxbrew/bin` symlinks never shadow `shll/bin`.

## Formula dependencies (Policy A, Homebrew transition)

- **Roster tool formulas MUST remain independent of other toolkit formulas, including shll.** HexoKit calls `shll` at runtime, so requiring `shll` from the HexoKit formula creates a cycle.
- **Only the `shll` suite formula (while retained for legacy Homebrew upgrades) may declare `depends_on` on roster formulas.**

## Probe siblings at runtime, degrade gracefully (Policy A, binary half)

A tool MAY invoke a sibling at runtime. Never assume a sibling is installed:

- **MUST probe before invoking**: `command -v <tool>` in shell and skill code, `exec.LookPath` in Go. Never assume a sibling is installed.
- **MUST degrade gracefully when the sibling is missing**: skip the sibling-dependent behavior and emit an actionable install hint — never crash. Example message:

```
wt is not installed. Install it: shll install
```

**Failure mode.** An unprobed sibling call turns one tool's absence into another tool's crash — the whole toolkit becomes only as reliable as its least-installed member (№8's exact failure mode, at the inter-tool seam).

## Install documentation is centralized (Policy B)

- **Per-tool READMEs and the tap README MUST NOT carry per-formula `brew install` instructions.** They link to [https://hexokit.com](https://hexokit.com) for install steps — the curl bootstrap or `shll install`.

## Install runs the machine wiring in-process (the shll half)

`shll install` (and `shll update --setup`, invoked as the single converge pass by `scripts/install.sh`) ends by running the machine setup **in-process** (Go function calls into the same internals the CLI faces wrap) at the end of every non-`--dry-run` run:

1. **The shell half** — the `# >>> shll >>>` block prepends `${SHLL_HOME:-${XDG_DATA_HOME:-$HOME/.local/share}/shll}/bin` to `PATH` idempotently (keeping `${XDG_DATA_HOME:-$HOME/.local/share}/rk/shims` ahead of `shll/bin` whenever present) and runs `eval "$(shll shell-init <shell>)"`. `shll shell-init <shell>` emits that same `PATH` + `rk/shims` guard before per-tool init blocks.
2. **The agent half** — the `shll-toolkit` Agent Skill is placed at the harnesses' global skill paths, and HexoKit's dashboard-hook wiring is delegated to `hexokit agent teardown --yes` (when supported) followed by `hexokit agent setup --yes` (`--yes` forwarded so nothing prompts on unattended runs).

Both steps are **best-effort**: a failure warns on stderr and prints the step's manual nudge, and never changes the install's exit code. Opt-outs: `--no-shell-setup` and `--no-agent-setup`.

**`shll setup` is the consolidated, re-runnable entry point** — the recovery path when a shell or an agent harness is added later. Bare `shll setup` runs both halves (worst-of-two exit code), and `shll setup shell [shell]` / `shll setup agent` run one half each.

## Verifying conformance

Before shipping a change that touches your tap formula, a sibling invocation, or a README install section:

- Roster formulas declare no dependencies on sibling toolkit formulas or `shll`.
- Every runtime sibling invocation sits behind a probe (`command -v` in shell/skill code, `exec.LookPath` in Go).
- Every missing-sibling path skips with an actionable install hint (`<tool> is not installed. Install it: shll install`), never a crash.
- The README's install section (and, for the tap, the tap README) links to https://hexokit.com instead of carrying per-formula `brew install` lines.
