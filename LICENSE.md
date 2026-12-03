# Licence

What you may do with this repository's code, and what the parts of it that are not Liminal's ask of you.

## This repository's code

Everything in this repository that Liminal's authors wrote (its code, tests, test data and documents: all of it but
what the next section names) is under the BSD Zero Clause License (0BSD, SPDX `0BSD`). Its full text is in
[LICENSE](LICENSE). In short: you may use, copy, change and pass it on for any purpose, with or without a fee, with no
conditions at all, not even keeping a notice. It comes with no warranty of any kind.

The copyright holder may release future versions under a stricter licence. Every version already released stays under
0BSD for good: what you have under 0BSD, you keep under 0BSD. Contributions from outside are accepted only under 0BSD,
on terms that keep that freedom for the holder.

## Third-party parts in this repository

None. `tests/data/permission.ts` and `permission-mcp.ts` are the TypeScript extension this plugin writes for Pi
(Liminal's own, no imports, no dependencies); the other files in `tests/data` are written for the tests. All are
Liminal's, under 0BSD.

The plugin names its icon (`pi`, Pi's mark); the drawing is in liminal-libs' `icons.js`, not here, and liminal-libs'
LICENSE.md says what applies to makers' marks drawn as icons (each maker's trademark rules: a mark names the product and
implies no endorsement).

## Dependencies (installed, not included)

What pip installs with this package. None of it is in this repository.

- **liminal-libs** (`>=1.99.0`, pcxmac-dev/liminal-libs): Liminal's own library, under 0BSD (decision D21). Its own
  dependencies and their licences are listed in its LICENSE.md.

For the tests only (the `dev` extra, never installed with the plugin): pytest (MIT). The CI workflow
(`.github/workflows/ci.yml`) runs on GitHub with GitHub's `actions/checkout` and `actions/setup-python` (both MIT):
build-time only, never shipped.

All of these are notice-only at most: whoever redistributes one of them keeps its licence and copyright notices with it.
None asks more than that.

## Software and services it drives

- **Pi's coding agent 1.5.2** (`@earendil-works/pi-coding-agent`; MIT, its authors, earendil-works/pi): installed on
  your click by npm from registry.npmjs.org into the plugin's own folder (its sha512 checked against npm's record), and
  run as a separate process. Its 22 dependencies are resolved by npm from the registry on the day; their licences:
  UNKNOWN (to check).
- **Node.js 24.22.3**, Pi's own copy (MIT, and the licences its LICENSE file names). This release pins no archive of it,
  so Install is refused in words until one does.
- **ripgrep 15.1.0** (Unlicense or MIT, Andrew Gallant), which Pi's searches run: the builds plugin-platform-opencode
  pins, downloaded from its GitHub release and checked against their sha256.
- The model Pi talks to is your own model server's (another plugin, with its own LICENSE.md).

None of this is in this repository or shipped by Liminal. You install each program (or the plugin installs it on your
click, from its maker's own servers) and you accept its licence or terms yourself. Liminal runs it as a separate program
and talks to it over its command line, its API or its files, so its licence places no condition on Liminal's code.
Conditions would apply only to whoever passes that software itself on to others, for example in an installer or a disk
image.

Liminal's master licence summary: https://github.com/pcxmac-dev/liminal/blob/main/LICENSES.md
