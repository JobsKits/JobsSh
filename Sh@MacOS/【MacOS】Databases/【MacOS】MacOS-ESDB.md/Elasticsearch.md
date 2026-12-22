# <span id="前言">MacOS elasticsearch</span>

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[TOC]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#jobs-toc-heading-1)
- [1、使用brew 安装 elasticsearch](#jobs-toc-heading-2)

</details>
<!-- jobs-toc:end -->

## <span id="jobs-toc-heading-1" data-jobs-toc="v2">🔥 前言</span><!-- jobs-toc:heading-end -->

> 当前总行数：39（有效行，不计空行、以 # 开头的行和代码围栏行，代码正文计入）

## <span id="jobs-toc-heading-2" data-jobs-toc="v2">1、使用`brew` 安装 `elasticsearch` <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

*相关资料*

[CSDN/Mac安装ES：elasticsearch has been deprecated，incompatible license，no bottle available!](https://blog.csdn.net/lilyssh/article/details/119646563)

**注意：brew install elasticsearch 已被弃用**

```ruby
brew install elastic/tap/elasticsearch-full
```

```bash
➜  ~ brew list elastic/tap/elasticsearch-full      
Warning: Calling plist_options is deprecated! Use service.require_root instead.
Please report this issue to the elastic/tap tap (not Homebrew/brew or Homebrew/homebrew-core), or even better, submit a PR to fix it:
  $(brew --prefix)/Library/Taps/elastic/homebrew-tap/Formula/elasticsearch-full.rb:68

$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-certgen
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-certutil
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-cli
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-croneval
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-env
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-env-from-file
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-geoip
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-keystore
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-migrate
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-node
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-plugin
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-saml-metadata
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-service-tokens
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-setup-passwords
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-shard
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-sql-cli
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-syskeygen
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/elasticsearch-users
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/x-pack-env
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/x-pack-security-env
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/bin/x-pack-watcher-env
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/homebrew.mxcl.elasticsearch-full.plist
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/libexec/bin/ (23 files)
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/libexec/jdk.app/ (432 files)
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/libexec/lib/ (45 files)
$(brew --prefix)/Cellar/elasticsearch-full/7.17.4/libexec/modules/ (418 files)
```

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>
