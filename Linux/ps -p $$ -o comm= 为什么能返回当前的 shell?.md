`ps -p $$ -o comm=` 能够返回当前 Shell，是因为 `$$`**&#x20;是 Shell 的特殊参数，通常表示当前 Shell 进程的 PID，而&#x20;**`ps`**&#x20;可以根据 PID 查询进程信息。**

我们把这条命令拆开详细讲解。

## **一、命令组成**

```
ps -p $$ -o comm=
```

| 参数   | 含义                                 |
| ------ | ------------------------------------ |
| `ps`   | Process Status，查看进程状态         |
| `-p`   | 根据指定的 PID 筛选进程              |
| `$$`   | Shell 特殊参数，表示 Shell 的进程 ID |
| `-o`   | 自定义输出字段（output format）      |
| `comm` | 进程的命令名称，不包含完整命令行参数 |
| `=`    | 将该输出字段的标题设置为空           |

## **二、**`$$`**&#x20;详解**

`$$` 是 Shell 内置的特殊参数，不是普通的环境变量。

执行：

```
echo $$
```

假设输出：

```
23856
```

表示当前交互式 Shell 的进程 ID 为 `23856`。

此时执行：

```
ps -p $$
```

实际上相当于执行：

```
ps -p 23856
```

输出示例：

```
  PID TTY          TIME CMD
23856 pts/0    00:00:01 zsh
```

由此可以知道，PID 为 `23856` 的进程是 `zsh`。

## **三、**`-o comm=`**&#x20;详解**

`-o` 用于指定 `ps` 命令需要输出哪些字段。

### **1. 默认输出**

```
ps -p $$
```

```
  PID TTY          TIME CMD
23856 pts/0    00:00:01 zsh
```

### **2. 只输出进程名称**

```
ps -p $$ -o comm
```

```
COMMAND
zsh
```

此时仍然存在一个表头 `COMMAND`。

### **3. 去掉表头**

```
ps -p $$ -o comm=
```

```
zsh
```

这里的 `=` 实际上是用于自定义列标题的。

例如：

```
ps -p $$ -o comm=ShellName
```

输出：

```
ShellName
zsh
```

也可以自定义中文标题：

```
ps -p $$ -o comm=进程名称
```

因此，`comm=` 就是将标题设置为空字符串。

## **四、完整命令执行原理**

需要注意：`$$`**&#x20;是由 Shell 展开的，而不是由&#x20;**`ps`**&#x20;命令解析的。**

当 `ps` 进程启动时，它收到的参数已经是具体的 PID 数值了。

可以通过 `set -x` 验证：

```
set -x

ps -p $$ -o comm=

set +x
```

输出示例：

```
+ ps -p 23856 -o comm=
zsh
```

## **五、为什么不直接使用&#x20;**`echo $SHELL`**？**

Linux 中有多种查看 Shell 的方式，但它们的含义并不完全相同。

| 命令                    | 含义                         | 示例结果       |
| ----------------------- | ---------------------------- | -------------- |
| `echo $SHELL`           | 环境变量记录的默认登录 Shell | `/bin/bash`    |
| `echo $0`               | 当前 Shell 或脚本的调用名称  | `zsh`          |
| `echo $$`               | Shell 的 PID                 | `23856`        |
| `ps -p $$ -o comm=`     | 根据 PID 查询进程名称        | `zsh`          |
| `ps -p $$ -o args=`     | 查询进程的命令行             | `-zsh`         |
| `readlink /proc/$$/exe` | 查询进程对应的实际可执行文件 | `/usr/bin/zsh` |

### **实战 Demo**

假设用户的默认登录 Shell 是 Bash。

```
echo $SHELL
```

输出：

```
/bin/bash
```

然后手动启动 Zsh：

```
zsh
```

再次执行：

```
echo $SHELL
```

可能仍然输出：

```
/bin/bash
```

但是执行：

```
ps -p $$ -o comm=
```

输出：

```
zsh
```

原因是 `$SHELL` 环境变量通常会被子进程继承，并不会因为启动了另一个 Shell 就自动更新。

因此，在普通交互式终端中，`ps -p $$ -o comm=` 比 `echo $SHELL` 更适合判断当前正在使用的 Shell。

## **六、**`ps -o`**&#x20;常用输出字段**

既然涉及 `-o comm=`，也可以顺便学习一下 `ps -o` 的其他常用字段。

| 字段     | 含义                   |
| -------- | ---------------------- |
| `pid`    | 进程 ID                |
| `ppid`   | 父进程 ID              |
| `comm`   | 进程名称               |
| `args`   | 完整命令行             |
| `user`   | 进程所属用户           |
| `uid`    | 用户 ID                |
| `gid`    | 用户组 ID              |
| `tty`    | 关联终端               |
| `stat`   | 进程状态               |
| `pcpu`   | CPU 使用率             |
| `pmem`   | 内存使用百分比         |
| `rss`    | 常驻内存大小，单位 KiB |
| `vsz`    | 虚拟内存大小，单位 KiB |
| `etime`  | 进程已经运行的时间     |
| `lstart` | 进程启动时间           |
| `nlwp`   | 进程线程数量           |

### **示例 1：查看当前 Shell 的详细信息**

```
ps -p $$ -o pid,ppid,user,comm,args
```

输出示例：

```
  PID  PPID USER COMMAND COMMAND
23856 23800 root zsh     -zsh
```

### **示例 2：自定义所有列的标题**

```
ps -p $$ -o pid=进程ID,ppid=父进程ID,comm=进程名称
```

### **示例 3：查看当前 Shell 的资源占用**

```
ps -p $$ -o pid,comm,pcpu,pmem,rss,vsz,etime
```

### **示例 4：查看当前 Shell 的父进程**

```
ps -p $PPID -o pid,ppid,comm,args
```

### **示例 5：查看当前 Shell 的进程树**

```
pstree -sp $$
```

输出示例：

```
systemd(1)───sshd(1024)───sshd(23800)───zsh(23856)
```

### **示例 6：查看当前 Shell 的实际可执行文件**

Linux 中每个进程都对应 `/proc` 下的一个 PID 目录。

```
ls -l /proc/$$/exe
```

或者：

```
readlink -f /proc/$$/exe
```

输出示例：

```
/usr/bin/zsh
```

## **七、Shell 中其他常用特殊参数**

| 特殊参数 | 含义                   |
| -------- | ---------------------- |
| `$$`     | Shell 的 PID           |
| `$PPID`  | Shell 的父进程 PID     |
| `$?`     | 上一个命令的退出状态码 |
| `$!`     | 最近启动的后台任务 PID |
| `$0`     | Shell 或脚本的调用名称 |
| `$1`     | 第一个位置参数         |
| `$2`     | 第二个位置参数         |
| `$#`     | 位置参数数量           |
| `$@`     | 所有位置参数，将每个位置参数作为独立的字符串，保留原始参数边界           |
| `$*`     | 所有位置参数，将所有位置参数合并为一个字符串，默认使用空格连接           |
| `$-`     | 当前 Shell 的选项标志  |

## **八、注意&#x20;**`$$`**&#x20;在子 Shell 中的特殊情况**

严格来说，`$$` 并不总是表示正在执行代码的那个进程的 PID。

例如，在 Bash 中：

```
echo "父 Shell: $$"

(
    echo "子 Shell: $$"
)
```

输出可能是：

```
父 Shell: 23856
子 Shell: 23856
```

虽然 `()` 创建了子 Shell 环境，但 Bash 中的 `$$` 仍然保留原 Shell 的 PID。

Bash 提供了专门的变量 `BASHPID` 来获取当前 Bash 进程的 PID。

```
echo "父 Shell: $$, BASHPID=$BASHPID"

(
    echo "子 Shell: $$, BASHPID=$BASHPID"
)
```

输出示例：

```
父 Shell: 23856, BASHPID=23856
子 Shell: 23856, BASHPID=23857
```

因此，在 Bash 的子 Shell 场景中，可以使用：

```
ps -p "$BASHPID" -o comm=
```

注意，`BASHPID` 是 Bash 特有的变量，不是通用的 Shell 特殊参数。

## **九、总结**

对于普通交互式 Shell：

```
ps -p $$ -o comm=
```

本质上涉及三个 Linux 知识点：

- **Shell 参数展开机制**：将 `$$` 替换为 Shell 的 PID。
- **Linux 进程管理机制**：通过 PID 查询对应的进程信息。
- **ps 自定义输出机制**：通过 `-o comm=` 仅输出进程名称，并去掉表头。

还可以通过以下命令进一步学习：

```
# 查看 ps 帮助文档
man ps

# 查看 ps 支持的输出字段（Linux procps）
ps L

# 查看 Bash 特殊参数
man bash

# 查看 Zsh 参数说明
man zshparam
```