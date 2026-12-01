---
name: community-health-metrics
description: "Guide to open-source project community health metrics, GitHub project configuration best practices, and contributor experience optimization. Use this skill for running an open-source community, such as 'community health', 'GitHub settings', 'issue templates', 'PR templates', 'CONTRIBUTING', 'Code of Conduct', 'contributor experience', or 'GitHub Actions CI'. Strengthens the community design capabilities of community-manager and doc-writer. Note: legal license analysis and code refactoring are outside this skill's scope."
---

# Community Health Metrics — Open-Source Community Health Guide

A framework for measuring and improving the community health of an open-source project.

## Health Metrics Framework

### Core CHAOSS Model Metrics

| Category | Metric | Measurement | Healthy Threshold |
|----------|--------|-------------|-------------------|
| **Activity** | Commit frequency | Weekly commits | > 5/week |
| **Activity** | Issue resolution time | Median issue open → close | < 7 days |
| **Activity** | PR review time | Median PR submission → first review | < 48 hours |
| **Diversity** | New contributor rate | First-time contributors per month | > 2/month |
| **Diversity** | Bus factor | Minimum people accounting for 80% of code | > 2 |
| **Inclusion** | Contributor retention | Repeat contribution rate (6 months) | > 30% |
| **Inclusion** | First PR merge time | First contribution → merge | < 1 week |

### GitHub Project Scorecard

```markdown
## Project Health Checklist

### Must-Have Files
- [ ] README.md (badges, Quick Start, installation, usage)
- [ ] LICENSE
- [ ] CONTRIBUTING.md
- [ ] CODE_OF_CONDUCT.md
- [ ] CHANGELOG.md

### GitHub Configuration
- [ ] .github/ISSUE_TEMPLATE/ (bug, feature, question)
- [ ] .github/PULL_REQUEST_TEMPLATE.md
- [ ] .github/workflows/ (CI, release)
- [ ] .github/FUNDING.yml (optional)
- [ ] .github/SECURITY.md (vulnerability reporting procedure)

### Quality Tools
- [ ] CI pipeline (test, lint, build)
- [ ] Code coverage badge
- [ ] Automated dependency updates (Dependabot/Renovate)
- [ ] Release automation (semantic-release)
```

## Issue Templates

### Bug Report

```yaml
# .github/ISSUE_TEMPLATE/bug_report.yml
name: Bug Report
description: Found a bug? Let us know.
labels: ["bug", "triage"]
body:
  - type: textarea
    id: description
    attributes:
      label: Bug description
      description: What went wrong?
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: Steps to reproduce
      description: Tell us the steps to reproduce the bug.
      value: |
        1.
        2.
        3.
  - type: textarea
    id: expected
    attributes:
      label: Expected behavior
  - type: textarea
    id: actual
    attributes:
      label: Actual behavior
  - type: input
    id: version
    attributes:
      label: Version
  - type: dropdown
    id: os
    attributes:
      label: Operating system
      options: [macOS, Windows, Linux, Other]
```

## PR Template

```markdown
<!-- .github/PULL_REQUEST_TEMPLATE.md -->
## Changes
<!-- What did you change and why? -->

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation improvement
- [ ] Refactoring
- [ ] Added tests

## Checklist
- [ ] I added/updated tests
- [ ] I updated the documentation
- [ ] I updated CHANGELOG.md
- [ ] Existing tests pass

## Related Issues
Closes #
```

## Recommended CI/CD Setup

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
jobs:
  test:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
        node-version: [18, 20, 22]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm ci
      - run: npm test
      - run: npm run lint
```

## Optimizing the Contributor Journey

```
Discovery → README → Install → Use → Report issue → First PR → Regular contributor

Optimizing each stage:
1. Discovery: SEO, social media, conferences
2. README: project understandable within 30 seconds
3. Install: 3 steps or fewer, copy-pasteable
4. Use: immediately runnable examples
5. Issues: templates lower the barrier to entry
6. First PR: "good first issue" label, mentoring
7. Regular contribution: recognition (CONTRIBUTORS.md), assigned roles
```

## First-Contributor Onboarding

```markdown
## Contributing

### Development Environment Setup
# Step 1: Fork & clone
git clone https://github.com/YOUR_ID/project.git

# Step 2: Install dependencies
npm install

# Step 3: Run tests
npm test

### Finding a Good First Issue
Look for issues labeled "good first issue".

### PR Submission Process
1. Create a branch: git checkout -b fix/issue-123
2. Make changes and confirm tests pass
3. Follow the commit message convention (Conventional Commits)
4. Submit the PR and confirm CI passes
```
