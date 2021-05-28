# Rubirai Wiki

欢迎来到 Rubirai wiki！

<sub>Currently, the English version of this documentation is not planned to have.</sub>

## 关于 Rubirai

Rubirai 是 [mirai-api-http][mirai-api-http] 插件的 Ruby 类库。它实现了这个插件的大多数接口，并且提供了事件、消息类型。Rubirai 还提供了可阻塞的事件监听机制（通过每一段时间调用获取消息的接口）。

## 文档

[Ruby Doc][doc]

由于语法规定，Ruby 注释中不允许使用非 ASCII 字符，所以文档只有英语，中文文档就看 Wiki 啦。

## 快速入门

详情请见[快速入门](./快速入门)。

也可以看一些[例子][examples]。

## API 接口

API 接口名称有的和 mirai-api-http 的接口名称略微不同，并且遵循 Ruby 格式规范 [rubocop][rubocop]，所有方法、字段名使用蛇形命名法。调用的时候要好好用到代码提示哦。


[mirai-api-http]: https://github.com/project-mirai/mirai-api-http
[rubocop]: https://github.com/rubocop/rubocop
[doc]: https://rebuild.moe/rubirai
[examples]: https://github.com/Shimogawa/rubirai/tree/dev/examples

