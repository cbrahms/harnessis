---
name: license-compatibility-matrix
description: "Guide to the open-source license compatibility matrix, per-license obligations, dual-licensing strategy, and SPDX identifiers. Use this skill for open-source licensing decisions, such as 'license compatibility', 'choosing a license', 'MIT', 'Apache', 'GPL', 'LGPL', 'BSD', 'dual license', 'SPDX', or 'license conflict'. Strengthens license-specialist's license analysis capabilities. Note: legal advice and generating actual license files are outside this skill's scope."
---

# License Compatibility Matrix — Open-Source License Compatibility Guide

A practical guide to choosing open-source licenses, analyzing compatibility, and resolving dependency license conflicts.

## Major License Comparison

| License | Type | Commercial Use | Disclose Modifications | Patent Protection | Network Clause |
|---------|------|---------------|-----------------------|-------------------|----------------|
| MIT | Permissive | O | X | X | X |
| Apache 2.0 | Permissive | O | X | O | X |
| BSD 2-Clause | Permissive | O | X | X | X |
| BSD 3-Clause | Permissive | O | X | X | X |
| MPL 2.0 | Weak copyleft | O | Per file | O | X |
| LGPL 2.1/3.0 | Weak copyleft | O | Library only | X | X |
| GPL 2.0/3.0 | Strong copyleft | Conditional | O (entire work) | O (v3) | X |
| AGPL 3.0 | Strong copyleft | Conditional | O (entire work) | O | O |

## Compatibility Matrix

```
Project license ↓   |  Dependency license →
                    | MIT | Apache | BSD | MPL | LGPL | GPL | AGPL
────────────────────┼─────┼────────┼─────┼─────┼──────┼─────┼──────
MIT                 | ✅  | ✅     | ✅  | ✅  | ✅   | ❌  | ❌
Apache 2.0          | ✅  | ✅     | ✅  | ✅  | ✅   | ❌  | ❌
BSD                 | ✅  | ✅     | ✅  | ✅  | ✅   | ❌  | ❌
MPL 2.0             | ✅  | ✅     | ✅  | ✅  | ✅   | ✅* | ❌
LGPL 3.0            | ✅  | ✅     | ✅  | ✅  | ✅   | ✅  | ❌
GPL 3.0             | ✅  | ✅     | ✅  | ✅  | ✅   | ✅  | ❌
AGPL 3.0            | ✅  | ✅     | ✅  | ✅  | ✅   | ✅  | ✅

✅ Compatible | ❌ Incompatible | ✅* Conditionally compatible
```

**Key rules:**
- Using a GPL dependency → the entire project falls under the GPL (viral effect)
- Using an AGPL dependency → source disclosure is required even for network services
- Apache 2.0 ↔ GPL 2.0 are incompatible (patent clause conflict)

## License Selection Decision Tree

```
Project goal
├── Want maximum adoption → MIT or Apache 2.0
│   ├── Need patent protection → Apache 2.0
│   └── Maximum simplicity → MIT
├── Want modifications disclosed (per file) → MPL 2.0
├── Library, linking allowed → LGPL 3.0
├── Want all derivatives disclosed → GPL 3.0
├── Want disclosure including SaaS → AGPL 3.0
└── Dual license (OSS + commercial) → GPL + Commercial
```

## Resolving Dependency License Conflicts

### Conflict Patterns and Resolutions

| Conflict | Problem | Resolution |
|----------|---------|-----------|
| MIT project + GPL dependency | GPL propagation | Find a replacement package or switch to GPL |
| Apache + GPL 2.0 | Patent clause incompatibility | Use the GPL 3.0 version |
| Commercial product + AGPL dependency | Source disclosure obligation | Replacement package or purchase a license |
| Mixed GPL versions | Version compatibility | Use "GPL 2.0 or later" |

### License Audit Tools

```bash
# Node.js
npx license-checker --json --production

# Python
pip-licenses --format=json --with-urls

# Go
go-licenses check ./...

# General purpose
scancode-toolkit --json-pp output.json src/
```

## SPDX License Expressions

```
# Single license
SPDX-License-Identifier: MIT

# OR (choice of either)
SPDX-License-Identifier: MIT OR Apache-2.0

# AND (comply with both licenses)
SPDX-License-Identifier: MIT AND BSD-3-Clause

# WITH (with an exception)
SPDX-License-Identifier: GPL-2.0-only WITH Classpath-exception-2.0
```

## Dual-Licensing Strategy

```
Community Edition: AGPL 3.0
├── Free to use
├── Source disclosure required when modifying + offering as a service
└── Suited to individuals/small open-source projects

Enterprise Edition: Commercial license
├── Exempt from AGPL obligations
├── Includes extra features/support
└── Targets enterprise customers

Examples: MongoDB (SSPL), Redis (RSALv2), MySQL (GPL + Commercial)
```

## License Obligation Checklist

```markdown
Check before distributing the project:
- [ ] Licenses identified for all dependencies
- [ ] License compatibility matrix verified
- [ ] All third-party licenses included in the LICENSE file
- [ ] Copyright notice (NOTICE) file written (required by Apache 2.0)
- [ ] Source disclosure prepared if using GPL dependencies
- [ ] SPDX identifiers included in source files
- [ ] License field specified in package.json/pyproject.toml
```
