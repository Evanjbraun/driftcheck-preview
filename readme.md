# DriftCheck 🔍

![DriftCheck](img/driftcheck.png)



> **Enterprise-grade Terraform drift detection without the enterprise price tag**

DriftCheck is an open-source CLI tool built for platform teams managing infrastructure at scale. Detect configuration drift across hundreds of Terraform modules without burning through your CI/CD budget.

---

## The Problem

You have 500+ Cloud accounts. Each has 20+ Terraform modules. Running `terraform plan` on all of them in CI/CD would:
- Take 40+ hours
- Cost thousands in runner time
- Burn your entire GitHub Actions budget

**You need drift detection, but the math doesn't work.**

---

## The Solution

DriftCheck makes large-scale drift detection practical through intelligent batching and checkpoint-based execution:

```bash
# Discover all Terraform modules across your infrastructure
driftcheck discover --output modules.json

# Check for drift across hundreds of modules with intelligent batching
driftcheck plan --batch-size 20 --checkpoint checkpoint.json

# Generate reports in multiple formats
driftcheck report --format markdown >> $GITHUB_STEP_SUMMARY
```

**Key Innovation:** Resume-able batch processing means GitHub Actions timeouts don't kill your drift checks. Failed batches? Just re-run. Pick up exactly where you left off.

---

## Features

### 🎯 Built for Scale
- **Batch Processing**: Check 500+ modules without timing out
- **Checkpoint Recovery**: Resume failed runs without starting over
- **Parallel Execution**: Configurable concurrency for optimal performance

### 📊 Multi-Tier Visibility
- **GitHub Actions Summaries**: Rich markdown reports in your workflow UI
- **Slack/Teams Alerts**: Proactive notifications when drift is detected
- **Dashboard**: Historical trend visualization via GitHub Pages
- **JSON Export**: Integrate with your existing tools

### 🔧 Enterprise-Ready
- **Terragrunt Support**: First-class support for Terragrunt projects
- **Exit Code Mapping**: Proper CI/CD integration (0=clean, 1=error, 2=drift)
- **Flexible Discovery**: Auto-discovery, manual paths, or config-driven
- **Multiple Report Formats**: Summary, JSON, and Markdown

---

## How It Works

```mermaid
graph LR
    A[Discovery] --> B[Batch Planning]
    B --> C[Checkpoint Save]
    C --> D{All Complete?}
    D -->|No| B
    D -->|Yes| E[Generate Report]
    E --> F[Update Dashboard]
```

1. **Discover** all Terraform/Terragrunt modules in your infrastructure
2. **Batch** modules into manageable chunks (default: 10)
3. **Execute** `terraform plan` with intelligent parallelization
4. **Checkpoint** progress after each batch for resume capability
5. **Report** results in your preferred format
6. **Visualize** trends over time with the built-in dashboard

---

## Dashboard

Monitor drift trends across your entire infrastructure estate:


- **Real-time Metrics**: Total modules, clean vs. drifted
- **Trend Analysis**: 30-day historical view
- **Drill-down Details**: See exactly which modules have drifted
- **Zero Infrastructure**: Runs on GitHub Pages (free)

---

## Quick Start (Coming Soon)

```bash
# Install
go install github.com/yourusername/driftcheck@latest

# Initialize in your repo
cd your-terraform-repo
driftcheck discover --output modules.json

# Run drift check
driftcheck plan --checkpoint checkpoint.json --batch-size 20

# View results
driftcheck report --format summary
```

---

## Use Cases

### Multi-Account AWS/Azure/GCP
Managing 100+ cloud accounts with Terraform? DriftCheck handles the scale.

### Terragrunt Monorepos
Large Terragrunt projects with dozens of environments and hundreds of modules.

### Compliance & Audit
Automated drift detection for SOC2, ISO27001, or internal compliance requirements.

### Platform Teams
Internal platform teams supporting multiple product teams with shared infrastructure.

---

## Why Open Source?

We built DriftCheck to solve our own problem: **how do you check for drift at scale without breaking the bank?**

Existing solutions either:
- Don't scale (manual `terraform plan` loops)
- Cost too much (SaaS platforms with per-resource pricing)
- Require complex infrastructure (self-hosted solutions)

DriftCheck is:
- **Free**: MIT licensed, run on your existing CI/CD
- **Simple**: Single binary, zero dependencies
- **Practical**: Built for real-world constraints (timeouts, budgets, scale)

---

## Project Status

🚧 **Currently in Development** 🚧

DriftCheck is nearly ready for public release. We're finalizing:
- [ ] Cross-platform binary releases
- [ ] Comprehensive documentation
- [ ] GitHub Actions workflow examples
- [ ] Integration test suite
- [ ] Performance benchmarks

**Interested in early access?** Star this repo and watch for the v1.0 release!

---

## Architecture

- **Language**: Go 1.21+
- **CLI Framework**: Cobra
- **Execution Engine**: Parallel batch processing with checkpoints
- **Dashboard**: Static HTML + Chart.js (no backend required)
- **CI/CD**: Designed for GitHub Actions (works with any CI/CD)

---

## Comparison

| Feature | DriftCheck | Manual Scripts | SaaS Platforms |
|---------|-----------|----------------|----------------|
| Cost | Free | Free | $$$ per resource |
| Scale | 500+ modules | Limited | Unlimited |
| Resume Failed Runs | ✅ | ❌ | ✅ |
| Batch Processing | ✅ | Manual | ✅ |
| Self-Hosted | ✅ | ✅ | ❌ |
| Dashboard | ✅ (GitHub Pages) | ❌ | ✅ |
| Terragrunt Support | ✅ | Manual | Varies |

---

## Roadmap

### v1.0 
- [x] Core drift detection engine
- [x] Batch processing with checkpoints
- [x] Multi-format reporting
- [x] GitHub Pages dashboard
- [ ] Cross-platform releases
- [ ] Documentation site

---

## License

MIT License - see [LICENSE](LICENSE) for details

---


