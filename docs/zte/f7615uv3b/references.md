# 公开参考资料

以下仅列公开项目、技术文档和论坛资料。

## 工具与源码

- [starofys/zte-telnet](https://github.com/starofys/zte-telnet)：原版工具源码。
- [核对版本 cmd/zte.go](https://github.com/starofys/zte-telnet/blob/ff834b6da84b0168665f269745e6a444d126c4a0/cmd/zte.go)：原版参数、认证流程和临时凭据输出。
- [核对版本 go.mod](https://github.com/starofys/zte-telnet/blob/ff834b6da84b0168665f269745e6a444d126c4a0/go.mod)：Go 版本要求。
- [PR #1](https://github.com/starofys/zte-telnet/pull/1)：另一种认证载荷实现，结果见仓库内单独记录。
- [shilch/macchanger](https://github.com/shilch/macchanger)：macOS MAC 修改与恢复命令。
- [Homebrew macchanger](https://formulae.brew.sh/formula/macchanger)：安装信息。
- [Homebrew 安装说明](https://docs.brew.sh/Installation)：准备包管理工具。

## 设备与插件资料

- [F7615UV3b / P1N16 同型号操作记录](https://www.right.com.cn/forum/thread-8446949-2-1.html)：恢复出厂路径和 TelnetCfg 字段参考，不能代替对实际设备的核对。
- [中兴 G7615 联通版关闭插件与容器](https://www.right.com.cn/forum/thread-8498844-1-1.html)：ufw 启动入口替换方案来源。原帖机型与内核记录不同，本仓库另列本机验证边界。
- [Linux OverlayFS](https://docs.kernel.org/filesystems/overlayfs.html)：可写层、合并视图、权限与 copy-up 的通用机制。

论坛帖子和工具可能更新。复现时保留版本、原状态与可恢复路径，区分来源作者的描述、仓库设备记录和读者自己的验证。
