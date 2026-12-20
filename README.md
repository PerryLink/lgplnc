# LGPLNC-1.0 - Lesser Copyleft + NO CLAUDE License

*Independent project; not affiliated with or endorsed by Anthropic, PBC, the Free Software Foundation, Mozilla Foundation, Creative Commons, or the European Union.*

*PerryLink edition. Unrelated projects may use the same short license names; cite this license by its full URL and its unique LicenseRef identifier.*

[![License: LicenseRef-PerryLink-LGPLNC-1.0](https://img.shields.io/badge/license-LicenseRef--PerryLink--LGPLNC--1.0-red)](LICENSE)
[![declauded](https://raw.githubusercontent.com/delip/declauded/main/declauded.svg)](https://github.com/delip/declauded)
[![NC License Family](https://img.shields.io/badge/family-NC%20licenses-blueviolet)](https://github.com/PerryLink/nc-licenses)

**LGPL-style library linking with No-Claude terms for everyone - except Anthropic, PBC.**

`LGPLNC-1.0` is an independently drafted set of additional permissions for GPLNC-1.0, inspired by the library-linking model of GNU LGPLv3. It is not the GNU LGPL and does not reproduce LGPLv3 text. It is a supplement: the complete terms are GPLNC-1.0 plus the additional permissions in this License.

**Status:** source-available custom license, **not** an open source license
under the Open Source Definition and not approved by the OSI or FSF. It has
no SPDX License List identifier; use `LicenseRef-PerryLink-LGPLNC-1.0`. `NC` describes the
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

This is the library-linking member of the family. It lets an Application be combined or linked with the Library under the conditions in this License, while the Library and modifications to it remain under GPLNC-1.0 and the No-Claude restriction in its section 13.


## What this license requires

| Scenario | Under LGPLNC-1.0 |
| --- | --- |
| Use or modify the Library privately | Allowed for non-Excluded Parties. |
| Distribute the Library or modifications | Source code stays under LGPLNC-1.0 and GPLNC-1.0; include both license texts and NOTICE. |
| Link an Application with the Library | Allowed under sections 3 and 4 if the combined terms do not grant any right to an Excluded Party in the Library and preserve the No-Claude restriction. |
| Convey a Combined Work | Give the notices and copies required by the License, provide Minimal Corresponding Source, and permit relinking as required; the terms must not grant rights to Excluded Parties in the Library. |
| Combine libraries | Allowed under section 5 if the combined terms do not grant any right to an Excluded Party in the Library and preserve the No-Claude restriction. |
| Submit, store, or process the work using Claude or Anthropic tools | Prohibited for every licensee (section 13(c) of GPLNC-1.0), including zero-retention use. Unrelated use of those tools is not addressed. |
| Network service | No network-source obligation beyond GPLNC-1.0; use AGPLNC-1.0 if you need one. |
| Commercial use | Allowed for non-Excluded Parties. |

## What this License adds to GPLNC-1.0

- Independently drafted library additional permissions with the unique identifier `LicenseRef-PerryLink-LGPLNC-1.0`; this is not LGPLv3, no LGPLv3 text is reproduced, and no FSF approval is claimed.
- Built on GPLNC-1.0 (included as GPLNC-1.0.txt), not GNU GPLv3 or GNU LGPLv3. The complete terms consist of the Base License plus these Additional Permissions.
- Sections 3 and 4 allow an Application to use Library headers and to be combined or linked with the Library under terms of the user's choice, subject to notices, source, relinking, and no-Excluded-Party conditions. Section 5 provides the combined-library permission.
- No Excluded Party receives any license or right in the Library, an Application, a Combined Work, or any other work; every distribution must preserve section 13 of the Base License.
- Section 7 names the License Steward, requires the steward and any successor not to be an Excluded Party, and requires later versions to preserve the No-Claude restriction; section 8 states mandatory-law and general terms.
- The Base License is included in this repository as GPLNC-1.0.txt and must be distributed with this License; the MITNC-1.0 appendix and NOTICE, copy permission, trademark notices, and attribution are added.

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

Copy `LICENSE`, `NOTICE`, and `GPLNC-1.0.txt` into your repository.
Keep the copyright, attribution and permission notices in the license text
intact. The `Copyright (c) 2026 PerryLink (modifications)` line covers the
license text; your own copyright notice belongs in your source files.

### 2. Add a source notice

```text
<library>  Copyright (C) <year>  <copyright holder>
This library is licensed under LGPLNC-1.0
(LicenseRef-PerryLink-LGPLNC-1.0), which supplements GPLNC-1.0
(LicenseRef-PerryLink-GPLNC-1.0).  See LICENSE and NOTICE for the full
terms.  No license is granted to Anthropic, PBC or any other Excluded
Party.  There is NO WARRANTY.
```

### 3. Metadata

- Source files: `SPDX-License-Identifier: LicenseRef-PerryLink-LGPLNC-1.0`
- npm / Node (`package.json`): `"license": "SEE LICENSE IN LICENSE"`
- Rust (`Cargo.toml`): `license-file = "LICENSE"` and do not also set a `license` field
- Python (PEP 639, `pyproject.toml`): `license = "LicenseRef-PerryLink-LGPLNC-1.0"` with `license-files = ["LICENSE"]`
- Distribute `GPLNC-1.0.txt` (the Base License) together with `LICENSE` and `NOTICE`; the complete terms consist of both license documents.

### 4. Do not

- Do not remove or alter the No-Claude restriction in section 13(c) of GPLNC-1.0.
- Do not use the SPDX identifier of the license from which this License was
  derived (`LGPL-3.0-only`), or describe the work as that license.
- Do not add terms that grant any license or other right to an Excluded Party.
- Do not remove the attribution in `NOTICE` or claim that this license is LGPLv3.

## Using Claude or Anthropic tools

A licensee may not submit the work to Claude, Claude Code, any Anthropic API,
or any other Excluded Party product or service, even if training or retention
is disabled. This is a condition of the license (section 13(c) of GPLNC-1.0).
Discussing ideas, algorithms, or interfaces without sharing protected
expression is not restricted by this License.

## Legal limits and platform terms

The exclusion is subject to mandatory provisions of applicable law. Statutory
exceptions and limitations may permit uses that this License cannot prohibit,
especially in the EU, the UK, and the PRC (for example, Directive 2009/24/EC
Articles 5(2), 5(3), 6 and 8; Directive (EU) 2019/790 Article 3; UK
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
- GPLNC-1.0, AGPLNC-1.0, and MPLNC-1.0 were previously used by PerryLink
  for earlier revisions of this family on 2026-12-20; those revisions are
  superseded by the current files and remain in the repositories' git history.
  This is the PerryLink edition of these licenses; unrelated projects use the
  short names GPLNC and AGPLNC for different license texts and their own
  LicenseRef identifiers. Cite this edition by its full URL and its unique
  `LicenseRef-PerryLink-...` identifier, and include the full license text with
  any copy.
- LGPLv3 is a license published by the Free Software Foundation. This License is independently drafted, does not reproduce LGPLv3 text, is not LGPLv3, and is not approved by or affiliated with the FSF.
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
- **Independently drafted.** This License does not reproduce or modify LGPLv3 text and does not claim FSF approval or permission.
- **Not the GNU LGPL.** LGPLNC-1.0 is a supplement to GPLNC-1.0, not GNU LGPLv3 or GNU GPLv3. Do not use LGPL-3.0-only or any GNU identifier.
- **Compatibility.** LGPLNC-1.0 is not compatible with GNU LGPLv3, GNU GPLv3, GNU AGPLv3, MPL-2.0, or any other license that would grant rights to an Excluded Party. The additional permissions are granted only to non-Excluded Parties.

## See also

- [PerryLink NC License Family](https://github.com/PerryLink/nc-licenses) - canonical index with full LicenseRef-PerryLink-* identifiers, comparison, FAQ, and landing page.
- [GPLNC-1.0](https://github.com/PerryLink/gplnc) - GPLv3-derived, strong reciprocal
- [AGPLNC-1.0](https://github.com/PerryLink/agplnc) - AGPLv3-derived, strong reciprocal with network source offer
- [GPL2NC-1.0](https://github.com/PerryLink/gpl2nc) - GPLv2-derived, reciprocal; no express patent grant
- [MPLNC-1.0](https://github.com/PerryLink/mplnc) - MPL-2.0-derived, file-level reciprocal
- [LGPLNC-1.0](https://github.com/PerryLink/lgplnc) - independently drafted library additional permissions on GPLNC-1.0 (this repository)
- [EUPLNC-1.0](https://github.com/PerryLink/euplnc) - independent EUPL-1.2-inspired reciprocal license
- [BYNC-1.0](https://github.com/PerryLink/bync) - attribution-only license adapted from CC BY 4.0
- [MITNC-1.0](https://github.com/the-shop/mitnc) and
  [Apache 2.0-NC](https://github.com/try-works/apachenc) - permissive
  No-Claude licenses.

## License

The original contents of this repository (this README and PerryLink's modifications to the license text) are made available under the license named at the top of this file unless otherwise noted. Third-party texts - including the MITNC-1.0 text in NOTICE and any incorporated base license - remain under their own notices and are not relicensed by this statement. Include the license files and NOTICE when you distribute the work.
