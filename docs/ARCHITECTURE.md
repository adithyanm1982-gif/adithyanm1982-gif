# Neural OS · Architecture & operator manual

## 1. Design intent

A GitHub-native profile system for **Adithya N M**, `@adithyanm1982-gif`. The repository combines a readable, semantic Markdown profile, six independently maintainable vector animations, and two automated SVG pipelines. It is not a hosted application and needs no Node.js runtime, database, JavaScript bundle or package installation.

Identity, education (2026–2029), leadership, projects and awards follow the supplied profile brief. They are not independently verified. No private contact details, invented project URLs, contribution counts or production architectures have been added. Numbered FreightShield agents, topology and terminal commands are expressly illustrative.

## 2. Exact source layout

```text
adithyanm1982-gif/
├── README.md
├── assets/
│   ├── banners/
│   │   ├── cyber-ai-mainframe-hero.svg
│   │   └── quantum-footer-wave.svg
│   ├── animations/
│   │   ├── neural-agent-swarm.svg
│   │   ├── cyber-terminal-hud.svg
│   │   └── neon-circuit-divider.svg
│   └── badges/
│       └── crimeathon-champion-badge.svg
├── .github/
│   └── workflows/
│       ├── snake.yml
│       └── metrics.yml
└── docs/
    └── ARCHITECTURE.md
```

Exactly ten source files. Generated snakes live only on `output`; metrics live only on `metrics-output`. Neither pipeline rewrites the profile branch or the other pipeline’s outputs.

```text
main / master
  README ── relative images ── assets/*.svg
     │
     ├── external widgets ── third-party image services
     │
     ├── snake.yml ── contribution API ── dist/*.svg ── output branch
     │
     └── metrics.yml ── GitHub API ── dist/github-metrics.svg
                                               └── metrics-output branch
```

## 3. Installation checklist

1. Extract the ZIP. Open the inner `adithyanm1982-gif` folder. Copy **its contents**, including the hidden `.github` folder, into the root of the public repository `adithyanm1982-gif/adithyanm1982-gif`. Do not upload an extra wrapping folder.
2. If working in an existing clone, review its changes first. Preserve unrelated work; replace only the ten supplied files intentionally. Do not copy repository metadata from another checkout.
3. Commit and push to the default branch. The workflows’ push triggers support `main` and `master`. For another default branch, edit both `branches` lists. Scheduled runs use GitHub’s default branch.
4. View the GitHub profile and confirm the root README and all six local SVGs render. No Actions runs or tokens are needed for these graphics.
5. In the repository’s **Settings → Actions → General**, enable Actions and permit the pinned third-party actions if your organization restricts them. The jobs request `contents: write`; repository/organization policy must allow this. Where needed, select read/write workflow permissions. Pull-request creation permission is not required.
6. Open **Actions → Snake → Run workflow** on the default branch. Once it succeeds, verify both SVGs exist on `output`, then refresh the profile. GitHub’s image proxy may cache an earlier missing image.
7. Configure Metrics using the next section and run **Actions → Metrics → Run workflow**. Verify `metrics-output/github-metrics.svg`.
8. Review the profile in GitHub’s light and dark appearances and on a narrow screen. The snake’s `<picture>` selects the appropriate variant; the custom command-center SVGs intentionally retain their obsidian backgrounds.

This package does not push to GitHub or activate workflows on your behalf. The first two generated-output images will be unavailable until their successful workflow runs. A skipped Metrics job without a token is expected, not proof that metrics were generated.

## 4. Workflow contracts

| Property | Snake | Metrics |
| :--- | :--- | :--- |
| Schedule | `0 */12 * * *` (00:00 and 12:00 UTC) | `23 2 * * *` (02:23 UTC / 07:53 IST) |
| Manual trigger | `workflow_dispatch` | `workflow_dispatch` |
| Credential for API reads | Built-in `GITHUB_TOKEN` | Optional `METRICS_TOKEN` |
| Credential for publication | Built-in `GITHUB_TOKEN` | Built-in `GITHUB_TOKEN` |
| Output branch | `output` | `metrics-output` |
| Files | Light and dark contribution snake SVGs | `github-metrics.svg` |
| Missing optional token | Not applicable | Notice and clean skip |
| Job limit | 15 minutes | 20 minutes |

Schedules are best-effort, can be delayed, and may be disabled by GitHub for long-inactive public repositories. They are not exact-time guarantees. Keep workflows on the default branch and re-enable them in Actions when necessary.

Both workflows have separate concurrency groups with cancellation disabled. Publishing uses incremental history (`keep_history: true`) and avoids empty commits. Both top-level permissions are read-only; only generation/publishing jobs receive `contents: write`. No shell step interpolates event-provided untrusted data.

### Metrics token setup

The metrics action documents a GitHub personal access token. For **public profile data only**, start with a classic PAT with **no additional scopes**, a short expiration and the appropriate account ownership. Add it under the repository’s **Settings → Secrets and variables → Actions → New repository secret** with the exact name **`METRICS_TOKEN`**. Never paste the value into Markdown, YAML, source control, screenshots or logs.

The current configuration asks only for public account/repository activity and language data. It does not enable private-repository, organization, discussions or other privileged plugins. If GitHub policy or a plugin demands more access, consult the action documentation and grant only the permission actually needed; do not grant broad `repo` scope by default. An organization may require token authorization or disallow classic PATs. This package has not tested a token against your account.

Publication intentionally uses the built-in `GITHUB_TOKEN`, not the PAT. Renew or rotate an expired metrics token and rerun the workflow. The preflight checks only that a value is set; it cannot prove a token is valid. The generated SVG must succeed before publication runs.

### Pinning & upgrades

Third-party actions are pinned to full commit SHA revisions, resolved when this package was prepared:

- `Platane/snk`: `d8f6715049803e982ee5ff501b6b9b7d5deeb09b` (v3)
- `crazy-max/ghaction-github-pages`: `df5cc2bfa78282ded844b354faee141f06b41865` (v4)
- `lowlighter/metrics`: `65836723097537a54cd8eb90f61839426b4266b6` (latest at preparation)

Full SHA pins fix action source revisions, not every upstream service or transitively fetched dependency. Review upstream release notes and the new `action.yml` before replacing a SHA. Run each workflow manually after an upgrade. The publication action is used only to write an asset branch; **GitHub Pages hosting is not required**.

## 5. Native animation engineering

Every custom SVG is self-contained: inline presentation attributes, built-in monospace font fallback, a `viewBox`, explicit dimensions, `<title>` / `<desc>`, and no scripts, embedded HTML, remote resources, external fonts or `<style>` blocks.

| Asset | Canvas | Native animation |
| :--- | :--- | :--- |
| Mainframe hero | 1280 × 500 | Three CPU rings via `animateTransform`; pulsing synapses; dash-offset PCB signals |
| Five-agent swarm | 1000 × 480 | Exactly five nodes; packet circles via `animateMotion` + local `mpath` paths |
| Cyber terminal | 1000 × 410 | Persistent text; opacity cursor; slow scanline |
| Circuit divider | 1000 × 100 | Animated dash offsets; pulsing junctions |
| Champion badge | 700 × 250 | Static trophy/shield geometry, pulsing gold light, emerald signal trace |
| Quantum footer | 1000 × 250 | Compatible-command path morphs; pulsing telemetry nodes |

Neon glow uses `feGaussianBlur` merged with the source, not a blurred-only image. Filters have generous bounds; gradients and subdued grid lines support the text rather than compete with it. Wave keyframes keep matching path command structures for interpolation.

GitHub README Markdown sanitizes inline HTML and does not run JavaScript. These files are embedded as **images**, with native SVG SMIL animation inside the asset. Do not paste SVG markup or scripts directly into the README. GitHub’s image proxy and browser SVG implementations can affect animation and filters; the actual profile must still be checked after upload. This is a GitHub-compatible implementation strategy, not a guarantee about every GitHub/browser rendering combination.

### Static fallback & motion sensitivity

All critical identity, skills, project and award content is also real Markdown text. SVGs have meaningful base values and are readable if animation is unsupported. Nothing flashes rapidly; pulses and movement are decorative.

Image-embedded SMIL does not expose a Markdown pause button, and this no-style approach cannot automatically honor reduced-motion preferences inside the image. For a static profile variant, remove `<animate>`, `<animateTransform>` and `<animateMotion>` elements from copies of the SVGs; remove packet circles that have no base center; replace typing and snake widgets with static text or images. Keep the originals in a separate branch if desired. Do not claim automatic reduced-motion support.

## 6. Theme & customization

| Token | Value | Purpose |
| :--- | :--- | :--- |
| Obsidian canvas | `#070b14` | Main background |
| Mainframe panel | `#0d1117` | Terminal and processor surfaces |
| Electric cyan | `#00f5d4` | Core identity, PCB signals |
| Hyper magenta | `#ff007f` | Secondary telemetry, accents |
| Cyber violet | `#7b2cbf` | Halo and spectrum bridge |
| Neural gold | `#ffd60a` | Achievement emphasis |
| Matrix emerald | `#00ff87` | Agent flow and status accents |
| Primary text | `#e6edf3` | Readable content |
| Secondary text | `#9aaec7` | Supporting labels |

**Identity:** edit the README and SVG text nodes. Do not move a `viewBox` or shrink it to fit longer text; adjust font size or layout while retaining safe margins. Replace every username in widget URLs, raw asset URLs and workflow `github_user_name` / `user` inputs when adapting for another account.

**Palette:** SVG values are intentionally explicit so each file is independently portable. Search and replace a color across all six files, README widget query parameters, and snake workflow palettes. Preview every asset after changing text or color.

**Projects:** add only confirmed public repository URLs. The supplied README links to the actual username’s repository index instead of guessing FreightShield/BAT/RESQNET repository slugs. No email address or social handle beyond GitHub was supplied.

**Agent roles:** the exact five-agent count is factual from the brief; numbered labels and topology are illustrative. Replace labels only with confirmed project roles. Keep the disclaimer if the visual remains conceptual.

**External widgets:** typing, stats, streaks, icons and shields are optional enhancements. Essential information is in local Markdown and local SVGs. Capsule-render is deliberately not added: the custom hero and footer already fill its role without duplicating remote banners. If desired, add a documented capsule-render image separately rather than replacing the custom assets.

## 7. Failure recovery

- **Local SVG missing:** check case-sensitive relative filenames and whether the wrapping ZIP folder was mistakenly uploaded.
- **Snake returns 404:** run Snake; confirm both files on `output` and inspect the publish step. Ensure branch policies allow creating/updating that branch.
- **Metrics returns 404:** inspect whether the job was skipped, failed to read API data, or failed to publish. Add/renew the token, verify action policy, then run manually. Do not store fake statistics as a fallback.
- **Publishing denied:** check job permissions, organization policy and branch protections for `output` / `metrics-output`. These are generated branches, not the default profile branch. Do not disable protections on unrelated branches.
- **Stale image:** check the raw branch file first. Allow GitHub image-proxy caching to clear; an intentional version query on the README image URL can help refresh a changed source.
- **Stats/streak card unavailable:** check the service status and account URL. Remove the optional image or self-host the upstream service following its own instructions. The local profile remains useful without it.
- **Animations appear static:** verify the SVG is embedded as an image, not raw HTML; test the asset directly in a supporting browser; retain the readable static fallback.

## 8. Verification and maintenance

Before delivery: inspect the exact ten-file tree; parse all SVGs as XML; verify local IDs, fragment references, animation elements and absence of active scripts/remote resources; rasterize and inspect every custom SVG; parse both workflows and cross-check their action input names against pinned action metadata; check all local README links and generated-branch filename contracts; inspect the ZIP entries and exclude `.git`, dependencies, credentials, build caches and temporary tools.

These checks do **not** execute GitHub Actions, authenticate your account, verify third-party widget uptime, validate GitHub’s final image proxy, or confirm the factual achievements independently. Do those checks after installing the package. Validate the real profile on desktop and mobile, including the external widgets.

Monthly: inspect workflow failures and token expiry; review upstream action security updates; update verified projects/achievements; keep skill claims current; remove unused widgets. If storing outputs indefinitely, monitor generated-branch history; changing history retention should be a deliberate choice.

## 9. Upstream references

- Profile README: https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme
- Workflow syntax: https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions
- Token permissions: https://docs.github.com/en/actions/security-for-github-actions/security-guides/automatic-token-authentication
- Contribution snake: https://github.com/Platane/snk
- Metrics configuration: https://github.com/lowlighter/metrics
- Asset branch publisher: https://github.com/crazy-max/ghaction-github-pages
- GitHub stats: https://github.com/anuraghazra/github-readme-stats
- Streak stats: https://github.com/DenverCoder1/github-readme-streak-stats
- Typing SVG: https://github.com/DenverCoder1/readme-typing-svg
- Skill icons: https://skillicons.dev
- Badges: https://shields.io

Upstream documentation controls service behavior. Recheck it when a service or action changes.
