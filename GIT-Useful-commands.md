### 1. How to revert changes to particular commit ?

1) _Reset to good commit id_

$ **git reset --hard _commitId_**

```HEAD is now at cd7f84b OCO-4891: Added JUnits```

2) To check where head is pointing

**$git log --oneline**

```
cd7f84b (HEAD -> feature/OCO-4891) OCO-4891: Added JUnits
44a5d66 OCO-4891: Added JUnits
f311509 OCO-4891: Added JUnits
e7bf54e OCO-4891: resolving merge conflicts
.....
```

3) _then push changes_
$ **git push origin feature/OCO-4891 --force-with-lease**
```
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
To github.com:osttra/crds-refdata-svc.git
 + f1df7a5...cd7f84b feature/OCO-4891 -> feature/OCO-4891 (forced update)
```

