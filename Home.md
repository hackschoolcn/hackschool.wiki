Welcome to the hackschool wiki!

# 开发规则 - Git

* 每天开发新功能前，使用 `git pull origin develop` 更新自己本地的 `develop` 分支
* 从已更新的 `develop` 分支上使用 `git checkout -b [NewBranch]` 基于 `develop` 建立出新的开发分支进行开发

* 每天下午 4:00 推送分支前，先再次使用 `git pull origin develop` 更新自己本地的 `develop` 分支
* 然后在自己本地上使用 `git rebase` 尝试与更新后的 `develop` 分支合并
* 在本地解决各种出现的冲突问题后再 `git push origin [Branch]` 推送分支到 Github 上，并建立 Pull Request，Base 选择 develop
* Pull Request 必须显示是 Able to Merge 的绿色按钮，否则该 Pull Request 会被拒绝

# 开发用帐号

* 使用 `rake db:reset` 可以建立模拟数据，生成课前作业的所有章节
* 使用 `rails s` 开启服务器，即可浏览 localhost:3000 测试程序
* Admin : admin@gmail.com / 123456
* user : user1@gmail.com ~ user10@gmail.com / 123456
* 小组内成员请登陆 [Tower](https://tower.im/projects/4662ebd7b07a498cb4ec0b17acf8c318/) 查看组长分配的项目任务

# Model 关系图 - 实时更新
![](http://imageshack.com/a/img923/9595/hoDMSm.jpg)