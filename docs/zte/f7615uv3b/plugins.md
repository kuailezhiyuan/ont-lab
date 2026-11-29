# F7615UV3b-G-C / N16：插件查看、停用与恢复

更新日期：2026-11-30。

本文对应中兴 `F7615UV3b-G-C`、联通固件 `V3.0.0P1N16`、内核 `5.4.196` 的设备记录。示例管理地址为 `192.168.1.1`，操作前以实际地址和固件布局为准。

本文从已能使用固定账号登录 Telnet 开始。连接准备见 [Telnet 教程](telnet-macos.md)，已验证范围与限制见 [设备与验证记录](validation.md)。

## 一、这几个项目分别在哪里

这台设备有两套独立的运行环境：

```text
光猫主系统
├─ 原厂 ufwmg 管理程序 /bin/ufwmg
│  └─ ufw：名为 ufw 的 LXC 容器
│     ├─ hpsrv
│     └─ uappd
├─ pc 等系统管理程序 → CuInformLoader
└─ CuInform 插件父进程 → CuInform-inner
```

这里的 `ufw` 是这台固件的插件容器名称，不是常见 Linux 发行版中的同名防火墙工具。

- **ufw、hpsrv、uappd**：采用关闭整个容器的方法管理。关闭容器后，里面的这两个服务一起停止。
- **CuInformLoader、CuInform-inner**：在主系统运行，关闭 ufw 不会停止它们。它们需要独立处理。
- **CuInform 父进程**：可能负责重新拉起 CuInform-inner，因此只结束 inner 一个进程通常不够。

这些名称与路径能说明部署和启动关系，不能单凭名字断定每个程序的全部功能或数据用途。停用可能影响相关的运营商插件、诊断或管理功能；设备记录只核对了当时的管理页及外网可达性，没有覆盖 IPTV、语音、Mesh 等所有业务。

## 二、本机已经验证到哪一步

本记录设备的操作及重启检查显示：

- ufw 已设为持久关闭，重启后 ufw、hpsrv、uappd 未运行；原厂 `/bin/ufwmg` 保持不变。
- CuInformLoader 与 CuInform-inner 已从 `755` 改为 `644`，并停止了相关进程。
- 随后经一次普通重启，两个文件仍为 `644`，CuInform 相关进程没有出现。
- CuInform 取消执行权限前后，程序内容的 SHA256 一致；只改了权限。
- 重启后管理页可达；外网最初出现 DNS/连接失败，后续复测恢复 HTTPS 可达。因此不能把开机初期的一次失败直接认定为插件停用造成。

**以上是历史验证状态，当前是否相同应以实际检查为准。** 若当前已符合上述状态，直接查看即可，不必重复停用或再次重启。

普通重启后保留不代表永远不会恢复：固件升级、恢复出厂、插件重装或远程下发可能改变这些文件和启动设置。

## 三、登录光猫，只读检查当前状态

### 3.1 在 Mac 终端连接

```bash
telnet 192.168.1.1 23
```

使用固定用户名 `root` 和你固化时保存的密码。已能登录时，无须重新改电脑 MAC 或运行临时 Telnet 开启工具。

### 3.2 以下命令在光猫 Telnet shell 执行

```sh
uname -srm
upgradetest getver
cat /proc/uptime
ps | grep -E '[u]fwmg|[h]psrv|[u]appd|[C]uInform'
sendcmd -pc show
```

`ps` 可看到主系统及容器的相关进程；`sendcmd -pc show` 是补充信息，不一定列出所有插件内部进程。不能把 APPID 为 0 当成通用的插件管理命令入口。

查看 ufw 入口与容器：

```sh
ls -l /usr/sbin/ufwmg /bin/ufwmg
/bin/busybox readlink /usr/sbin/ufwmg
/usr/bin/lxc-info -n ufw -P /opt/cu/framework
```

本机原厂入口是 `/usr/sbin/ufwmg -> /bin/ufwmg`。设备记录中的停用入口是 `/usr/sbin/ufwmg -> /opt/cu/apps/tt/ufwmg`，后者内容为立即退出的两行 shell 脚本。停用后 `lxc-info` 曾输出 `ufw doesn't exist`，同时相关进程消失；应结合两者判断。

查看 CuInform 文件与挂载：

```sh
ls -l /CuInform/CuInformLoader
ls -l /CuInform/bin/plugins/CuInform/files/CuInform-inner
ls -l /CuInform/bin/plugins/CuInform/files/CLI_client
grep ' /CuInform ' /proc/mounts
```

本机确认过的挂载关系：

```text
/CuInform：overlay 挂载的合并视图
lowerdir=/usr/pre_plugin/pre_CuInform_F7615UV3b
upperdir=/opt/cu/apps/CuInformUpper
workdir=/opt/cu/apps/CuInformWork
```

`/opt/cu/apps` 是持久化可写分区。通过 `/CuInform` 修改权限，会由 OverlayFS 在可写层记录修改，普通重启后重新挂载仍可保留。相关原理见 [Linux OverlayFS 文档](https://docs.kernel.org/filesystems/overlayfs.html)。

通过合并后的 `/CuInform` 路径操作；不要在挂载运行时直接改 lowerdir 或 upperdir 的内部文件。

## 四、管理 ufw、hpsrv、uappd：整组停用与恢复

**本节命令在光猫里执行。只有确认与本机记录布局一致才操作。**

### 4.1 原理和适用范围

本机启动脚本会把 `/opt/cu/apps/usrsbin` 作为可写层挂到 `/usr/sbin`，启动时的 PATH 又将 `/usr/sbin` 放在 `/bin` 前。将 `/usr/sbin/ufwmg` 指向一个立即 `exit 0` 的脚本，可屏蔽通过这个入口发起的容器启动。

这不修改原厂 `/bin/ufwmg`，恢复链接即可撤销。已有设备记录包含恢复试验，确认容器和插件能够重新运行，再重新应用停用。

此方法同时停止容器内的服务；如果想仅停 hpsrv 或 uappd 而保留容器，不应照抄本节。原帖的容器内自启项/whiteout 方法并未在这台设备的设备记录中实际应用，不把它写成本机已验证的逐项开关。

### 4.2 操作前核对并留档

```sh
ls -l /usr/sbin/ufwmg /bin/ufwmg
grep ' /usr/sbin ' /proc/mounts
grep -n 'PATH=' /etc/init.d/rcS
/bin/busybox sha256sum /bin/ufwmg
```

应确认 `/usr/sbin` 有可写 overlay，且原厂 `/bin/ufwmg` 存在、可执行。若当前链接已指向停用脚本、容器也已停止，跳过停用步骤。

首次操作时，可将当前入口与校验值记录到持久目录；该记录只建立一次，避免重复操作覆盖初始记录：

```sh
mkdir -p /opt/cu/apps/plugin-management-notes
if [ ! -e /opt/cu/apps/plugin-management-notes/ufw-before.txt ]; then
    {
        ls -l /usr/sbin/ufwmg /bin/ufwmg
        /bin/busybox readlink /usr/sbin/ufwmg
        /bin/busybox sha256sum /bin/ufwmg
    } > /opt/cu/apps/plugin-management-notes/ufw-before.txt
fi
```

### 4.3 建立停用脚本

如果下面的文件已经存在，先查看内容，不能直接覆盖不明文件：

```sh
ls -l /opt/cu/apps/tt/ufwmg
```

**仅在文件不存在时**建立：

```sh
mkdir -p /opt/cu/apps/tt
if [ ! -e /opt/cu/apps/tt/ufwmg ] && [ ! -L /opt/cu/apps/tt/ufwmg ]; then
    printf '#!/bin/sh\nexit 0\n' > /opt/cu/apps/tt/ufwmg
else
    echo '文件已存在，请先核对内容，不重复覆盖'
fi
cat /opt/cu/apps/tt/ufwmg
```

预期内容必须是：

```text
#!/bin/sh
exit 0
```

确认无误后，且 `/usr/sbin/ufwmg` 仍是前面核实过的软链接，再执行：

```sh
chmod 755 /opt/cu/apps/tt/ufwmg
ln -sf /opt/cu/apps/tt/ufwmg /usr/sbin/ufwmg
sync
/bin/busybox readlink /usr/sbin/ufwmg
```

预期指向 `/opt/cu/apps/tt/ufwmg`。脚本用 `printf` 生成，换行是 Unix LF。

**这一步只改变以后通过此入口启动的行为，不保证正在运行的容器立即退出。** 本机之前的常规停止尝试没有成功，最终通过计划内重启完成停止验证。不要为立即停止而随意杀掉 gdbus-server、pc 或整个系统管理进程。

脚本必须立即退出，不写 `sleep` 死循环；不要覆盖原厂 `/bin/ufwmg`。

### 4.4 恢复原厂入口

先确认原厂程序仍在：

```sh
ls -l /bin/ufwmg
```

确认当前 `/usr/sbin/ufwmg` 是本节停用用的软链接后，恢复：

```sh
ln -sf /bin/ufwmg /usr/sbin/ufwmg
sync
/bin/busybox readlink /usr/sbin/ufwmg
```

预期输出 `/bin/ufwmg`。停用脚本可以留在原位置，它不再被这个链接引用。

恢复入口后，系统巡检可能重新启动容器；是否立即恢复运行，需要用 `ps` 和 `lxc-info` 检查。若未恢复，等方便断网时再按第七节安排重启，不要重复启动多个管理进程。

## 五、管理 CuInformLoader、CuInform-inner：持久停用

**本节命令在光猫里执行。先改文件权限，再停止已运行进程。**

### 5.1 定义路径并核对

```sh
cu_loader=/CuInform/CuInformLoader
cu_inner=/CuInform/bin/plugins/CuInform/files/CuInform-inner
ls -l "$cu_loader" "$cu_inner"
grep ' /CuInform ' /proc/mounts
/bin/busybox sha256sum "$cu_loader" "$cu_inner"
```

本机原始权限已记录为 `755`（`-rwxr-xr-x`）；停用后的预期为 `644`（`-rw-r--r--`）。两条路径应为普通文件。如果路径、挂载关系或权限来源与记录不同，先核对，不改成猜测的路径。

可保存初始权限及内容校验值；仍只建立一次：

```sh
mkdir -p /opt/cu/apps/plugin-management-notes
if [ ! -e /opt/cu/apps/plugin-management-notes/cuinform-before.txt ]; then
    {
        ls -l "$cu_loader" "$cu_inner"
        /bin/busybox sha256sum "$cu_loader" "$cu_inner"
        grep ' /CuInform ' /proc/mounts
    } > /opt/cu/apps/plugin-management-notes/cuinform-before.txt
fi
```

如果当前已经是 `644` 且进程没有运行，无须重复执行下面的停用命令。

### 5.2 取消执行权限

确认两个路径均为普通文件，而非软链接后执行：

```sh
if [ -f "$cu_loader" ] && [ ! -L "$cu_loader" ] && [ -f "$cu_inner" ] && [ ! -L "$cu_inner" ]; then
    chmod 644 "$cu_loader" "$cu_inner" && sync
else
    echo '路径不符合本机记录，未修改'
fi
ls -l "$cu_loader" "$cu_inner"
/bin/busybox sha256sum "$cu_loader" "$cu_inner"
```

确认两个文件都变为 `-rw-r--r--`，且内容校验值与修改前一致。若一项修改失败，不继续停止进程；按第六节恢复原权限再排查。

**取消执行权限不会自动结束已运行的进程。** 还需要下一步；相关状态不是仅看权限就能判断。

`/CuInform/bin/plugins/CuInform/files/CLI_client` 在本机是指向 `CuInform-inner` 的软链接，因此该 CLI 入口也会失去执行能力。只要没有改变内容，恢复 inner 的执行权限即可同时撤销这一影响。

### 5.3 停止正在运行的插件进程

先查看：

```sh
ps | grep -E '[C]uInform'
```

记录设备实际停止了 CuInformLoader、CuInform 插件父进程和 CuInform-inner。PID 每次启动都会改变，不能照抄旧 PID。

下面这段按当前 `/proc` 中的精确进程名匹配，并再次确认可执行文件来自 `/CuInform/`，再发送正常结束信号。**只有两个文件都已取消执行权限后才会执行停止。** 这是对原记录手工核对 PID 后停止方式的整理，不是另一个独立的开机禁用机制：

```sh
cu_loader=/CuInform/CuInformLoader
cu_inner=/CuInform/bin/plugins/CuInform/files/CuInform-inner
if [ -f "$cu_loader" ] && [ -f "$cu_inner" ] && [ ! -x "$cu_loader" ] && [ ! -x "$cu_inner" ]; then
    for cu_name in CuInformLoader CuInform CuInform-inner; do
        for cu_proc in /proc/[0-9]*; do
            [ -r "$cu_proc/status" ] || continue
            grep -q "^Name:[[:space:]]*${cu_name}$" "$cu_proc/status" || continue
            cu_exe=$(/bin/busybox readlink "$cu_proc/exe" 2>/dev/null)
            case "$cu_exe" in
                /CuInform/*)
                    cu_pid=${cu_proc##*/}
                    printf '停止 %s，PID=%s\n' "$cu_name" "$cu_pid"
                    /bin/busybox kill -TERM "$cu_pid"
                    ;;
                *) printf '跳过可执行路径不符的进程：%s\n' "$cu_proc" ;;
            esac
        done
    done
else
    echo '文件不存在或仍可执行，未停止进程'
fi
```

有个别进程在检查与发信号之间自行退出时，可能出现“进程不存在”，应重新查当前状态，而不是抄旧 PID 重试。

### 5.4 不重启，先观察是否自动恢复

```sh
ps | grep -E '[C]uInform'
ls -l /CuInform/CuInformLoader /CuInform/bin/plugins/CuInform/files/CuInform-inner
```

等待约一分钟，再手动运行同样的两条检查命令。进程没有重新出现，权限仍为 `644`，才说明当前开机状态下的自动拉起已被挡住。主系统管理程序本身仍应保持运行。

此时不需要执行 `sendcmd 1 DB save`：本节改的是文件权限，使用 `sync`，不通过配置数据库保存。

## 六、恢复 CuInform

**本节命令在光猫里执行。**

恢复为这台设备在设备记录中保存的原始 `755` 权限：

```sh
cu_loader=/CuInform/CuInformLoader
cu_inner=/CuInform/bin/plugins/CuInform/files/CuInform-inner
if [ -f "$cu_loader" ] && [ ! -L "$cu_loader" ] && [ -f "$cu_inner" ] && [ ! -L "$cu_inner" ]; then
    chmod 755 "$cu_loader" "$cu_inner" && sync
else
    echo '路径不符合记录，未恢复'
fi
ls -l "$cu_loader" "$cu_inner"
/bin/busybox sha256sum "$cu_loader" "$cu_inner"
```

预期权限为 `-rwxr-xr-x`，内容校验值仍与停用前一致。这会解除本教程通过执行权限设置的禁止。

恢复执行权限不等于进程已立即启动。系统是否自动重新拉起，要另查：

```sh
ps | grep -E '[C]uInform'
```

如果没有自动恢复，等方便断网时再按第七节重启，让原来的启动链工作；不要在不了解启动参数时手工启动多个 Loader 或 inner 副本。

已有记录验证过 CuInform 的停用及跨重启保留，但没有再做恢复权限后的实际运行试验。这里给出的是按已记录原权限撤销修改的命令；恢复后仍需要检查实际进程和业务。

ufw 容器和 CuInform 相互独立：只执行本节不会恢复 ufw；若要全部恢复，还需要第四节的原厂入口恢复命令。

## 七、择时重启及重启后检查

**只在你明确准备接受短暂断网时，单独执行本节的重启命令。** 其他章节没有自动重启，也不需要为了查看状态重启。

在光猫里执行：

```sh
sync
reboot
```

等设备启动和业务注册完成，在 Mac 上重新登录：

```bash
telnet 192.168.1.1 23
```

### 7.1 停用后的检查

在光猫里执行：

```sh
cat /proc/uptime
/bin/busybox readlink /usr/sbin/ufwmg
ls -l /CuInform/CuInformLoader /CuInform/bin/plugins/CuInform/files/CuInform-inner
ps | grep -E '[u]fwmg|[h]psrv|[u]appd|[C]uInform'
/usr/bin/lxc-info -n ufw -P /opt/cu/framework
```

全部停用的预期：

- ufwmg 链接指向 `/opt/cu/apps/tt/ufwmg`。
- 两个 CuInform 程序为 `644`。
- ps 中没有对应插件进程。
- lxc-info 显示 ufw 不存在或未运行，结合 ps 判断。

### 7.2 恢复后的检查

如果前面执行的是恢复：

- ufwmg 链接应指向 `/bin/ufwmg`，容器按原启动机制运行，hpsrv、uappd 按自身原配置启动。
- 两个 CuInform 文件应为 `755`，再查看相关进程是否出现。
- 恢复文件状态和恢复服务运行是两件事，均须检查。

## 八、管理页、联网及内存检查

### 8.1 在 Mac 终端检查管理页和外网

```bash
curl --noproxy '*' --connect-timeout 3 --max-time 8 -o /dev/null -sS -w '管理页 HTTP %{http_code}\n' http://192.168.1.1/
```

当 Mac 的外网流量确实经过这台光猫时，再检查外网：

```bash
curl --noproxy '*' --connect-timeout 3 --max-time 8 -o /dev/null -sS -w '外网 HTTPS %{http_code}\n' https://www.apple.com/library/test/success.html
```

HTTP/HTTPS 成功只能说明对应访问当时可达，不代表所有业务都已验证。如果 Mac 正在经另一个网络上网，这条外网测试不能说明光猫业务正常。

开机初期出现 DNS 解析失败时，先等 PON、拨号和 DNS 恢复，再复测；持续异常则检查注册、拨号与实际业务，必要时恢复本教程改动。

### 8.2 在光猫里记录内存

```sh
cat /proc/uptime
grep -E '^(MemTotal|MemFree|MemAvailable):' /proc/meminfo
ps | grep -E '[u]fwmg|[h]psrv|[u]appd|[C]uInform'
```

如果要评估变化，停用前后采用相同的采样方法、相近的开机时长和负载。优先看 `MemAvailable`，`MemFree` 会受缓存影响。多个进程的 RSS 可能重复计算共享页，不宜直接相加当作实际释放量。

## 九、不要沿用的旧猜测

- **只 kill 一个 CuInform-inner**：本机已观察到被插件父进程重新拉起，只能算临时停止。
- **只停 CuInformLoader**：不保证已运行的 inner 一起停止；本机曾在 Loader 未恢复时看到 inner 重新出现。
- **移走 `/CuInform/conf/ops/CuInform/enable` 就能永久关闭**：本机试验没有挡住运行中的自动拉起，标记已恢复，不把它当作有效方案。
- **`sendcmd 0 exapp_mgr stop ...`**：不是本机已验证的通用停止语法。进程列表中的 StartedbyName 不能直接当成 sendcmd 子命令使用。
- **按其他机型猜 `/mnt/jffs2/app/CuInformLoader` 等路径**：本机已经确认路径在 `/CuInform`，不要继续套错路径。
- **直接删除插件、修改只读原厂文件、清空 OverlayFS 目录**：本教程不用这些方式；恢复依靠原入口链接和原执行权限。
- **关闭 gdbus-server 或 pc**：它们是系统管理基础进程，不作为本教程的插件停用目标。
- **关闭 ufw 就等于关闭所有远程管理**：不能这样推断。CuInform、TR-069 等有不同部署或配置入口，本教程不修改 TR-069、WAN 或注册参数。

## 十、日常最常用的查看命令

已登录光猫后，只读核对：

```sh
ps | grep -E '[u]fwmg|[h]psrv|[u]appd|[C]uInform'
/bin/busybox readlink /usr/sbin/ufwmg
ls -l /CuInform/CuInformLoader /CuInform/bin/plugins/CuInform/files/CuInform-inner
```

只查看状态时，不需要执行 chmod、ln、kill、sync、DB save 或 reboot。

## 十一、来源与验证边界

- [中兴 G7615 联通版关闭插件与容器原帖](https://www.right.com.cn/forum/thread-8498844-1-1.html)：ufw 启动入口替换方案来源；本机适用性以设备记录中的实际核对为准，不直接套用原帖的插件部署结论。
- [Linux OverlayFS 文档](https://docs.kernel.org/filesystems/overlayfs.html)：可写层、权限修改及合并视图的通用机制，不代表对某款固件全部行为的保证。

本教程中的 ufw 和 CuInform 路径来自这台 N16 的记录；设备、固件或挂载布局改变后，需要重新核对。
