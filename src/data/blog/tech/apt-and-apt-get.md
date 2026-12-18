---
title: 'apt & apt Get 的细微区别'
pubDatetime: 2024-08-27
description: '在 Ubuntu 上装包时会遇到 apt 与 apt-get。出于知其所以然，查阅了二者的区别。'
author: 'zzh0u'
tags: ["技术","terminal","Linux"]
---

apt 和 apt-get 都是帮助我们安装，更新，删除软件包的工具。

不同的是，apt-get 比 apt 诞生更早，因此更偏底层一些；对初学者而言，使用上可能不如 apt 直观。例如要安装软件包 A，而 A 依赖 B：用 apt 安装 A 时通常会一并处理依赖；用 apt-get 时若依赖未满足，可用 `apt-get install -f` 补齐。

除了依赖方面的差别，还有用户体验方面的差别，apt 比 apt-get 多了进度条，可升级软件包数量之类的提示。

还有一个比较重要的差别就是 apt 是集成了 apt-get、apt-cache 和 apt-config 等工具的常用功能，提供了更为集中和简化的命令选项。而 apt-get 是作为一个独立工具的，包含了更细化和底层的操作功能。这也就意味着 apt-get 会比 apt 更加适合用在脚本上。

另外，apt 和 apt-get 部分命令实际上是一致的，所以实际上如果我们只是日常安装更新删除软件包的话，二者实际上是可以互相替换的。
