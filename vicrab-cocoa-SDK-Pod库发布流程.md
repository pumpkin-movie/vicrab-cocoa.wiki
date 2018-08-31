1.更新代码Sources/vicrab/VicrabClint.m 中变量 VicrabClientVersionString 改为要发布的版本号 <br>
2.在项目根目录中,修改Vicrab.podspec文件中的  s.version  改为要发布的版本号<br>
3.把修改后的文件提交到 Github master分支<br>
4.创建对应版本号的tag =======> git tag x.x.x      x.x.x 要发布的版本号<br>
5.标签推送服务器  =======> git push --tag<br>
6.准备工作完成后 验证 pod库是否完成 =======> pod spec lint Vicrab.podspec <br>
7.验证成功后发布pod库  ========>  pod trunk push Vicrab.podspec <br>