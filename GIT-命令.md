1、检出分支

git checkout -b 分支名 源分支(远程分支加上origin/前缀)

```
git checkout -b feature-push-new-branch origin/feature-test-checkout-from-remote
```

2、推送本地分支	

```
1、从本地检出分支
git checkout -b 分支名 源分支(本地分支名)   
2、推送本地分支到远程
git push -u --set-upstream-to HEAD origin[/远程分支名]
```

