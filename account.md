# Sanjel账号使用办法

## 获取密码

1. 管理员申领一个账号，发放给开发人员,以我个人为例：`Qiufeng Tao: qiufeng_msr@sanjel.com - https://keepersecurity.com/vault/share/#cQrkYZcnUtufMh8PkJRwb9MrlmGrLHO_qIPGTUPRUkw`,其中，`qiufeng_msr@sanjel.com`为邮箱账号，而后面的地址是一个保存密码的地方。
1. 在手机上安装微软的`Microsoft Authenticator`应用，用于手机验证。如果是案卓手机，要确保安装了`Google Play Store`应用商店(至少小米手机是如此),否则后面的验证环节将会不成功。
1. 在电脑上打开vpn.并保证可以正常使用，此一步我个人没有测试不使用vpn行不行。手机上我个人测试过是不必要使用vpn，但是也推荐最好要打开vpn。
1. 先打开管理员发放给到的用户名和密码，打开后点击黄色按钮`Reveal`查看用户名和密码。

## 修改密码

1. 打开<https://m365.cloud.microsoft/>，点击`Sign in`，输入用户名和密码，点击`Next`。
1. 点击`Next`后，使用手机扫描页面的二维码，我在这一步失败了，因为当时手机没有安装`Google Play Store`应用商店,就失败了。
1. 不要尝试在手机上通过用户名和密码添加账户，因为那样跟扫二维码的效果是一样的。
1. 手机上打开`Authenticator`应用，点击`+`，点击`Scan Barcode`，扫描二维码，后续内容应该就完成了，因为我是在手机上完成的，所以这一步不很确定。
1. 在手机上上打开`Authenticator`应用,找到`Sanjel Energy Services Inc.`,点击这一顶，打开详情。
1. 点击`Manage`下的`Change password`，会打开一个浏览器页面，按提示在上面完成密码修改。在此过程中，当出现一个两位数数字时，需要切换回`Authenticator`应用,会自动弹出是否允许的提示，输入浏览器页面上的两位数字，点击`Allow`，浏览器页面会自动跳转到下一步。
1. 按提示修改完密码即可，需要注意的事，密码要求比较严格，需要同时有大小写字母和数字的组合，特殊字符可以没有。


## 登录验证

<https://outlook.office.com/mail/> 是一个office365账户自带的邮箱，可以用来验证是否登录成功。

1. 打开vpn
1. 在浏览器上打开这个网址
1. 输入用户名和密码，点击`Next`
1. 打开手机应用`Authenticator`，输入页面上显示的数字，点击`Allow`
1. 登录成功，进入邮箱界面

## 远程虚拟机访问

1. 打开vpn
1. 在浏览器上打开<https://learn.microsoft.com/en-us/previous-versions/remote-desktop-client/connect-windows-cloud-services?tabs=windows-msrdc-msi>并下载对应的客户端应用
1. 安装并打开客户端应用，输入Sanjel的用户名和修改过的密码即可登录。
1. 对于Linux环境或者不想安装客户端的，可以使用浏览器远程访问，打开<https://client.wvd.microsoft.com/arm/webclient/>
1. 首次登录需要创建按提示创建`Windows App`,非首次登录直接打开应用即可.
1. 进入时需要设置`In Session Settings`，能勾选的都勾选上，我没有勾选`Printer`，因为我大概率用不到打印机。
1. 至此，就可以正常使用远程桌面了。
