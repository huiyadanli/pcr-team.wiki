# 如何获取bigfun的cookies和请求参数

打开浏览器访问 [https://www.bigfun.cn/tools/pcrteam](https://www.bigfun.cn/tools/pcrteam)，此处以Chrome为例。


点击 “公会日表” 进入公会日表页面以后，按下F12打开开发者工具，切换到 “NetWork” 选项卡。


在公会日表页面上点击任意日期


然后可以在 “NetWork” 选项卡下看到一条请求，点击请求查看详细内容。


复制 Cookie 中的内容填写到 `secrets.yml` 中的 `cookies`，复制 x-csrf-token 中的内容填写到 `secrets.yml` 中的 `csrfToken`
