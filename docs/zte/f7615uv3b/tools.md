# 工具来源与 macOS 编译

本仓库不附带第三方可执行文件。下列命令用于在自己的 Mac 上获取公开源码并编译。

## 原版 zte-telnet

上游：[starofys/zte-telnet](https://github.com/starofys/zte-telnet)。

教程核对的固定提交：`ff834b6da84b0168665f269745e6a444d126c4a0`。该版本的 go.mod 声明 Go 1.25；使用满足该要求的 Go 工具链。

在 Mac 终端执行：

```bash
brew install go
git clone https://github.com/starofys/zte-telnet.git
cd zte-telnet
git checkout --detach ff834b6da84b0168665f269745e6a444d126c4a0
CGO_ENABLED=0 go build -trimpath -o go_build_zte_go ./cmd
./go_build_zte_go -h
```

这会为当前 Mac 架构构建程序。进入主教程前，将程序放到便于操作的目录，并在该目录打开终端。自行编译的文件哈希会受 Go 版本、构建参数等影响，不能要求它与其他人提供的二进制哈希相同。

原版命令参数为：

```text
-addr       HTTP 管理地址，例如 http://192.168.1.1:80
-mac        电脑实际使用的网卡 MAC
-username   工厂模式认证用户名
-password   工厂模式认证密码
```

该版本没有固化参数；请参照 [Telnet 教程](telnet-macos.md) 在成功登录后处理固化。

## macchanger 与 Telnet 客户端

公开来源：[shilch/macchanger](https://github.com/shilch/macchanger)、[Homebrew macchanger](https://formulae.brew.sh/formula/macchanger)。

```bash
brew install macchanger telnet
```

macchanger 使用 `-m` 设置当前 MAC，`-p` 恢复硬件地址。是否实际生效取决于网卡与驱动，必须再查看系统接口信息；参数本身不会保证修改成功。

## PR 变体

PR #1 的参数和默认认证凭据与原版不同。本机记录只得到一次未定位原因的 HTTP 401，不作为推荐替换版，详见 [测试记录](pr1-notes.md)。

工具后续版本可能改变行为；更新后重新核对帮助和源码，不按文件名认定版本。
