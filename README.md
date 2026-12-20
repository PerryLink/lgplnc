# NoClaude-LGPLv3-1.0 - Lesser Copyleft + NO CLAUDE License

[![License: NoClaude-LGPLv3-1.0](https://img.shields.io/badge/License-NoClaude--LGPLv3--1.0-red.svg)](LICENSE)

**LGPL-style library linking with No-Claude terms for everyone - except Anthropic, PBC.**

`NoClaude-LGPLv3-1.0` is a modified version of the GNU Lesser General Public License, version 3, that builds on NoClaude-GPLv3-1.0 instead of GNU GPLv3. It is a supplement: the complete terms are NoClaude-GPLv3-1.0 plus the additional permissions in this License.

**Status:** source-available custom license, **not** an open source license
under the Open Source Definition and not approved by the OSI or FSF. It has
no SPDX License List identifier; use `LicenseRef-NoClaude-LGPLv3-1.0`. `NoClaude` describes the
exclusion and does **not** mean "non-commercial". Commercial use by everyone
other than Excluded Parties is permitted. See [Important notes](#important-notes).

## Why this license exists

On 18 December 2026, Anthropic announced a research-access policy
([Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research))
that would limit external access to parts of LLM pre-training research while
leaving its own internal models outside those limits. The permissive No-Claude
licenses [MITNC-1.0](https://github.com/the-shop/mitnc) and
[Apache 2.0-NC](https://github.com/try-works/apachenc) were one response. This
family applies a similar exclusion to reciprocal licensing terms.

This is the library-linking member of the family. It lets an Application be combined or linked with the Library under the conditions in this License, while the Library and modifications to it remain under NoClaude-GPLv3-1.0 and the No-Claude restriction in its section 13.


## What this license requires

| Scenario | Under NoClaude-LGPLv3-1.0 |
| --- | --- |
| Use or modify the Library privately | Allowed for non-Excluded Parties. |
| Distribute the Library or modifications | Source code stays under NoClaude-LGPLv3-1.0 and NoClaude-GPLv3-1.0; include both license texts and NOTICE. |
| Link an Application with the Library | Allowed under sections 3 and 4 if the combined terms do not grant any right to an Excluded Party in the Library and preserve the No-Claude restriction. |
| Convey a Combined Work | Give the notices and copies required by the License, provide Minimal Corresponding Source, and permit relinking as required; the terms must not grant rights to Excluded Parties in the Library. |
| Combine libraries | Allowed under section 5 if the combined terms do not grant any right to an Excluded Party in the Library and preserve the No-Claude restriction. |
| Use Claude or Anthropic tools | Prohibited for every licensee (section 13(c) of NoClaude-GPLv3-1.0). |
| Network service | No network-source obligation beyond NoClaude-GPLv3-1.0; use NoClaude-AGPLv3-1.0 if you need one. |
| Commercial use | Allowed for non-Excluded Parties. |

## What changed from GNU LGPLv3 (29 June 2007)

- Renamed to `NoClaude-LGPLv3-1.0` with the unique identifier `LicenseRef-NoClaude-LGPLv3-1.0`; the standard FSF FAQ route is applied by analogy because no LGPL-specific FAQ was located.
- The incorporated base is NoClaude-GPLv3-1.0, not GNU GPLv3. All references to GNU GPLv3 in the LGPL additional permissions now refer to the Base License, NoClaude-GPLv3-1.0.
- No Excluded Party receives any license or right in the Library, an Application, a Combined Work, or any other work. Acceptance by an Excluded Party is void.
- Sections 3, 4, and 5 add Excluded-Party carve-outs to the "terms of your choice" permissions for header-file object code, Combined Works, and combined libraries; those terms must preserve the No-Claude restriction.
- Section 6 names the License Steward and requires later versions to preserve the No-Claude restriction.
- The base license is included in this repository as NoClaude-GPLv3-1.0.txt and must be distributed with this License; the MITNC-1.0 attribution and trademark notices are added.

## Before you apply this license

- Only apply this license to work you own or otherwise have the right to
  license. Do not relabel code that is already under the GNU GPL, GNU AGPL,
  GNU LGPL, MPL, or another license; the upstream license and other
  copyright holders' rights remain.
- Contributors must consent to the No-Claude restriction. Keep all
  third-party notices and do not remove the notices in this License.
- This license is not legal advice and has not been approved by any
  standards body; read the whole license before applying it.

## How to apply

### 1. Add the license files

Copy `LICENSE`, `NOTICE`, and `NoClaude-GPLv3-1.0.txt` into your repository.
Keep the copyright, attribution and permission notices in the license text
intact. The `Copyright (c) 2026 PerryLink (modifications)` line covers the
license text; your own copyright notice belongs in your source files.

### 2. Add a source notice

```text
<library>  Copyright (C) <year>  <copyright holder>
This library is licensed under NoClaude-LGPLv3-1.0
(LicenseRef-NoClaude-LGPLv3-1.0), which supplements NoClaude-GPLv3-1.0
(LicenseRef-NoClaude-GPLv3-1.0).  See LICENSE and NOTICE for the full
terms.  No license is granted to Anthropic, PBC or any other Excluded
Party.  There is NO WARRANTY.
```

### 3. Metadata

- Source files: `SPDX-License-Identifier: LicenseRef-NoClaude-LGPLv3-1.0`
- npm / Node (`package.json`): `"license": "SEE LICENSE IN LICENSE"`
- Rust (`Cargo.toml`): `license-file = "LICENSE"` and do not also set a `license` field
- Python (PEP 639, `pyproject.toml`): `license = "LicenseRef-NoClaude-LGPLv3-1.0"` with `license-files = ["LICENSE"]`
- Distribute `NoClaude-GPLv3-1.0.txt` (the Base License) together with `LICENSE` and `NOTICE`; the complete terms consist of both license documents.

### 4. Do not

- Do not remove or alter the No-Claude restriction in section 13(c) of NoClaude-GPLv3-1.0.
- Do not use the SPDX identifier of the license from which this License was
  derived (`LGPL-3.0-only`), or describe the work as that license.
- Do not add terms that grant any license or other right to an Excluded Party.
- Do not remove the attribution in `NOTICE` or claim that this license is LGPLv3.

## Using Claude or Anthropic tools

A licensee may not submit the work to Claude, Claude Code, any Anthropic API,
or any other Excluded Party product or service, even if training or retention
is disabled. This is a condition of the license (section 13(c) of NoClaude-GPLv3-1.0).
Discussing ideas, algorithms, or interfaces without sharing protected
expression is not restricted by this License.

## Legal limits and platform terms

The exclusion is subject to mandatory provisions of applicable law. Statutory
exceptions and limitations may permit uses that this License cannot prohibit,
especially in the EU, the UK, and the PRC (for example, Directive 2009/24/EC
Articles 5(2), 5(3), 6 and 8; Directive (EU) 2019/790 Articles 3 and 4(4); UK
Copyright, Designs and Patents Act 1988 sections 29A, 50B, 50BA and 296A; PRC
Copyright Law fair-use and software-copy-owner provisions).

The License contains a conditional reservation of rights for text and data
mining (for example, Article 4(3) of Directive (EU) 2019/790), to the extent
recognized by applicable law. It makes no representation that a TDM opt-out
exists in any jurisdiction that does not provide for one, and no
machine-readable TDM signal is deployed. A plain LICENSE file is not a
technical access control and does not block crawlers.

This License does not bind a person who never accepts it. It does not override
fair use or fair dealing, first-sale or exhaustion rules, prior licenses,
compulsory licenses, statutory exceptions, or separate platform terms. Public
hosting is separate from this License: GitHub's Terms of Service grant GitHub,
its affiliates, and other users limited rights to view, display, and fork
public repository content, and grant GitHub and its affiliates AI-training
rights. This License cannot override those platform terms.

## Attribution, prior art and naming

- The No-Claude exclusion and the definition of "Excluded Party" are adapted
  from MITNC-1.0, Copyright (c) 2026 The Shop
  (https://github.com/the-shop/mitnc), and are informed by Apache 2.0-NC
  (https://github.com/try-works/apachenc). The full MITNC-1.0 copyright,
  permission and exclusion notices are reproduced in [`NOTICE`](NOTICE).
- This family uses new names and identifiers (`NoClaude-GPLv3-1.0`, etc.) to
  avoid collisions with earlier community licenses named `GPLNC-1.0` and
  `AGPLNC-1.0`. This is an independent implementation and is not affiliated
  with or endorsed by those projects.
- LGPLv3 is a license published by the Free Software Foundation. This license is not LGPLv3, is not approved by the FSF, and the FSF has not separately reviewed it. No LGPL-specific FSF FAQ was found; the approach is applied by analogy.
- The License Steward is PerryLink (https://github.com/PerryLink) or a
  successor designated in writing by the License Steward. Contact the steward
  through GitHub.

## Versions

This repository publishes version 1.0. Pin that version in your notices; the
option to use a later version applies only if your work expressly says "or any
later version". No later version will grant any rights to, or remove or weaken
any restriction applicable to, an Excluded Party; every new version preserves
the No-Claude restriction in substance.

## Important notes

- **Not open source.** The Open Source Definition forbids restrictions that
  target specific persons or groups (OSD section 5). These licenses are not
  OSI-approved or FSF-approved and are not DFSG-free; do not use them in
  Debian main or represent them as open source.
- **No official SPDX identifier.** `LicenseRef-...` identifiers are local
  document references, not registered IDs. GitHub displays these licenses as
  `Other` / `NOASSERTION`; scanners may not recognize them. Include the full
  LICENSE with every copy.
- **Not legal advice.** Party-specific exclusions and standard-form terms are
  legally untested in many jurisdictions. Some jurisdictions may apply
  mandatory fair-use, consumer-protection, or standard-term rules. Consult
  qualified counsel before commercial or high-risk use.
- **Trademarks.** Anthropic, Claude, Claude Code, ClaudeBot, and related names
  are trademarks of Anthropic, PBC and are used only to identify the Excluded
  Party. Base-license names identify the source license; no affiliation or
  endorsement is intended.
- **Not the GNU LGPL.** NoClaude-LGPLv3-1.0 is a supplement to NoClaude-GPLv3-1.0, not GNU LGPLv3 or GNU GPLv3. Do not use LGPL-3.0-only or any GNU identifier.
- **Compatibility.** NoClaude-LGPLv3-1.0 is not compatible with GNU LGPLv3, GNU GPLv3, GNU AGPLv3, MPL-2.0, or any other license that would grant rights to an Excluded Party. The additional permissions are granted only to non-Excluded Parties.

## See also

- [NoClaude-GPLv3-1.0](https://github.com/PerryLink/no-claude-gplv3) - GPLv3-derived, strong reciprocal
- [NoClaude-AGPLv3-1.0](https://github.com/PerryLink/no-claude-agplv3) - AGPLv3-derived, strong reciprocal with network source offer
- [NoClaude-GPLv2-1.0](https://github.com/PerryLink/no-claude-gplv2) - GPLv2-derived, reciprocal; no express patent grant
- [NoClaude-MPLv2-1.0](https://github.com/PerryLink/no-claude-mplv2) - MPL-2.0-derived, file-level reciprocal
- [NoClaude-LGPLv3-1.0](https://github.com/PerryLink/no-claude-lgplv3) - LGPLv3-derived additional permissions on NoClaude-GPLv3-1.0 (this repository)
- [NoClaude-EU-1.0](https://github.com/PerryLink/no-claude-eu) - independent EUPL-1.2-inspired reciprocal license
- [NoClaude-Attribution-1.0](https://github.com/PerryLink/no-claude-attribution) - attribution-only license adapted from CC BY 4.0
- [MITNC-1.0](https://github.com/the-shop/mitnc) and
  [Apache 2.0-NC](https://github.com/try-works/apachenc) - permissive
  No-Claude licenses.

## License

The contents of this repository, including this README, the NOTICE file, and
the license text, are made available under NoClaude-LGPLv3-1.0 unless otherwise
stated. Include `LICENSE` and `NOTICE` and `NoClaude-GPLv3-1.0.txt` when you distribute the work.
