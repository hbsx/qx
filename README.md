# Quantumult X · GitHub Raw 重写

当 GitHub Raw 下载慢、同一份公开文件通过 jsDelivr 可以打开时，这条规则会让经过 Quantumult X（圈 X）重写的请求改从 jsDelivr 下载。仓库只提供重写规则，不包含分流、节点或个人配置。

**如果只有 QX 更新订阅失败，先试直接订阅 CDN 地址。** 这种方式不依赖重写或证书。需要让 Safari 等应用自动跳转时，再启用下面的重写。

## 订阅地址

在 QX 的「重写 → 引用」中二选一。已有同名资源时编辑原条目，避免重复添加。

**jsDelivr（Raw 访问不稳定时使用）**

```text
https://cdn.jsdelivr.net/gh/hbsx/qx@main/GitHub-CDN.conf
```

**GitHub Raw（源文件）**

```text
https://raw.githubusercontent.com/hbsx/qx/main/GitHub-CDN.conf
```

## 在圈 X 中启用自动跳转

1. 打开设置，进入「重写 → 引用」，点右上角「＋」。不同版本的菜单名称可能略有差异。
2. 粘贴上方的一个地址，标签可填 `GitHub CDN`。文件使用 QX 原生格式，关闭资源解析器，保存并启用引用。
3. 在重写资源列表中更新这一项，确认能看到一条 `302` 规则。若以前在本地手写过相同规则，先停用重复项。
4. 打开重写。HTTPS 跳转还需要启用 MitM，并在设备上信任自己生成的 QX 证书。只想更换订阅地址时可跳过这一步。
5. [规则文件](./GitHub-CDN.conf) 已声明 `hostname = raw.githubusercontent.com`。通常无需再修改本地配置。若手动合并，只把域名追加到已有的 `hostname`，用英文逗号分隔，点号前不要加反斜杠。

> **隐私提示**　只用于公开资源。规则无法判断仓库是否私有，也无法检查请求是否通过请求头携带凭据。jsDelivr 会收到匹配的仓库名和文件路径。使用私有仓库、敏感路径或带认证的请求前，请停用这条规则。不要安装他人提供的根证书。

## 检查是否生效

**第一步，测试浏览器。** 启用后在 Safari 打开 [本仓库的 README 原文](https://raw.githubusercontent.com/hbsx/qx/main/README.md)。若请求经过重写并跟随跳转，最终地址应为下方地址。也可在 QX 网络活动中查找这两个域名。

```text
https://cdn.jsdelivr.net/gh/hbsx/qx@main/README.md
```

**第二步，测试 QX 下载。** 在「重写 → 引用」中单独更新之前报错的资源，检查更新时间和无效子资源数量。浏览器跳转成功只说明该次请求命中了规则。QX 自身的下载可能绕过本机重写。

| 现象 | 下一步 |
| --- | --- |
| Safari 打开原文，没有跳转 | 检查重写和 MitM 是否启用、证书是否受信任，以及链接是否符合下方匹配范围。 |
| 浏览器能跳转，QX 仍更新失败 | 直接把失败项的订阅地址换成 CDN 地址，再单独更新。 |
| 主文件能更新，仍有无效子资源 | 打开该资源的详情，逐条查找失败的脚本地址。更换主文件地址不会自动改写文件里面的绝对链接。 |
| 返回 404 | 对照源文件检查仓库名、分支和文件路径，特别注意大小写。 |
| CDN 内容比源文件旧 | 对比两端文件内容。CDN 可能有缓存，急需新版本时先停用重写，再使用 Raw 地址。 |

## 手动转换其他公开订阅

保留用户名、仓库名和文件路径，将分支从路径中移到仓库名后的 `@` 位置。例如：

```text
https://raw.githubusercontent.com/owner/repo/main/rules/demo.conf
https://cdn.jsdelivr.net/gh/owner/repo@main/rules/demo.conf
```

规则只处理 `raw.githubusercontent.com` 的 HTTPS 链接，分支限 `main` 和 `master`。带查询参数、其他分支、标签、提交哈希、GitHub 网页和 Release 下载均不在匹配范围内。规则不改变节点或代理策略。

## 停用与恢复

在「重写 → 引用」中停用 `GitHub CDN`。如果曾手动修改其他订阅的地址，请分别改回原地址。仅在确认没有其他规则使用时，移除自己手动添加的 `raw.githubusercontent.com`，保留其他域名。

参考 [Quantumult X 官方配置示例](https://github.com/crossutility/Quantumult-X/blob/master/sample.conf) · [jsDelivr 的 GitHub 文件用法](https://www.jsdelivr.com/features)
