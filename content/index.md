---
title: Shared docs
---

```base
filters:
  and:
    - file.inFolder("shared/documents")
    - file.ext == "md"
    - file.name != "index"
formulas:
  section: if(file.folder == "shared", "Other", file.folder.split("/")[1])
properties:
  formula.section:
    displayName: Section
views:
  - type: list
    name: Documents
    groupBy:
      property: formula.section
      direction: ASC
    order:
      - file.name
    sort:
      - property: formula.section
        direction: ASC
      - property: file.name
        direction: ASC
```

- <a href="shared/documents/summary.pdf" target="_blank">Petition signature summary (PDF)</a>
- <a href="static/compass31_overview.html" target="_blank">RECOVER pediatric cohort data query</a>
- <a href="static/organizations.html" target="_blank">Network – organizations</a>
- <a href="static/recover-network.html" target="_blank">RECOVER network</a>

```base
filters:
  and:
    - file.inFolder("shared")
    - '!file.inFolder("shared/documents")'
    - file.ext == "md"
    - file.name != "index"
formulas:
  section: if(file.folder == "shared", "Other", file.folder.split("/")[1])
properties:
  formula.section:
    displayName: Section
views:
  - type: list
    name: Other sections
    groupBy:
      property: formula.section
      direction: ASC
    order:
      - file.name
    sort:
      - property: formula.section
        direction: ASC
      - property: file.name
        direction: ASC
```
