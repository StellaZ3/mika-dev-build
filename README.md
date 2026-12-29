# mika-dev-build

主人自用：每天自动拉 [wangzan101/Mika](https://github.com/wangzan101/Mika) 最新 release，套 `patches/` 里的本地改动，编 `com.wangzan101.mika.dev` 并发布到本仓库 Releases。
手机上 Mika → 关于 → 检查更新 即可安装。

- 0001 Fish 语气标签
- 0002 免费报名不算下单、未看命令输出不压缩
- 0004 Jev 选句快判
- 0005 检查更新改走本仓库

补丁套不上时 Actions 运行会失败（GitHub 发邮件），改好补丁后手动 Run workflow 即可。
