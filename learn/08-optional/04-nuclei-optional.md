---
last_verified: 2026-12-05
tool_version: v3.11.1
sources:
  - https://github.com/projectdiscovery/nuclei/releases/tag/v3.11.1
  - https://docs.projectdiscovery.io/opensource/nuclei/install
  - https://github.com/projectdiscovery/nuclei
---

# Template-based scanning with Nuclei

In the previous lesson you scanned the sample app's dependencies and container image with Snyk and compared its findings with Dependabot and Trivy. Nuclei takes a different angle: instead of scanning packages, it runs YAML templates — each one a single check — against the running app itself and reports what matches. This lesson shows you how to run one template against the app you already have running and how to read each result so you can tell a real finding from a false positive.

## What you'll learn

- Run Nuclei templates against the running app and explain each result
- Install Nuclei and confirm the version
- Save matches to a file and break down a result (template id, target URL, matched snippet, severity)

## Before you start

- [Scan the running app with ZAP](../03-shift-left/13-zap-baseline.md) — you already start the sample app on a reachable URL there; reuse that running app as the nuclei target.
- [Dependency and container scanning with Snyk](03-snyk-optional.md) — the previous lesson; Snyk's CLI scans are the comparison point for nuclei's template-based scans.
- [Nuclei — quick primer](../../nuclei/notes/0000-primer-nuclei.md) — what Nuclei is and how templates match a response; read this first if you have not used Nuclei.
- `nuclei` installed. Confirm it with `nuclei --version`.

## Walkthrough

1. Install Nuclei and confirm the version.

   ```bash
   nuclei --version
   ```

   You should see: `v3.11.1` (the current release, dated 08 Aug 2026). If nuclei is not on your PATH, install it: `brew install nuclei`, `go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest` (building from source needs Go >= 1.27.3), or `docker pull projectdiscovery/nuclei:latest`.

2. Start the sample app on a reachable URL.

   ```bash
   docker run -d --name sample-app -p 8080:8080 <your-sample-app-image>
   ```

   You should see: the container running and `curl http://127.0.0.1:8080` returning the app's home page.

3. Run one template against the running app and save the matches.

   ```bash
   nuclei -u http://127.0.0.1:8080 \
     -t nuclei/configs/2026-10-15-minimal-scan-template.yaml \
     -o nuclei-out/first-result.txt
   ```

   Run this from the kit root so the template path resolves. The kit's minimal template (`id: first-hello-check`, severity `info`) looks for the word "Example" on the page — point it at a practice page you control that contains that word, or expect "no matches" if it does not, which is itself a valid, explainable result. You should see: matches written to `nuclei-out/first-result.txt`, with one result block per match naming the template id, the target URL, the matched snippet, and the severity.

4. Explain each result.

   Open `nuclei-out/first-result.txt` and read one result block: the `template-id` tells you which check fired, `host` is the URL scanned, `matched-at` shows where the match landed, and `info.severity` rates the finding. Re-check any finding by hand (curl the URL, inspect the response) before treating it as a real issue. Nuclei can also emit JSONL (`-j`/`-jsonl`), SARIF (`-se`/`-sarif-export`), or JSON (`-je`/`-json-export`) instead of plain text, so the same result feeds CI, a SIEM, or a dashboard.

## Exercise

On your own, run nuclei against your own running build of the sample app with one template of your choosing — the kit's minimal template or a community template — and save the matches to `nuclei-out/exercise-result.txt`. For every finding in the file, write down: the template id, the target URL, the matched snippet, and the severity, then decide whether it is a real issue or a false positive for your app. Do not paste the output into the lesson file.

## Check your work

```bash
test -f nuclei-out/first-result.txt && echo "result file present"
```
Expected: `result file present`.

And open `nuclei-out/first-result.txt`: you should see either a result block with template id `first-hello-check`, target `http://127.0.0.1:8080`, matched snippet, and severity `info`, or a clean "no matches" result — and you can name which of the two you got and why.

## Common mistakes

- Scanning a host you do not own — off the table. Use a throwaway local page you control so the blast radius stays at zero.
- The first run downloads templates into your home directory and assumes network, so it can look like a hang. Use one local template (as above) instead of pulling the whole collection.
- Treating every match as a blocker — explain each result (template id, matched snippet, severity) before deciding it is a real finding.

## Next

[IaC scanning with Terrascan](../../00_index/learning-path.md)
