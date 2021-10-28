# Rubirai Wiki

欢迎来到 Rubirai wiki！

<sub>Currently, the English version of this documentation is not planned to have.</sub>

## 关于 Rubirai

Rubirai 是 [mirai-api-http][mirai-api-http] 插件的 Ruby 类库。它实现了这个插件的大多数接口，并且提供了事件、消息类型。Rubirai 还提供了可阻塞的事件监听机制（通过每一段时间调用获取消息的接口）。

## 安装依赖

先安装 [mirai-api-http] 插件并且配置它的 `setting.yml` 文件。如果你只有一个机器人账户登录在 mirai 上，那你可以开启 `simgleMode`。

注意：你必须开启 Http Adapter。

## 引用包

`rubirai` 已经发布至 [`RubyGems`][rubirai-rubygems] 与 [`Github Packages`][rubirai-github-pkg]。

### 使用 Gemfile

注意把下面的 `[version]` 替换成你想要的版本。目前最新的版本是 [![Gem Version](https://badge.fury.io/rb/rubirai.svg)](https://rubygems.org/gems/rubirai)

当然，你可以使用（并且我推荐你使用）`bundler` 安装 gems。

#### RubyGems

```ruby
gem 'rubirai', '~> [version]'
```

#### Github Packages

```ruby
source "https://rubygems.pkg.github.com/shimogawa" do
  gem "rubirai", "~> [version]"
end
```

### 使用 `gem` 命令行

#### RubyGems

```bash
gem install rubirai --version "[version]"
```

#### Github Packages

```bash
gem install rubirai --version "[version]" --source "https://rubygems.pkg.github.com/shimogawa"
```

### 引用源代码

Bundler 提供了引用源代码的方式引用 gem 包。你可以在 `Gemfile` 中加入这行：

```ruby
gem 'rubirai', :git => 'git://github.com/Shimogawa/rubirai.git'
```

## 文档

[Ruby Doc][doc]

因为 Github Pages 在国内访问经常抽风，所以可以访问 [RubyDoc][doc-alt] 阅读。

中文文档看情况会写，但是你可以善用翻译功能。

## 快速入门

详情请见[快速入门](./快速入门)。

也可以看一些[例子][examples]。

## API 接口

API 接口名称有的和 mirai-api-http 的接口名称略微不同，并且遵循 Ruby 格式规范 [rubocop][rubocop]，所有方法、字段名使用蛇形命名法。调用的时候要好好用到代码提示哦。


[mirai-api-http]: https://github.com/project-mirai/mirai-api-http
[rubocop]: https://github.com/rubocop/rubocop
[doc]: https://rebuild.moe/rubirai
[doc-alt]: https://www.rubydoc.info/gems/rubirai
[examples]: https://github.com/Shimogawa/rubirai/tree/dev/examples
[rubirai-rubygems]: https://rubygems.org/gems/rubirai
[rubirai-github-pkg]: https://github.com/Shimogawa/rubirai/packages/816507
