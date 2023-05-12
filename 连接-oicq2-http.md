Stapxs QQ Lite 优先支持 oicq2.0 版本作为 QQ Bot 的后端服务。

由于 oicq2.0 暂时没有 http 服务后端程序，我委托了另一位帮助制作了 oicq2-http 的修改版本，非常感谢他（超大声），你可以在 [这个仓库](https://github.com/Tim-Paik/oicq-http2) 下载它。（别忘了顺手给个 ⭐）

## 准备工作

在开始运行服务前，请确认你的设备已经安装了 `yarn` 以用于运行，在终端（cmd、powershell、zsh 等）运行 `yarn -v` 来确认安装。如果你不知道 yarn 是什么，建议自己搜索安装方式，这并不麻烦。

如果一切没问题，那么将终端转到 oicq 的目录下，开始运行 Bot 服务。

## 启动服务
### 更新依赖
运行 `yarn` 指令， yarn 将会为仓库进行初始化安装运行所需要的依赖：
![yarn](https://github.com/Stapxs/Stapxs-QQ-Lite-2.0/blob/main/README/yarn.png)

### 配置设置文件
在 oicq 的目录下有一个示例的设置文件 `config.json`，你可以修改它来配置相关设置，你需要保证使用 Websocket 的选项是打开的，并且为了安全性需要设置连接密钥：
![config](https://github.com/Stapxs/Stapxs-QQ-Lite-2.0/blob/main/README/config.png)

完成修改后把它放置到用户目录下的 `.oicq` 文件夹里，Windows 用户应该为：`C://User/[name]/.oicq`，Linux 用户则是：`/home/[name]/.oicq`，如果文件夹不存在请自行创建。

### 启动服务
准备工作都完成了。下面回到终端，运行指令 `yarn start [QQ]` 启动服务：
![run](https://github.com/Stapxs/Stapxs-QQ-Lite-2.0/blob/main/README/run.png)

如果没什么问题的话， oicq-http2 应该会像上面这样完成启动，就快完成了！

## 连接服务
回到应用页面，输入地址和密钥连接服务，大功告成！
![connect](https://github.com/Stapxs/Stapxs-QQ-Lite-2.0/blob/main/README/connect.png)
![connect](https://github.com/Stapxs/Stapxs-QQ-Lite-2.0/blob/main/README/home.png)

## 补充：使用 Docker 部署 oicq2-http
因为我自己服务器上有个 Docker，为了方便管理就搓了个 Dockerfile 自己用 emmm
虽然我相信既然你都用 Docker 了你应该会用的 ——

所以我只是告诉你我写了 Dockerfile 你可以在 oicq2-http 的仓库里看见（