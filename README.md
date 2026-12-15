# ProofGate — PoC-Verified Solidity PR Security Gate

[![ProofGate Verified](https://proofgate.argon5.com/badge/transmissions11/solmate.svg)](https://proofgate.argon5.com/audit/transmissions11/solmate)

**Cut the noise of unverified AI code-review warnings.**  
**ProofGate** audits every Solidity Pull Request using a 3-stage neuro-symbolic pipeline and **ONLY blocks a merge when our Foundry sandbox compiles and executes a passing exploit PoC (`[PASS]`) or deterministic storage-collision proof**.

- **Leakage-controlled ML/DL PR-Diff Engine:** 48 OWASP Smart Contract Top 10 (2026) features + PyTorch SE-ResNet / RandomForest / ExtraTrees ONNX ensemble (`0.9465` ROC-AUC classic, `0.7914` ROC-AUC / `0.4355` PR-AUC on untouched future Sherlock blind holdout).
- **Cross-Contract Graph Neural Network (GNN v9.0):** 46-feature contract call/data-flow graph triage + multi-agent adversarial review.
- **Native GitHub Code Scanning (SARIF 2.1.0):** Exports standard OASIS SARIF mapped to OWASP SC01–SC06.
- **Zero Data Retention:** Ephemeral workspaces deleted immediately upon audit completion. Customer code is never used for training.

> **Honest scope note:** only an *executed* exploit PoC (`[PASS]`) or a deterministic storage-collision proof blocks a merge. Heuristic/advisory findings are non-blocking and can include false positives. Benchmarks are measured on held-out historical data and are not a guarantee on your code.

---

## Quick Start (10 Lines of YAML)

Create `.github/workflows/proofgate.yml` in your Solidity repository:

```yaml
name: ProofGate Security Gate

on:
  pull_request:
    paths:
      - "**/*.sol"

permissions:
  contents: read
  security-events: write
  pull-requests: write

jobs:
  solidity-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run ProofGate PoC-Verified Audit
        id: proofgate
        uses: brayne0/proofgate-action@v1
        with:
          # Optional for public repos; required for Starter/Pro private repos
          api_key: ${{ secrets.PROOFGATE_API_KEY }}
          fail_on_proven: "true"

      - name: Upload SARIF 2.1.0 to GitHub Code Scanning
        uses: github/codeql-action/upload-sarif@v4
        if: always()
        with:
          sarif_file: ${{ steps.proofgate.outputs.sarif_file }}
          category: proofgate-solidity
```

---

## Embed Your Live README Security Badge

Add a dynamically updated ProofGate badge linked to your public Security Scorecard:

```markdown
[![ProofGate](https://proofgate.argon5.com/badge/YOUR_ORG/YOUR_REPO.svg)](https://proofgate.argon5.com/audit/YOUR_ORG/YOUR_REPO)
```

---

## Inputs & Outputs

| Input | Default | Description |
|---|---|---|
| `api_key` | `""` | Bearer API key (`pg_live_...`) for Starter/Pro plans & private repos (free tier works on public repos with no key). |
| `fail_on_proven` | `"true"` | Exit non-zero **only** when an execution-verified exploit (`[PASS]` PoC) is proven. |
| `sarif_output` | `"proofgate.sarif"` | File path for generated SARIF 2.1.0 report. |
| `api_url` | `https://proofgate.argon5.com` | ProofGate endpoint URL. |

| Output | Description |
|---|---|
| `job_id` | Unique ProofGate audit job ID. |
| `report_url` | Direct URL to HTML Security Scorecard & downloadable Markdown/PoC. |
| `proven_count` | Number of execution-proven exploits (`0` = verified pass). |
| `sarif_file` | Path to SARIF 2.1.0 file ready for `upload-sarif@v4`. |

---

## Pricing & Live Demo

- **Free / Open Source:** 3 public repo/PR audits per month + SARIF + README Badge — [Try Free Now](https://proofgate.argon5.com/)
- **Starter Team (`$299/mo`):** 30 PR audits/month, GitHub Webhook gate, Foundry PoCs — instant USDC checkout on Base (`<$0.01` gas), Arbitrum, or Ethereum.
- **Pro Protocol (`$799/mo`):** 120 PR audits/month, 5-chain Mainnet-Fork PoCs, custom stateful invariant fuzzing, private repo API key.
- **Pre-Launch Single Audit Pass ($49 one-time):** 1 deep PR/repo audit + Foundry Mainnet-Fork PoC.
