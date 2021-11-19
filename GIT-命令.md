## 1、检出分支

git checkout -b 分支名 源分支(远程分支加上origin/前缀)

```
git checkout -b feature-push-new-branch origin/feature-test-checkout-from-remote
```

## 2、推送本地分支	

```
1、从本地检出分支
git checkout -b 分支名 源分支(本地分支名)   
2、推送本地分支到远程
git push -u --set-upstream-to HEAD origin[/远程分支名]
```

## 3、回滚提交

### 	3.1 私人分支回滚	

```
git reflog 找到要回滚的commit_id
git reset --hard commit_id 本地回滚
git push -f 强推到远程
```

### 	3.2 公共分支回滚

​	公共分支最好不用git reset，以免弄丢其他人的提交，使用git revert 。

​	git revert 命令意思是撤销某次提交。它会产生一个新的提交，虽然代码回退了，但是版本依然是向前的，所以，当你用revert回退之后，所有人pull之后，他们的代码也自动的回退了

```git
git revert HEAD           //撤销最近一次提交
git revert HEAD~1         //撤销上上次的提交，注意：数字从0开始
git revert 0ffaacc        //撤销0ffaacc这次提交
```

​	1、revert 是撤销一次提交，所以后面的commit id是你需要回滚到的版本的前一次提交。
​	2、使用revert HEAD是撤销最近的一次提交，如果你最近一次提交是用revert命令产生的，那么你再执行一次，就相当于撤销了上次的撤销操作，换句话说，你连续执行两次revert HEAD命令，就跟没执行是一样的。
​	3、使用revert HEAD~1 表示撤销最近2次提交，这个数字是从0开始的，如果你之前撤销过产生了commi id，那么也会计算在内的。
​	4、如果使用 revert 撤销的不是最近一次提交，那么一定会有代码冲突，需要你合并代码，合并代码只需要把当前的代码全部去掉，保留之前版本的代码就可以了。

### 	3.3 错误提交间隔过长

​		这个时候，可以使用简单粗暴的办法，直接从那个错误的提交的前一次拉取一份代码放到其他目录，然后将master代码全部删除，把那份新代码方进去，然后提交