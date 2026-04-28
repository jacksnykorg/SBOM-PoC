# Demo SBOMs for Snyk SBOM monitor

This folder holds **CycloneDX 1.4** JSON files used to try **[Snyk SBOM monitor](https://github.com/snyk/cli/blob/main/help/cli-commands/sbom-monitor.md)**—continuous monitoring of open source dependencies **from an SBOM** (no application source required).

The package versions are **intentionally outdated** so findings show up clearly in demos. **Do not treat these as production baselines.**

## Files

| File | Contents |
|------|-----------|
| `monitor-example.cdx.json` | npm-heavy demo (large set of libraries). |
| `monitor-example-java.cdx.json` | Maven / JVM (`pkg:maven/...`) demo. |
| `monitor-example-mixed.cdx.json` | npm, PyPI, Go modules, and Maven in one BOM. |

## Get these files

- **Clone this repo** (after you host it on GitHub/GitLab, etc.):

  ```bash
  git clone <YOUR_REPO_URL>
  cd <repo-directory>
  ```

- **Or copy** the three `.cdx.json` files into any directory on your machine. All commands below assume your shell’s current directory is that folder.

## Prerequisites

1. **[Snyk CLI](https://docs.snyk.io/snyk-cli/install-the-snyk-cli)** installed (`snyk --version`).
2. For `sbom monitor`, the CLI must be at least **v1.1297.0** (see Snyk’s SBOM monitor docs).
3. **Authenticate** (pick one):
   - Interactive: `snyk auth`
   - CI / token: set `SNYK_TOKEN` per [Configure the Snyk CLI](https://docs.snyk.io/snyk-cli/configure-the-snyk-cli).
4. Your Snyk **organization** id or slug (`--org=...`). SBOM monitor availability follows your Snyk plan and product settings (see official docs).

## Run SBOM monitor (`--experimental`)

From the directory that contains the `.cdx.json` files, run **one command per SBOM**. Use a **different** `--remote-repo-url` for each file so Snyk shows separate targets in the UI.

```bash
# npm-heavy demo
snyk sbom monitor --experimental \
  --file=monitor-example.cdx.json \
  --remote-repo-url=https://github.com/demo/sbom-npm-demo \
  --org=<YOUR_ORG_SLUG_OR_ID>

# Maven / JVM demo
snyk sbom monitor --experimental \
  --file=monitor-example-java.cdx.json \
  --remote-repo-url=https://github.com/demo/sbom-java-demo \
  --org=<YOUR_ORG_SLUG_OR_ID>

# Mixed ecosystems demo
snyk sbom monitor --experimental \
  --file=monitor-example-mixed.cdx.json \
  --remote-repo-url=https://github.com/demo/sbom-mixed-demo \
  --org=<YOUR_ORG_SLUG_OR_ID>
```

Replace the example URLs with your own logical URLs (vendor repo, internal catalog, ticket link, etc.). Optional: add **`--target-reference=<release-or-label>`** to separate versions in the dashboard.

After a successful run, open the **Snyk web UI** → **Projects** (or your org’s project list) and find the target matching `remote-repo-url` to review issues and monitoring.

### Re-run after SBOM changes

When you replace or update an SBOM file, run the same `snyk sbom monitor --experimental ...` command again so the monitored snapshot matches the new file.

## Optional: one-shot test (no monitor snapshot)

To test the SBOM for vulnerabilities **without** creating/updating a monitored project (if your org has access):

```bash
snyk sbom test --file=monitor-example-mixed.cdx.json --org=<YOUR_ORG_SLUG_OR_ID>
```

See `snyk sbom test --help` for options and exit codes.

## Further reading

- [SBOM monitor CLI reference](https://github.com/snyk/cli/blob/main/help/cli-commands/sbom-monitor.md)
- [Snyk CLI SBOM commands](https://docs.snyk.io/developer-tools/snyk-cli/commands/sbom)

## Disclaimer

These SBOMs are for **evaluation and demonstration** only. They are not official product SBOMs from any vendor. Use your own SBOMs and agreements for production monitoring.
