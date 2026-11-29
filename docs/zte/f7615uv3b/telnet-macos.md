# F7615UV3b-G-C / N16：Mac 修改 MAC、开启临时 Telnet 与固化

更新日期：2026-11-30。

适用记录：中兴 F7615UV3b-G-C，联通版，固件 `V3.0.0P1N16`，M 系列 Mac。

示例管理地址为 `192.168.1.1`，HTTP 端口 `80`，Telnet 端口 `23`。如果设备实际地址不同，应替换所有命令中的示例地址。

本教程使用原版 `starofys/zte-telnet` 的参数，示例程序名为 `go_build_zte_go`。源码获取、固定版本编译见 [工具说明](tools.md)。工具负责临时开启；登录光猫后的 `sendcmd` 负责固化。验证范围见 [设备与验证记录](validation.md)。

## 一、先判断从哪一步开始

- **已经固化，重启后能直接登录**：直接看第八节，无须重复操作。
- **现在已经进入光猫 Telnet shell**：从第六节开始。
- **需要重新开启临时 Telnet**：按第二至第五节操作。

完整顺序：

```text
准备工具和网络 → 识别网卡、记录修改前的 MAC
→ 修改 MAC 并核实 → 开启临时 Telnet → 使用临时凭据登录
→ 修改 TelnetCfg 并保存 → 重启验证 → 插回光纤再验证
→ 恢复电脑 MAC → 日常使用固定账号登录
```

## 二、准备工具和网络

**本节命令在 Mac 终端执行。**

### 2.1 准备原版程序

先按 [工具说明](tools.md) 获取源码并编译为 `go_build_zte_go`，将程序放进容易找到的目录。此仓库不附带第三方可执行文件。

在终端输入 `cd `（后面有一个空格），把该文件夹从 Finder 拖进终端，按回车。然后执行：

```bash
pwd
ls -l ./go_build_zte_go
chmod +x ./go_build_zte_go
./go_build_zte_go -h
```

最后一条只显示帮助。原版参数应包含 `-addr`、`-mac`、`-username`、`-password`。

### 2.2 安装 Mac 上使用的工具

在电脑仍能联网时安装，已安装的可跳过：

```bash
brew install macchanger telnet
```

如果没有 Homebrew，先按 [Homebrew 官方安装说明](https://docs.brew.sh/Installation) 安装，再运行上述命令。`macchanger` 的命令以 [shilch/macchanger 官方用法](https://github.com/shilch/macchanger) 为准。

### 2.3 网线直连

将 Mac 的有线网口直接连接光猫 LAN 口，确认能打开 `http://192.168.1.1`。检查路由时，确保访问光猫走的是这块有线网卡。

优先自动获取 IP。如果无法取得地址，可在“系统设置 → 网络 → 对应以太网 → 详细信息 → TCP/IP”临时改为手动：IP `192.168.1.2`、子网掩码 `255.255.255.0`。先确认该地址没有被其他设备占用。仅访问光猫管理页不需要 DNS。完成后恢复使用 DHCP。

### 2.4 是否需要拔光纤、恢复出厂

**不是每次开启 Telnet 都要恢复出厂。** 如果当前凭据有效或 Telnet 已能登录，直接继续。

同型号论坛记录在默认凭据失效时，采用“备份业务资料 → 拔光纤 → 恢复出厂 → 未注册状态下使用 `CUAdmin/CUAdmin`”的路径。恢复出厂会影响当前业务配置；只有已保存 LOID、注册密码、宽带账号和密码、VLAN、IPTV 等恢复资料时才采用，复位操作以设备说明或管理页面提示为准。

拔光纤本身不会把密码恢复为 `CUAdmin`；恢复出厂也不保证所有地区模板都用同一个默认值。不要仅为了测试另一个程序就复位设备。

## 三、识别有线网卡并记录修改前的 MAC

**本节命令在 Mac 终端执行。尽量保持同一个终端窗口，后续变量会继续使用。**

先列出网卡名称和设备名：

```bash
networksetup -listallhardwareports
```

再查询访问光猫的接口：

```bash
route -n get 192.168.1.1
```

`interface:` 后面是本次访问使用的接口名。不要直接假设一定是 `en0`，需要和上一条命令中的以太网设备对上。

自动读取接口和当前 MAC：

```bash
zte_if=$(route -n get 192.168.1.1 | awk '/interface:/{print $2; exit}')
zte_original_mac=$(ifconfig "$zte_if" | awk '/ether /{print $2; exit}')
printf '访问光猫的接口：%s\n修改前的 MAC：%s\n' "$zte_if" "$zte_original_mac"
```

确认接口是直连光猫的以太网接口，MAC 非空。如果出现 `utun`、Wi-Fi 接口或没有 MAC，先修正连接，再重新运行这组命令。

把输出抄下来，也可保存到当前目录：

```bash
printf '接口：%s\n修改前的 MAC：%s\n' "$zte_if" "$zte_original_mac" > "mac-before-$(date +%Y%m%d-%H%M%S).txt"
```

这里记录的是修改前的当前地址；如果此前已改过 MAC，它可能不是出厂硬件地址。

## 四、修改电脑 MAC 并核实

**本节命令在 Mac 终端执行。**

本教程示例使用的地址 `00:07:29:55:35:57`：

```bash
sudo macchanger -m 00:07:29:55:35:57 "$zte_if"
```

`sudo` 提示的密码是 **Mac 登录密码**，输入无回显；不要输入光猫密码。

执行后用系统接口信息核对：

```bash
ifconfig "$zte_if" | awk '/ether /{print $2; exit}'
```

预期输出：

```text
00:07:29:55:35:57
```

**实际输出变了才算成功。** 修改可能暂时中断网络，待链路恢复后确认还能访问光猫。

读取修改后的地址，供开启工具使用：

```bash
zte_mac=$(ifconfig "$zte_if" | awk '/ether /{print $2; exit}')
printf '本次开启工具使用的 MAC：%s\n' "$zte_mac"
```

- 修改的是电脑网卡的当前地址，不是光猫 MAC。
- 仅在开启命令里写 `-mac 000729553557`，不会修改电脑网卡。
- 原版源码允许传入不同的电脑 MAC，没有把这个固定地址写死；这里使用它是为了复现既有操作记录路径。
- MAC 修改通常不跨 Mac 重启保留。接口重连后也应重新检查。

如果 `macchanger` 失败，可以在保持有线连接的情况下尝试系统命令，再检查实际值：

```bash
sudo ifconfig "$zte_if" ether 00:07:29:55:35:57
ifconfig "$zte_if" | awk '/ether /{print $2; exit}'
```

如果仍然失败，不能假定伪装已生效。网卡与驱动可能不支持修改；不要仅凭这个现象判断为 SIP 导致，也不需要为本教程关闭 SIP。你既有操作记录里先 `down` 再修改曾返回 `Network is down`，本教程不重复那组顺序。

## 五、开启并登录临时 Telnet

**本节命令在 Mac 终端执行。**

### 5.1 运行原版开启工具

确认仍位于 `go_build_zte_go` 所在目录，且前面读取的 `zte_mac` 非空：

```bash
printf 'MAC：%s\n' "$zte_mac"

./go_build_zte_go \
  -addr 'http://192.168.1.1:80' \
  -mac "$zte_mac" \
  -username 'CUAdmin' \
  -password 'CUAdmin'
```

如果已确认实际网卡 MAC 就是 `00:07:29:55:35:57`，使用固定 MAC 的一行写法是下面这样，和上面的命令二选一即可：

```bash
./go_build_zte_go -addr http://192.168.1.1 -mac 000729553557 -username CUAdmin -password CUAdmin
```

这里填写的是工厂模式认证凭据。若 `CUAdmin/CUAdmin` 已失效，应使用当前有效凭据；不要把尚未获得的临时 Telnet 凭据填到这里。

### 5.2 记录工具本次输出的临时凭据

成功输出可能形如：

```text
Telnet 临时用户名 临时密码
```

实际日志前面可能有日期时间。记录最后输出的用户名和密码，注意大小写；不要照抄本教程中的“临时用户名”中文字样，也不要公开包含密码的完整日志。

### 5.3 检查端口并登录

```bash
nc -vz -w 3 192.168.1.1 23
```

出现 `succeeded` 等成功提示后连接：

```bash
telnet 192.168.1.1 23
```

在 `Login:` 提示下输入刚才工具输出的临时用户名；在 `Password:` 下输入对应临时密码，密码输入无回显。

看到 `/ #` 或类似 shell 提示符，再执行一条只读命令确认已进入光猫：

```sh
sendcmd 1 DB p TelnetCfg
```

**能实际登录并执行命令才算成功。** 只拿到用户名密码，不代表 23 端口一定已开启。

## 六、在光猫内固化 Telnet

**从本节开始，所有 `sendcmd` 和 `reboot` 命令都在光猫 Telnet shell 中执行，不在 Mac 本机执行。**

如果已固化且重启后能登录，跳过本节，不必重复修改密码。

### 6.1 查看原配置

```sh
sendcmd 1 DB p TelnetCfg
```

把输出保存在本地，记录修改前的值。确认存在 `Row No="0"`，并核对下面要修改的字段。行号或字段和教程不同，先按实际输出核对，不能强行照抄。

### 6.2 启用 LAN 访问并设置固定账号

下面将固定用户名设为 `root`。把两处 `YOUR_TELNET_PASSWORD` 替换成你要保存的**同一个密码**，不要把占位词原样运行。使用随机字母数字组成的密码，可避免 shell 特殊字符解析问题。

例如可在另一个 **Mac 终端**运行 `openssl rand -hex 8` 生成一串 16 位十六进制字符，抄下后再回到光猫执行下面的命令。以设备实际接受的密码长度为准。

确认字段存在后逐条执行：

```sh
sendcmd 1 DB set TelnetCfg 0 Lan_Enable 1
sendcmd 1 DB set TelnetCfg 0 TS_UName root
sendcmd 1 DB set TelnetCfg 0 TS_UPwd YOUR_TELNET_PASSWORD
sendcmd 1 DB set TelnetCfg 0 TSLan_UName root
sendcmd 1 DB set TelnetCfg 0 TSLan_UPwd YOUR_TELNET_PASSWORD
```

固定密码由设备维护者自行设置并保存，本仓库不预置通用登录密码。

### 6.3 处理注册后开关及初始权限

**仅对第 6.1 步输出中确实存在的字段，执行对应命令：**

```sh
sendcmd 1 DB set TelnetCfg 0 Lan_EnableAfterOlt 1
sendcmd 1 DB set TelnetCfg 0 InitSecLvl 3
```

同型号教程将 `Lan_EnableAfterOlt` 用于注册后保持 LAN Telnet 可用，`InitSecLvl` 用于初始权限级别。字段缺失时不强行添加；出现错误应先确认实际字段和权限。

如果表中存在 `Wan_Enable`，关闭 WAN 侧访问，仅保留 LAN：

```sh
sendcmd 1 DB set TelnetCfg 0 Wan_Enable 0
```

如果表中存在 `TS_Enable` 且当前为 `0`，再启用它；没有该字段就跳过：

```sh
sendcmd 1 DB set TelnetCfg 0 TS_Enable 1
```

### 6.4 读回核对并保存

先确认修改已被接受：

```sh
sendcmd 1 DB p TelnetCfg
```

应能确认 `Lan_Enable` 为 `1`，对应用户名为 `root`，以及已修改的其他开关保持预期值。部分固件可能不显示密码明文。

若读回仍为旧值，或出现字段不存在、权限不足等错误，先停止，不靠重复保存解决。

确认后保存并再次读取：

```sh
sendcmd 1 DB save
sendcmd 1 DB p TelnetCfg
```

`DB set` 用于修改配置；`DB save` 用于保存。没有依据要求每修改一行就保存一次，关键是写入实际生效并最终保存。

### 6.5 重启光猫

若前面采用了拔光纤路径，保持光纤拔出，然后在光猫里执行：

```sh
reboot
```

连接中断属于预期现象，等光猫重新启动。若 Telnet 客户端没有自动退出，可按 `Control + ]`，在 `telnet>` 提示下输入 `quit` 回到 Mac 终端。

## 七、验证重启和插回光纤后是否保留

**本节连接命令在 Mac 终端执行。**

### 7.1 重启后直接登录

等光猫启动完成，执行：

```bash
nc -vz -w 3 192.168.1.1 23
telnet 192.168.1.1 23
```

这次**不要重新运行开启工具**，使用：

```text
用户名：root
密码：第六节实际保存的固定密码
```

临时用户名和密码不再作为这一步的验证依据。能够直接登录，才说明固化经受住了重启。

登录光猫后再核对：

```sh
sendcmd 1 DB p TelnetCfg
```

### 7.2 插回光纤后验证

如果此前拔了光纤，将其插回，按需恢复注册和业务。等业务配置下发完成后，再测试一次 `telnet 192.168.1.1 23`，使用同一个固定账号密码。

如果拔光纤重启正常、插回后失败，再检查注册策略和配置下发，不直接断定是保存失败，也不盲目禁用 `WANC 0`。

固化表示配置能保留到重启后；恢复出厂、固件升级、运营商重下发等仍可能改变它。

### 7.3 恢复 Mac 的 MAC 地址

确认固化验证完成后，先在光猫 shell 中执行：

```sh
exit
```

回到原先的 **Mac 终端**，如果第三节的变量仍在，可恢复修改前记录的地址：

```bash
printf '准备恢复的接口：%s\nMAC：%s\n' "$zte_if" "$zte_original_mac"
sudo macchanger -m "$zte_original_mac" "$zte_if"
ifconfig "$zte_if" | awk '/ether /{print $2; exit}'
```

只有接口名、地址都非空且确认为修改前的值时才执行。如果换过终端窗口，从第三节保存的 `mac-before-日期时间.txt` 读取并手动填写，不要把空变量传给修改工具。

也可按工具官方提供的方式恢复硬件地址：

```bash
sudo macchanger -p "$zte_if"
```

执行后仍以 `ifconfig` 的实际输出为准；Mac 重启通常也会恢复系统默认使用的地址。如果临时手动设过 IP，恢复 DHCP。

## 八、以后日常如何登录

固化完成后，在 Mac 上直接运行：

```bash
telnet 192.168.1.1 23
```

使用固定用户名 `root` 和实际保存的密码。日常固定账号登录通常不需要重复修改 MAC 或运行工厂模式开启工具，以设备实际访问控制为准。

要查看当前配置，在光猫里运行：

```sh
sendcmd 1 DB p TelnetCfg
```

要退出，在光猫里运行：

```sh
exit
```

如果要关闭固化的 LAN Telnet，可在仍有登录会话时执行下面的命令并保存；这会使后续访问不可用，可能断开当前会话：

```sh
sendcmd 1 DB set TelnetCfg 0 Lan_Enable 0
sendcmd 1 DB save
```

## 九、常见问题

### MAC 没有改变，或者出现 Network is down

重新确认网卡名和链路状态，查看 `ifconfig` 的实际输出。只有改成功后，才使用固定 `000729553557` 参数。网卡不支持修改时，不能把工具参数当作真实 MAC；原版也可尝试传入当前实际有线网卡 MAC，但这不保证某个固件一定接受。

### 出现 http code err 401

表示某个 HTTP 请求被拒绝，不足以单独确定原因。可能涉及工厂认证流程、实际 MAC、凭据或设备状态。先核对正在使用哪个程序、参数和网卡地址，不盲目复位。

PR 版在一条既有测试记录中返回过此错误，失败阶段没有定位，不能据此判定密码错误或原版失效，见 [PR 测试记录](pr1-notes.md)。

### 工具显示临时凭据，但 23 端口不通

检查直连关系、实际 MAC、IP 和服务状态。必须成功进入 shell 才能固化。不要把程序输出账号密码当作登录成功。

### 有登录提示，但密码不对

区分三类凭据：

- `CUAdmin/CUAdmin`：本教程开启命令使用的工厂认证凭据。
- 工具每次输出的临时用户名密码：首次登录临时 Telnet 使用。
- `root/你保存的密码`：固化后登录使用。

凭据用途不同，不能混用。Telnet 固化不会自动修改 Web 超管密码。

### 重启后连不上

首先核对地址：本机是 **`192.168.1.1:23`**。排查时区分地址错误、端口不通和认证失败，避免把地址错误误判为固化失败。

然后区分：端口不通，还是出现登录提示但认证失败；以及失败发生在拔光纤状态还是插回注册之后。按实际现象排查，不直接改走覆盖配置文件的方案。

### sendcmd 提示 command not found

先确认当前位于光猫 shell。`sendcmd` 不是 Mac 命令；Mac 终端负责运行开启工具和 Telnet 客户端，登录后才在光猫里运行它。

## 十、工具版本

原版示例程序名为 `go_build_zte_go`，参数为 `-addr`、`-mac`、`-username`、`-password`。本教程核对的源码提交为 `ff834b6da84b0168665f269745e6a444d126c4a0`。

构建方式见 [工具说明](tools.md)。PR #1 改变了参数与认证载荷，不能直接照搬本教程的开启命令，详见 [PR 测试记录](pr1-notes.md)。

## 十一、参考来源

- [原版对应提交的主程序](https://github.com/starofys/zte-telnet/blob/ff834b6da84b0168665f269745e6a444d126c4a0/cmd/zte.go)：参数、工厂认证流程及临时凭据输出。
- [同型号 F7615UV3b / P1N16 操作记录](https://www.right.com.cn/forum/thread-8446949-2-1.html)：同型号恢复出厂路径及 TelnetCfg 固化字段；不代表所有地区批次配置完全相同。
- [macchanger 官方说明](https://github.com/shilch/macchanger)：`-m` 修改地址、`-p` 恢复硬件地址。
- [Homebrew macchanger 页面](https://formulae.brew.sh/formula/macchanger)：安装方式。
