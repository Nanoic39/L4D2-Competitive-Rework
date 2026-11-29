# < 0 > | **专用服务器从零搭建指南**

> [!IMPORTANT]
> 本指南仅适用于 **Linux**。Windows 的安装步骤不在本文范围内。
>
> 由 YunaMoeGame 提供中文说明。

> **文档用途**
>
> 本指南面向想自行搭建《求生之路 2》（L4D2）服务器的玩家，介绍如何从系统准备开始，安装并配置经过优化的游戏服。多数主机服务商不协助安装第三方软件，可以按本文步骤自行完成。

> **推荐服务器配置**

- **操作系统**：Ubuntu。
- 使用有独享资源的专用服务器或 VDS。游戏服托管套餐通常使用共享资源，原作者不建议用于此场景。
- 每个游戏服实例分配 1 个 CPU 核心和 1 GB 内存。
- 选择较新的 CPU。如果计划提高 Tickrate（服务器每秒模拟次数），原作者建议 CPU 主频至少达到 3 GHz。
- 具备 DDoS 防护，用于吸收大流量攻击并过滤恶意流量。

> **原作者用过的主机服务商**

- NFOServers（主要适用于美国）。
- OVH（主要适用于欧洲）。

---

# | **专用服务器：从零安装**

## 连接服务器并准备系统

登录主机服务商的管理面板，确认已安装 Ubuntu **20.04 或更新版本**。通常下单时可以选择系统，也可以之后通过管理面板重装。原作者撰写指南时使用 GCoreLabs，其重装入口位于 [Management > Virtual Machines](https://imgur.com/A7kRTyO)。

接下来用 SSH 客户端连接服务器，例如 [PuTTY](http://www.putty.org/)：

1. 在 `Host Name` 输入服务器 IP。端口默认是 `22`，连接类型选择 `SSH`，然后点击 `Open`。
2. 首次连接如果弹出主机密钥提示，确认连接的是自己的服务器后再接受。
3. 终端提示 `login as:` 时，输入服务商提供的用户名（通常是 `root`），再按提示输入密码。PuTTY 中可以右键粘贴，输入密码时终端不会显示字符。

## 安装 L4D2 所需依赖

在 SSH 终端按顺序执行以下命令。第一条通常没有输出，后续命令会显示更新或安装进度。如提示是否继续，输入 `y` 并回车。

```bash
dpkg --add-architecture i386 # 启用 32 位软件包支持
apt-get update && apt-get upgrade
apt-get install libc6:i386 # 安装基础 32 位运行库
apt-get install lib32z1
apt-get install screen
```

## 创建运行游戏服的用户

创建名为 `steam` 的普通用户，用它运行游戏服务。以下命令还会把该用户加入 `sudo` 组，便于执行需要管理员权限的操作。执行 `login` 后，按提示输入刚创建的用户名 `steam` 和密码。

```bash
adduser steam
adduser steam sudo
login
```

## 安装 SteamCMD 和 L4D2 服务端

登录 `steam` 用户后，依次执行下列命令。完成后，原版 L4D2 服务端文件位于 `/home/steam/Steam/steamapps/common/l4d2`。最后两条 SteamCMD 调用使用 `&&` 连接，第一次成功后才继续执行第二次。

```bash
wget http://media.steampowered.com/installer/steamcmd_linux.tar.gz
tar -xvzf steamcmd_linux.tar.gz
./steamcmd.sh +force_install_dir ./Steam/steamapps/common/l4d2 +login anonymous +@sSteamCmdForcePlatformType windows +app_update 222860 validate +quit && \
./steamcmd.sh +force_install_dir ./Steam/steamapps/common/l4d2 +login anonymous +@sSteamCmdForcePlatformType linux +app_update 222860 validate +quit
```

## 配置启动、重启和停止脚本

打开本目录随附的 [srcds1](https://github.com/SirPlease/L4D2-Competitive-Rework/blob/master/Dedicated%20Server%20Install%20Guide/srcds1)，选择 `Raw` 后保存文件。可用 [Notepad++](https://notepad-plus-plus.org/download/v7.5.1.html) 或 Windows 记事本编辑。

按本文路径安装单个游戏服时，通常只需把脚本中的示例 IP `1.3.3.7` 改成实际绑定的 IP。文件名保存为 `srcds1`。如果编辑器保存成了 `srcds1.txt`，请去掉 `.txt` 后缀。

用 [FileZilla](https://filezilla-project.org/) 将脚本上传到服务器的 `/etc/init.d/`：

1. 打开左上角的「站点管理器」，新建站点并命名。
2. 协议选择 `SFTP`，使用默认 SSH 端口时可将端口留空。填写和 PuTTY 一样的服务器地址及登录凭据，然后连接。
3. 在远程目录中进入 `/etc/init.d/`。如果登录后停在 `/root`，可双击 `..` 返回上一级。把本地的 `srcds1` 拖到目标目录。

## 安装插件和服务器配置

1. 打开 [Competitive Rework](https://github.com/SirPlease/L4D2-Competitive-Rework) 项目页面，点绿色的 `Code` 按钮，选择 `Download ZIP`，下载后在本地解压。
2. 按需编辑 `myhost.txt` 和 `mymotd.txt`，设置玩家进服看到的主机页面和每日消息。实际文件名以你在配置里的 `hostfile` 和 `motdfile` 为准。
3. 将 `cfg/server.cfg` 改名为 `cfg/server1.cfg`，与示例启动脚本指定的配置名对应。先填写服名（`hostname`）、RCON 密码（`rcon_password`）和需要绑定的 Steam 组（`sv_steamgroup`），再按需调整其他设置。
4. 在 FileZilla 中进入服务器的 `/home/steam/Steam/steamapps/common/l4d2/left4dead2/`，将解压后的插件包内容连同刚编辑的文件上传到该目录，保留原来的目录层级。

## 启动、重启或停止服务器

先给启动脚本添加执行权限。若运行多个实例，每个实例对应的脚本都要执行一次。

```bash
sudo chmod +x /etc/init.d/srcds1
```

使用时，在脚本路径后加上对应操作（`restart`：重启 | `start`：启动 | `stop`：停止）。

```bash
/etc/init.d/srcds1 restart
/etc/init.d/srcds1 start
/etc/init.d/srcds1 stop
```

> 如果看到 `-bash: /etc/init.d/srcds1: /bin/sh^M: bad interpreter: No such file or directory`，说明脚本使用了 Windows 的 CRLF 换行。用 `dos2unix` 转换，或在编辑器中改用 LF 换行后重新保存。

---

# < 2 > | **常见问题**

## 我的 VDS 有多个核心和充足内存，可以同时开多个服吗？

可以。同一台机器可以运行多个游戏服实例，每个实例使用各自的启动脚本。

## 如何使用 SirPlease 服务器上的 Mix 插件？

原指南提到的 SirPlease 版本未公开。可以使用 LuckyLock 编写的版本，功能类似，细节略有不同。

1. 下载 [l4d2_mix.smx](https://github.com/LuckyServ/sourcemod-plugins/raw/master/compiled/l4d2_mix.smx)，用 FileZilla 上传到 `addons/sourcemod/plugins/optional/`。
2. 打开 `cfg/cfgogl/zonemod/confogl_plugins.cfg`，在文件末尾加入以下一行。

```cfg
sm plugins load optional/l4d2_mix.smx
```

3. 将修改后的 `confogl_plugins.cfg` 上传到对应位置，覆盖原文件，然后重启服务器。

## L4D2 更新后连不上自己的服务器怎么办？

通过 SteamCMD 更新并校验服务端。先在终端启动 SteamCMD：

```bash
./steamcmd.sh
```

再在 SteamCMD 提示符中依次输入：

```text
force_install_dir ./Steam/steamapps/common/l4d2
login anonymous
app_update 222860 validate
quit
```

## 已安装 Tickrate Enabler，设成 128 tick 或更高后，为什么 `net_graph` 最下方还是 100？

最下方的数值受客户端界面的显示上限影响。查看 `net_graph` 中间的两个数值，可以了解实际收发速率。

## 已安装 Tickrate Enabler，为什么 `net_graph` 中间的数值达不到设定的 Tickrate？

先检查 `server.cfg` 中的网络速率设置是否与目标 Tickrate 匹配。配置正确后，再看 `net_graph` 的 **`sv`** 值。若服务器帧率维持不住目标速率，客户端实际收到的更新也会减少。客户端到服务器的连接不稳、发生丢包时，也可能收不到足量的更新。

客户端实际发送命令的频率受本地帧率限制。如果客户端只有 60 FPS，实际 `cmdrate` 就不会超过 60。
