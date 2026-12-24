---
title: Shared docs
---

## documents




```base
filters:
  and:
    - file.inFolder("shared")
    - file.ext == "md"
views:
  - type: list
    name: Documents
    order:
      - file.name
    sort:
      - property: file.name
        direction: ASC
```
