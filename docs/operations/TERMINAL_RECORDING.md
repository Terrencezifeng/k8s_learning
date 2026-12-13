# Master 实验终端日志

## 1 目标与范围

用户于 2026-12-13 明确授权在 master 配置统一日志目录和简短录制入口。每次实验手动启动一次，按日期与会话保存命令回显、标准输出和错误输出，保留现有提示符与 history 设置。

作用范围仅 master 的 root 用户。普通登录不会自动开始录制，不涉及 Kubernetes 工作负载、其他节点或用户。原始日志保留在服务器，不进入项目 Git；本文件只保存配置及验证说明。

## 2 配置前基线

依据 `project-baseline-audit` 作限定范围基线检查，并使用 `security-review` 复核日志访问与参数处理。

| 项目 | 实查结果 |
| --- | --- |
| Stack | CentOS 7，Bash 4.2.46，util-linux script 2.23.2；mktemp 支持 --suffix |
| Commands | Bash 语法检查；带 PTY 的新交互登录验证；直接读取正在写入的会话文件验证刷新 |
| Architecture | root/.bash_profile 已加载 .bashrc；新增手动 Bash 函数调用本机 script，日志写独立主机目录 |
| Existing Tests | 本次原无录制入口；以隔离 history 的 PTY 集成检查验证实际交互行为 |
| UI Baseline | 无网页 UI；关注终端 PS1、PROMPT_COMMAND 及退出后的原 Shell |
| CI/CD | 无应用构建或发布流水线变更；项目学习同步工具不改动，验证在目标主机完成 |
| Risks | 保留已有 root 配置；防止覆盖日志、路径参数越界、嵌套录制；原始输出限 root 访问 |
| Recommended First Fixes | 原配置先备份；私有目录＋随机唯一会话文件；仅手动入口加载，不自动录制全部登录 |

配置前 /root/.bashrc 为 693 字节，已含本项目 history 自动追加设置；原有别名、Maven PATH、补全及提示符逻辑均保留。

## 3 使用方式

首次使用现有 master 终端时，可重新连接一次；新交互登录已验证自动加载入口。需要当前终端立即可用时，只加载一次配置：

```bash
source ~/.bashrc
```

之后每次实验只需启动：

```bash
lab-record
```

可选添加便于辨认的实验标签：

```bash
lab-record rb3
```

标签为 1–48 个字母、数字、点、下划线或连字符，首字符必须为字母或数字。入口会打印本次日志的绝对路径，结束录制使用 exit，返回原 Shell。不会自动关闭外层 SSH。帮助入口为 lab-record --help。

日志位于 /root/k8s-learning-logs/terminal/YYYY-MM-DD/，日期使用 Asia/Shanghai。实际文件形如 session-HHMMSS-master-root-label.随机后缀.log；随机后缀确保同秒启动也不会覆盖。

正在录制的子 Shell 中，K8S_LAB_SESSION_LOG 指向当前文件；history 仍按原有策略保存命令。录制输出中的控制字符不会被强行过滤，vim 等全屏程序的内容应结合实际源文件读取。

## 4 部署文件与备份

| 路径 | 作用／权限 |
| --- | --- |
| /root/.config/k8s-lab/recording.bash | lab-record 函数定义，root:root／0600 |
| /root/.config/k8s-lab | 私有配置目录，0700 |
| /root/.bashrc | 仅在末尾新增交互式加载段，原内容逐字节保留 |
| /root/.bash_profile | 未修改，沿用读取 .bashrc 的原有行为 |
| /root/k8s-learning-logs/terminal | 独立日志目录，目录和日期子目录为 0700，日志为 0600 |
| /root/.bashrc.before-lab-record-20261213.feuiKv | 本次修改前 .bashrc 备份，包含此前 history 配置 |

修改前再次校验 .bashrc 哈希，使用 vim Ex 模式写入函数及追加加载段。

### 4.1 录制函数

```bash
# Manual terminal recording for K8s learning sessions (Bash 4.2).
lab-record() (
    if [[ ${1-} == -h || ${1-} == --help ]]; then
        printf '%s\n' 'Usage: lab-record [label]' 'Start one recorded experiment shell; use exit to finish.'
        exit 0
    fi
    if [[ $- != *i* || ! -t 0 || ! -t 1 ]]; then
        printf '%s\n' 'lab-record: run this from your interactive master terminal.' >&2
        exit 2
    fi
    if [[ ${K8S_LAB_RECORDING-} == 1 ]]; then
        printf 'lab-record: already recording to %s\n' "${K8S_LAB_SESSION_LOG-unknown}" >&2
        exit 2
    fi
    if (( EUID != 0 )); then
        printf '%s\n' 'lab-record: this installation is for master/root.' >&2
        exit 2
    fi
    local lab_label=${1-lab}
    if (( $# > 1 )) || [[ ! $lab_label =~ ^[A-Za-z0-9][A-Za-z0-9._-]{0,47}$ ]]; then
        printf '%s\n' 'lab-record: label must be 1-48 letters, digits, dots, underscores or hyphens; start with a letter or digit.' >&2
        exit 2
    fi
    local lab_base=/root/k8s-learning-logs/terminal
    local lab_day lab_stamp lab_dir lab_log lab_status lab_variable lab_umask
    lab_day=$(TZ=Asia/Shanghai date +%F) || exit 1
    lab_stamp=$(TZ=Asia/Shanghai date +%H%M%S) || exit 1
    lab_dir=$lab_base/$lab_day
    if [[ ! -d $lab_base || -L $lab_base || ! -O $lab_base || -L $lab_dir ]]; then
        printf '%s\n' 'lab-record: unsafe or missing log directory.' >&2
        exit 1
    fi
    lab_umask=$(umask)
    umask 077
    /bin/mkdir -p -- "$lab_dir" || exit 1
    if [[ ! -d $lab_dir || -L $lab_dir || ! -O $lab_dir ]]; then
        printf '%s\n' 'lab-record: unsafe date directory.' >&2
        exit 1
    fi
    lab_log=$(mktemp --suffix=.log "$lab_dir/session-${lab_stamp}-master-root-${lab_label}.XXXXXX") || exit 1
    umask "$lab_umask"
    export K8S_LAB_RECORDING=1
    export K8S_LAB_SESSION_LOG=$lab_log
    export SHELL=/bin/bash
    for lab_variable in PS1 PROMPT_COMMAND HISTFILE HISTSIZE HISTFILESIZE HISTCONTROL HISTIGNORE HISTTIMEFORMAT; do
        if declare -p "$lab_variable" >/dev/null 2>&1; then
            export "$lab_variable"
        fi
    done
    printf 'Recording: %s\n' "$lab_log"
    printf '%s\n' 'Use exit to finish recording and return to your original shell.'
    if /usr/bin/script -q -f -e "$lab_log"; then
        lab_status=0
    else
        lab_status=$?
    fi
    printf '\nSaved: %s\n' "$lab_log"
    exit "$lab_status"
)
```

### 4.2 bashrc 加载段

```bash
# BEGIN k8s-lab terminal recording entry
if [[ $- == *i* && -r /root/.config/k8s-lab/recording.bash ]]; then
    . /root/.config/k8s-lab/recording.bash
fi
# END k8s-lab terminal recording entry
```

### 4.3 配置指纹

- /root/.bashrc：0be8c6943542454c564690ef1530561a33c8d02a5162cf5a3fd1ad0b9bd3ba52
- /root/.bash_profile：173704a195292bed3d32ebaff5ace8810f7d02e986c43c0cb514d173dc4b2d5c，修改前后相同。
- recording.bash：638e4b3c4e000fac4452667f7d88caa823844d8412c6a51ca40e27150efda228

## 5 验证结果

以下检查实际通过，不等于用户已独立完成对应运维技能：

- 函数文件和 .bashrc 的 Bash 语法检查；原 .bashrc 为新文件的完整前缀，加载段唯一。
- 新建带 PTY 的交互登录 Shell，自动加载 lab-record；同一标签连续两次启动生成不同文件。
- 在录制 Shell 尚未退出时，从另一个进程读取文件，已看到独立的标准输出与错误输出标记；随后另一次 SSH 读回两个验证日志成功。
- 自定义 PS1、带注释的原 PROMPT_COMMAND、HISTFILE、HISTCONTROL、histappend 均保持；用户外层 Shell 的 umask 及环境也保持。
- 测试 Shell 使用隔离临时 HISTFILE，history 自动保存继续生效，没有将验证命令混入用户真实 history；临时 history 已删除。
- 录制 Shell 退出后返回原 Shell，退出状态 7／0 均正确传回；没有残留测试录制进程。
- 嵌套录制、路径越界标签及非交互调用被拒绝，验证日志为 0600、日期目录为 0700。

两个完整验证日志（selftest 标签，不是用户实验记录）：

- /root/k8s-learning-logs/terminal/2026-12-13/session-211952-master-root-selftest.hx9NL0.log
- /root/k8s-learning-logs/terminal/2026-12-13/session-211952-master-root-selftest.XmV7QY.log

2026-12-13 用户实际使用复核：已读取 /root/k8s-learning-logs/terminal/2026-12-13/session-212513-master-root-lab.7Oon1Q.log（5428 字节、0600），录制进程仍运行时可读。明确看到用户执行 curl -I 10.244.2.15 及 HTTP/1.1 200 OK 响应头，以及两次 vim web-deployment.yaml 和“已写入”提示。直接读取保存后的源清单，APP_VERSION 当前为 v1。这证明真实用户会话可读取，不再仅是 selftest；HEAD 返回不是 GET 页面正文证据。

验证脚本调试时修正过 Python 2 unicode repr 和终端控制字符匹配，两处均为验证工具兼容问题；录制函数实现未因此改动，后续整套集成检查通过。目录中可能保留早期 selftest 调试日志，不将其混作用户结果。

## 6 安全复核

未发现本次范围内需要阻断使用的安全问题。已落实以下控制：

- 固定私有目录及 root 所有权；入口只允许 master/root 的交互终端使用。
- 标签严格校验、文件参数始终引用，无 eval 或用户提供的任意 Shell 命令拼接。
- 先用 mktemp 创建 0600 唯一普通文件，再由 script 写入，目录限 root 访问。
- 防止嵌套录制；只记录用户主动启动的会话，未设置全局自动录制或常驻任务。
- 函数在子 Shell 中工作，导出提示符／history 值仅供本次录制 Shell 使用，父 Shell 配置不变。

终端中显示的凭据也可能进入日志；只在实验窗口录制，避免显示 Token 等敏感内容。原始日志不上传 Git。此机制记录屏幕输出，不是不可变审计，也不会自动记录每条命令的退出码。

## 7 回退与保留

需要停用时，先退出正在录制的会话，再用 vim 删除 .bashrc 中 BEGIN／END k8s-lab terminal recording entry 对应加载段。新开 Shell 后入口不再加载；原有 history 自动保存段保留。

确认配置后续没有其他修改时，也可恢复上述 .bashrc 备份。为保留后续编辑，优先只撤销本次加载段。函数文件可保留或在确认停用后单独移除；日志目录独立保留，不随停用或实验 Namespace 删除而清理。

本次没有配置自动删除、轮换或额外备份。日志是 master 虚拟机磁盘上的持久文件；虚拟机快照回退或磁盘损坏不在本地文件保留保证内。

## 8 学习中的问题与解答

- 问：怎样让助手后续检查命令返回，而不只看到 history？答：在实验开始时进入 lab-record 会话，屏幕输出及时保存；需要检查时读取相关会话日志，再结合 history、源文件和集群状态。已以 stdout／stderr 标记在会话未退出前可读的方式验证。
- 问：是否每次 SSH 登录都被录制？答：只有手动启动 lab-record 后的实验子 Shell 被录制，退出回原 Shell 后结束；不追溯启用前的输出。
- 问：是否保留原提示符与 history？答：保留，已通过自定义提示符／钩子、独立 history 文件及退出返回验证；新用户实际会话仍需在其自己的终端启动入口。
- 问：Vim 内的编辑能否收集？答：可收集终端显示的画面重绘、部分编辑痕迹和保存提示；本次已看到两次实际保存。它不是逐键记录或文件版本系统，不能仅靠去掉 ANSI 控制字符就可靠还原最终文件或完整差异；准确审阅以保存后的文件及修改前副本／版本差异为准。命令行方向键和退格产生的编辑显示也不等于每段文字都已执行，要结合 history 与实际返回判断。

## 9 参考

- [script 手册](https://man7.org/linux/man-pages/man1/script.1.html)
- [util-linux 2.23.2 script 源码](https://raw.githubusercontent.com/util-linux/util-linux/v2.23.2/term-utils/script.c)
- [本项目学习暂存](../learning/PENDING.md) 4.98，区分助手配置与用户独立实验。

