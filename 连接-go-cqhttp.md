~~~
文档暂未更新，不确保正常可用
~~~

Stapxs QQ Lite 2.0 在 `2.1.8` 版本支持了连接 go-cqhttp 使用，由于兼容内容和使用方式略微繁杂，所以单独写了文档便于阅读。

文档对应版本：`2.1.8`
参考 go-cqhttp 版本：`v1.0.0-rc4`

## 兼容差异
下面为在连接到 go-cqhttp 时的功能差异：
- 不支持显示回复消息，回复消息将以正常消息显示。（不便于在现有基础上改，可能会做）
- 合并转发消息没有预览样式，因为 go-cqhttp 返回的不是 xml 消息。
- 不支持获取收藏表情，缺少相关 API。
- 不支持精华消息，缺少相关 API。
- 不支持群资料下的公告和文件，缺少用于代理请求腾讯接口的 API。
- 不支持显示 At 详情，缺少用于代理请求腾讯接口的 API。

## 加载历史消息
目前版本的 go-cqhttp 不支持加载历史版本，功能暂未合并（[Mrs4s/go-cqhttp#1742](https://github.com/Mrs4s/go-cqhttp/pull/1742)），所以目前需要自行构建此 pr 来使用加载历史消息的功能。
### MongoDB 和构建工具
由于此功能只实现了 MongoDB，你需要安装它 …… 安装和初始化 MongoDB 的部分请自行解决。同时你需要安装 go 来进行构建。
### 构建 go-cqhttp
克隆仓库进行构建准备，打开 `main.go` 启用 MongoDB 支持：

![图片](https://user-images.githubusercontent.com/42486439/210716764-a51cb68e-ae8e-4e38-b99d-c5d0e9b8735e.png)

进行构建 …… 构建不会有任何输出，构建完成的可执行文件将直接输出在项目目录中：

![图片](https://user-images.githubusercontent.com/42486439/210717322-c045b3ab-eddd-4964-82de-288ef54dc58f.png)
![图片](https://user-images.githubusercontent.com/42486439/210718695-55d68daa-9830-4709-8a9c-a55ebfd22a31.png)

修改 go-cqhttp 设置，配置连接 MongoDB：
![图片](https://user-images.githubusercontent.com/42486439/210719010-a2db4c8b-f953-4882-8ddd-ef0baad635ad.png)
