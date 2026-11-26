---
created: 2023-05-26T14:51
updated: 2026-11-17T17:13
share: true
---
## 10 ghi chú mới được sửa
```dataview
List dateformat(file.mtime, "d MMM") 
SORT file.mtime DESC
LIMIT 10
```

## 10 ghi chú mới được tạo
```dataview
List dateformat(file.ctime, "d MMM") 
SORT file.ctime DESC
LIMIT 10
```
