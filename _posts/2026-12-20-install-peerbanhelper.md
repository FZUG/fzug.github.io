---
layout: post
title: 手动部署和管理 PeerBanHelper
author: 暮光的白杨
date: 2026-12-20 00:00:00 +0800
---

# 手动部署和管理 PeerBanHelper

## 简介

本文适合：

- **需要长期使用 BT 网络的人**
- 不懂/不想用 [Docker]/[podman] 的人
- 不嫌麻烦，要手动部署和维护的人
- [qBittorrent] 用户

[Docker]: https://www.docker.com/
[podman]: https://podman.io/
[qBittorrent]: https://www.qbittorrent.org/

本文描述：

- 使用 `PeerBanHelper_*.zip` 格式的分发文件安装 [PeerBanHelper]（简称为 PBH）
    - 默认使用 `nogui` 模式
- 设置 [systemd] 服务
- 联接 BTN 网络

[PeerBanHelper]: https://github.com/PBH-BTN/PeerBanHelper

需要注意：

- 官方文档中关于启动命令的[附加参数][btn]是否有更新；
- PBH 进程是否正常；
- 建议用 GitHub 订阅 PBH 更新动态；
- **特别注意，如果 PBH 没有运行或正常工作，则让 qBittorrent 暂停所有的种子。**

本文的实效性：

- 用于演示的版本： 9.7.0
- 仅在 Fedora KDE 中完成测试和编写。
- 更新的版本可能会有变动。
- 本文的 bash 脚本在未来不一定适用，但本文是不会因此重复更新。

需要阅读的文档：

- [Systemd/User - Archlinux wiki][systemd]
- [连接 BTN][btn]
- [qBittorrent 参数详细设置教程]（推荐阅读）
- [bash manual]（推荐阅读）

[systemd]: https://wiki.archlinux.org/title/Systemd/User
[qBittorrent 参数详细设置教程]: https://blog.17lai.site/posts/f6b32521/
[btn]: https://docs.pbh-btn.com/docs/btn/connect
[bash manual]: https://www.gnu.org/software/bash/manual/html_node/index.html

此外，**PBH 开发者推荐的部署方式是[使用 Docker Compose 部署][pbh-docker]。**

[pbh-docker]: https://docs.pbh-btn.com/docs/setup/Docker

----

## 安装

```
sudo dnf in qbittorrent
```

然后在 KDE 系统设置的自动启动中，添加 qBittorrent。

启动 qBittorrent 并暂停所有的种子。

将下载的 `PeerBanHelper_*.zip` 解压到任意文件夹，本文将使用 `~/bin/PeerBanHelper`：

```bash
poplar@Greysia:~$ tree /home/poplar/bin/PeerBanHelper -L 1
/home/poplar/bin/PeerBanHelper
├── icon.ico
├── libraries
└── PeerBanHelper.jar

2 directories, 2 files
```

使用下列命令初次启动 PBH：

```bash
$ java -XX:+UseCompactObjectHeaders -XX:ZCollectionInterval=60 --enable-native-access=ALL-UNNAMED -Djdk.attach.allowAttachSelf=true -Dsun.net.useExclusiveBind=false -Dpbh.release=docker -XX:+UseZGC -XX:ZUncommitDelay=1 -Xss512k -XX:+UseStringDeduplication -XX:-ShrinkHeapInSteps -XX:MaxRAMPercentage=85.0 -jar PeerBanHelper.jar
```

然后前往 `http://127.0.0.1:9898/`，根据页面的提示信息，完成初始化配置。

- 可以提前注册获取 [BTN 网络][btn]的 `App ID` 和 `App Secret`。
- 添加下载器时，可以使用 **扫描下载器** 快速发现本地网络中的 WebUI。如果有密码保护，记得填写账户密码。
- 点击 **测试下载器** 确认配置有效后，才能完成初始化。

在 PBH 的基础设置中：

- 建议打开 HTTP 代理
- 将 BTN 服务器地址更新为：`https://sparkle.pbh-btn.com/ping/config`

## 注册 systemd 服务

示例 service 文件：

```bash
[Unit]
Description=Start PeerBanHelper Service

[Service]
ExecStart=/usr/bin/java -XX:+UseCompactObjectHeaders -XX:ZCollectionInterval=60 --enable-native-access=ALL-UNNAMED -Djdk.attach.allowAttachSelf=true -Dsun.net.useExclusiveBind=false -Dpbh.release=docker -XX:+UseZGC -XX:ZUncommitDelay=1 -Xss512k -XX:+UseStringDeduplication -XX:-ShrinkHeapInSteps -XX:MaxRAMPercentage=85.0 -jar PeerBanHelper.jar nogui
Type=simple
WorkingDirectory=/home/poplar/bin/PeerBanHelper

[Install]
WantedBy=default.target
```

将这个 `pbh.service` 文本文件放置到 `~/.config/systemd/user` 文件夹中。

然后运行：

```bash
systemctl daemon-reload --user && systemctl enable --user pbh
```

可以使用下列命令检查服务是否正常运行：

```bash
systemctl status --user pbh
```

然后将其设置为开机运行：

```bash
systemctl enable --user pbh
```

## bash 脚本

注意：

- 脚本假定了一些路径和处理方式，阅读后再使用。
- `enable` 和 `start` 命令没有捆绑在一起。
- 如果有文件要和 PBH 放在一起，请放在 data 目录，防止被自动清理。
- 脚本更新 PBH 完成后，默认会删除 zip 文件。

```bash
#!/bin/bash
# 本脚本用于 Peerbanhelper 的日常维护
# 注意，本脚本只适用于直接使用 PeerBanHelper_*.zip 文件进行手动部署的方式

PBH_HOME=$HOME/bin/PeerBanHelper
# PBH 主程序默认存储位置
ZIP_DIR=$HOME/Downloads
# 更新包默认存储位置
CACHE_TMP=/tmp/pbh_update
# 缓存文件夹默认位置
SER_FILE=$HOME/.config/systemd/user/pbh.service
# systemd 文件默认位置


# 消息染色

BLUE='\e[34m'   # 通知
RED='\e[31m'    # 错误
GREEN='\e[32m'  # 成功
YELLOW='\e[33m' # 提示
NC='\e[0m'      # 重置

log_info () { printf "${BLUE}[INFO]${NC} %b\n" "$*"; }
log_ok () { printf "${GREEN}[OK]${NC} %b\n" "$*"; }
log_error () { printf "${RED}[ERROR]${NC} %b\n" "$*"; }
log_opt () { printf "${YELLOW}[ACTION]${NC} %b " "$*"; }
log_error_input () { printf "${RED}[ERROR]${NC} invalid_input\n"; }
log_newline () { printf '\n'; }


start_pbh () {
    systemctl start --user pbh
    systemctl status --user pbh | grep "Loaded" && systemctl status --user pbh | grep "Active"
}

stop_pbh () {
    systemctl stop --user pbh
    systemctl status --user pbh | grep "Loaded" && systemctl status --user pbh | grep "Active"
}

enable_pbh () {
    systemctl daemon-reload --user
    systemctl enable --user pbh
    systemctl status --user pbh | grep "Loaded" && systemctl status --user pbh | grep "Active"
}

disable_pbh () {
    systemctl disable --user pbh --now
    rm $SER_FILE
    systemctl daemon-reload --user
    systemctl status --user pbh | grep "Loaded" && systemctl status --user pbh | grep "Active"
}

update_pbh () {
    mkdir -p $CACHE_TMP
    log_opt "WARNING: This will delete the files in the $PBH_HOME folder,\n do you want to continue? (y/n) "
    read -r rm_duble_check
    rm_duble_check_caps="${rm_duble_check^^}"
    if [[ $rm_duble_check_caps = Y ]]; then
        if [[ -n "$(find "$ZIP_DIR" -maxdepth 1 -name "PeerBanHelper*.zip" -print -quit)" ]]; then
            log_info "found_tarball_to_unzip"
            mkdir -p $PBH_HOME
            if [[ -d $PBH_HOME/data ]]; then
                log_info "found_data_dir_to_backup"
                mv $PBH_HOME/data $CACHE_TMP
                log_ok "backup_data_dir"
                rm -rf $PBH_HOME/*
                unzip -q $ZIP_DIR/PeerBanHelper*.zip -d $PBH_HOME
                unzip $ZIP_DIR/PeerBanHelper*.zip -d $CACHE_TMP
                cp -r $CACHE_TMP/PeerBanHelper/* $PBH_HOME
                log_ok "update_jar_and_libs"
                mv $CACHE_TMP/data $PBH_HOME
                log_ok "OK: restore_data_dir"
            else
                log_info "no_found_data_dir_to_backup"
                unzip -q $ZIP_DIR/PeerBanHelper*.zip -d $CACHE_TMP
                rm -rf $PBH_HOME/*
                cp -r $CACHE_TMP/PeerBanHelper/* $PBH_HOME
                log_ok "update_jar_and_libs"
            fi
            rm -rf $ZIP_DIR/PeerBanHelper*.zip
            log_ok "delete_used_tarball"
        else
            log_error "no_found_tarball"
        fi
        enable_pbh
    else
        log_error "update_canceled"
    fi
    rm -rf $CACHE_TMP
}

# # # # #

while true; do
    log_newline
    printf -- '-%0.s' {1..100} && echo
    printf 'You can use the PeerBanHelper maintenance script for:\n\n'
    printf '1 - Install PeerBanHelper\n'
    printf '2 - Start systemd service\n'
    printf '3 - Stop systemd service\n'
    printf '4 - Enable systemd service\n'
    printf '5 - Delete systemd service\n\n'
    printf 'U - Upgrade PeerBanHelper\n'
    printf 'L - Read logs of PeerBanHelper\n\n'
    printf 'C - Clear terminal output\n'
    printf 'Q - Quit\n\n'
    log_opt "==>"
    
    read answer
    answer_caps_1="${answer^^}"

    # 安装 PeerBanHelper
    if [[ $answer = 1 ]]; then
        # 注册 systemd 文件
        if [[ -f $SER_FILE ]]; then
            log_info "found_systemd_ser_files"
        else
            log_info "no_found_systemd_ser_files"
            mkdir -p ~/.config/systemd/user
            echo "[Unit]" > $SER_FILE
            echo "Description=Start PeerBanHelper Service" >> $SER_FILE
            echo >> $SER_FILE
            echo "[Service]" >> $SER_FILE
            echo "ExecStart=$(which java) -XX:+UseCompactObjectHeaders -XX:ZCollectionInterval=60 --enable-native-access=ALL-UNNAMED -Djdk.attach.allowAttachSelf=true -Dsun.net.useExclusiveBind=false -Dpbh.release=docker -XX:+UseZGC -XX:ZUncommitDelay=1 -Xss512k -XX:+UseStringDeduplication -XX:-ShrinkHeapInSteps -XX:MaxRAMPercentage=85.0 -jar PeerBanHelper.jar nogui" >> $SER_FILE
            echo "Type=simple" >> $SER_FILE
            echo "WorkingDirectory=$PBH_HOME" >> $SER_FILE
            echo >> $SER_FILE
            echo "[Install]" >> $SER_FILE
            echo "WantedBy=default.target" >> $SER_FILE
            log_ok "systemd_ser_files_created"
        fi
        # 解压 jar 和库
        if [[ -f $PBH_HOME/PeerBanHelper.jar ]] && [[ -d $PBH_HOME/libraries ]]; then
            log_ok "found_main_bin"
            enable_pbh
        else
            update_pbh
        fi

    elif [[ $answer = 2 ]]; then
        start_pbh
    elif [[ $answer = 3 ]]; then
        stop_pbh
    elif [[ $answer = 4 ]]; then
        enable_pbh
    elif [[ $answer = 5 ]]; then
        disable_pbh
        log_ok "uninstall_systemd_serivce"
    
    elif [[ $answer_caps_1 = U ]]; then
        stop_pbh
        update_pbh
        start_pbh

    elif [[ $answer_caps_1 = L ]]; then
    # 读取 Peerbanhelper 日志
        tail -n 30 $PBH_HOME/data/logs/latest.log
        # 读取最新的 30 条日志
        # 也可以使用：
        #journalctl --user -u pbh

    elif [[ $answer_caps_1 = C ]]; then
        clear

    elif [[ $answer_caps_1 = Q ]]; then
        exit

    else
        log_error_input
        continue

    fi
done
```