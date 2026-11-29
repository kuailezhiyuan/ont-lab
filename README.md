# 光猫折腾笔记

**ont-lab** · 记录不同品牌、型号光猫的配置、维护与折腾过程，整理能复现的操作方法、实测结果和恢复步骤。

## 设备目录

### 中兴 ZTE

- **[F7615UV3b-G-C](docs/zte/f7615uv3b/README.md)**：联通固件 `V3.0.0P1N16`，包含 macOS 网卡 MAC 修改、临时 Telnet、Telnet 固化，以及 ufw / CuInform 插件管理。

后续设备按 `docs/品牌/型号/` 增加，每个型号单独记录固件与验证范围。

## 当前教程

- [Mac 修改 MAC、临时 Telnet 与固化](docs/zte/f7615uv3b/telnet-macos.md)
- [ufw / CuInform 插件查看、停用与恢复](docs/zte/f7615uv3b/plugins.md)
- [设备与验证记录](docs/zte/f7615uv3b/validation.md)
- [工具源码与自行编译](docs/zte/f7615uv3b/tools.md)
- [认证算法 PR 测试记录](docs/zte/f7615uv3b/pr1-notes.md)
- [公开参考资料](docs/zte/f7615uv3b/references.md)

## 资料组织

```text
ont-lab/
├── README.md
├── NOTICE.md
├── .gitignore
└── docs/
    └── zte/
        └── f7615uv3b/
            ├── README.md
            ├── telnet-macos.md
            ├── plugins.md
            ├── validation.md
            ├── tools.md
            ├── pr1-notes.md
            └── references.md
```

## 阅读和补充

每个型号的资料独立维护，操作前对照完整型号、运营商模板、固件、字段与路径。区分“只读核对”“已修改”“已重启验证”和“尚未验证”，同时记录撤销方法与业务验证范围。

资料中使用的地址和账号示例，以实际设备状态为准。恢复出厂、重启、修改插件权限等操作按对应教程单独执行。Telnet 管理访问限制在可信 LAN。

这里收录文档与公开来源链接。补充资料前移除个人配置、SN、LOID、PON 密码、宽带账号、个性化密钥、私人对话链接和原始身份信息。第三方工具通过上游源码链接和构建说明获取。

来源、第三方归属与文档许可状态见 [NOTICE](NOTICE.md)。
