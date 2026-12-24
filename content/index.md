---
title: Shared docs
---

```base
filters:
  and:
    - file.inFolder("shared")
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
