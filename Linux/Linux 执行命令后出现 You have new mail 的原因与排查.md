# Linux 执行命令后出现 `You have new mail`：原因、排查与实战

执行完一条命令，终端突然多出一行：

```text
You have new mail.
```

这行提示很容易让人以为刚才的命令发送了邮件。多数时候，真正发生的是：Shell 在命令结束、准备显示下一条提示符时，发现当前用户的本地邮箱有新内容，于是顺手提醒了一句。

这件事要拆成两部分看：**某个程序把邮件写进本地邮箱，Shell 负责发现并显示提醒。** 提示出现的时间挨着刚执行的命令，不代表邮件一定由那条命令产生。

## 一、先分清本地邮件和外部邮件

Linux 上说的“邮件”不一定是发到了 QQ 邮箱或 Gmail。很多服务器会配置本地邮件投递，收件人可能只是系统用户，例如 `root`。邮件通常存放在 `/var/mail/用户名` 或 `/var/spool/mail/用户名`，系统里的 `mail`、`postfix`、`sendmail` 等程序可能参与投递。

终端里的 `You have new mail.` 只是提醒本地邮箱有新内容，本身不能证明外部邮件已经发出。外部邮件是否成功，还要看邮件服务配置、投递日志和收件端。

## 二、邮件是谁产生的？Shell 又做了什么？

常见链路如下：

```text
cron / 系统程序 / 脚本
          │ 生成标准输出或错误输出，或主动调用邮件程序
          ▼
本地邮件投递程序 ──► /var/mail/当前用户
                              │
交互式 Shell 检查邮箱 ────────┘
          │
          ▼
打印 “You have new mail.”
```

Zsh 和 Bash 都支持检查邮件。Zsh 的 `MAIL` 指定邮箱文件，`MAILPATH` 可以列出要检查的文件；`MAILCHECK` 控制检查间隔。Zsh 文档说明，`MAILPATH` 条目还可以带自定义提醒文字，未指定时默认提示为 `You have new mail`。Bash 也会在准备显示主提示符前检查邮件。

所以，看到提示的直接原因是 Shell 检查到邮箱有变化；邮件的来源则需要继续追查。常见来源包括：

- `cron` 定时任务有标准输出或错误输出，Cron 将输出寄给任务所属用户。
- 脚本或服务主动调用 `mail`、`sendmail` 等程序。
- 监控、日志报告等系统程序写入了本地邮箱。

## 三、用一个小 Demo 看懂提醒机制

下面用临时文件模拟本地邮箱。这个例子只修改 `/tmp/mail-demo`，不会发送真实邮件。

先从当前终端启动一个临时 Zsh 子 Shell：

```sh
zsh
```

进入子 Shell 后执行：

```zsh
export MAILPATH='/tmp/mail-demo?演示邮箱有新内容'
export MAILCHECK=1
```

另开一个终端窗口或标签页，创建并写入这个模拟邮箱：

```sh
printf '模拟一封本地邮件\n' >> /tmp/mail-demo
```

回到 Zsh 子 Shell，等待两秒，再执行：

```zsh
sleep 2
date
```

命令结束后，Zsh 检查到文件有新内容，就会显示自定义提示。若当前版本或配置没有显示提示，可再等几秒运行一次。确认机制后退出子 Shell，返回原来的终端，再清理临时文件：

```sh
exit
rm -f /tmp/mail-demo
```

这个 Demo 说明：`date` 或 `sleep` 只是恰好在提示符刷新前运行，真正触发提醒的是邮箱文件变化。要验证实际环境，可对照本地邮箱的修改时间：

```sh
mail_file=/var/mail/"$(id -un)"
if [ -e "$mail_file" ]; then
  stat "$mail_file"
else
  mail_file=/var/spool/mail/"$(id -un)"
  stat "$mail_file"
fi
```

执行可疑命令前后各看一次 `Modify` 和 `Size`。文件没有变化，通常意味着命令没有新增邮件，只是 Shell 把已有的新邮件提醒出来。路径因发行版和邮件配置而异，也可以用 `echo "$MAIL"`、`echo "$MAILPATH"` 查看 Shell 正在检查哪里。

## 四、以 Supervisor 重启为例，怎样判断是否有关

假设终端输出如下：

```text
$ supervisorctl restart hanlin-kb
hanlin-kb: stopped
hanlin-kb: started
You have new mail.
```

`supervisorctl` 显示服务停止、启动成功；最后一行则可能是 Zsh 或 Bash 在命令结束后检查本地邮箱时打印的提醒。两者出现在同一屏幕，不足以说明 Supervisor 发了邮件。

可以按下面顺序核实：

```sh
# 当前用户和 Shell
id -un
ps -p $$ -o comm=

# Shell 邮箱设置
printf 'MAIL=%s\nMAILPATH=%s\nMAILCHECK=%s\n' "$MAIL" "$MAILPATH" "$MAILCHECK"

# 查看本地邮箱最近的邮件头（按实际存在的路径选择）
mail_file=/var/mail/"$(id -un)"
[ -e "$mail_file" ] || mail_file=/var/spool/mail/"$(id -un)"
ls -lh "$mail_file"
grep -E '^(From:|To:|Subject:|Date:)' "$mail_file" | tail -n 20
```

如果邮件头里有 `Cron Daemon`，主题又包含某条脚本命令，基本可以沿着 Cron 任务继续查。若邮件正文提到 Supervisor，再检查该服务对应的启动脚本和程序日志。邮件正文比提示出现的时间更能说明来源。

## 五、Cron 为什么经常是来源？

Cron 会收集定时任务的标准输出和错误输出；有输出时，常见 Cron 实现会把内容作为邮件发给任务所属用户。举例来说：

```cron
* * * * * /opt/check.sh
```

如果 `check.sh` 每分钟打印检查结果，就可能每分钟收到一封本地邮件。排查当前用户任务和系统任务：

```sh
crontab -l
sudo crontab -l
cat /etc/crontab
ls -l /etc/cron.d /etc/cron.hourly /etc/cron.daily
```

要保留执行结果，推荐明确写入日志：

```cron
* * * * * /opt/check.sh >> /var/log/check.log 2>&1
```

若任务确实不需要 Cron 邮件通知，可在对应 crontab 中设置：

```cron
MAILTO=""
```

这会关闭该 crontab 的自动邮件收件。修改前应确认任务输出不承担告警用途；日志文件也应配合轮转，避免一直增长。

## 六、查看邮件内容和邮件日志

若安装了 `mail` 命令，可以查看当前用户的本地邮件：

```sh
mail
```

常见交互命令包括 `h` 查看列表、输入邮件编号阅读、`q` 保存并退出。也可以直接查看邮箱文件：

```sh
tail -n 100 /var/mail/"$(id -un)"
```

不同发行版的邮件日志位置不同，可以先检查：

```sh
# Debian / Ubuntu 常见位置
sudo tail -n 100 /var/log/mail.log

# RHEL / CentOS 系常见位置
sudo tail -n 100 /var/log/maillog

# systemd 日志中筛选 cron
sudo journalctl -u cron -n 100 --no-pager
sudo journalctl -u crond -n 100 --no-pager
```

日志文件或服务单元不一定在每个系统上都存在。也可以用 `journalctl` 按时间范围查看，再按 `cron`、`postfix`、`sendmail` 等关键词筛选。

## 七、只想隐藏终端提醒时

若本地邮件仍需保留，只是不想让当前 Zsh 提示邮箱变化，可以在当前会话中运行：

```zsh
unset MAIL MAILPATH
```

需要长期关闭时，可把这两行放进 `~/.zshrc`，再运行 `source ~/.zshrc`。这只影响 Shell 的提醒设置，不会清理邮箱，也不会阻止 Cron 或其他程序投递邮件。Bash 环境也能检查 `MAIL`、`MAILPATH` 和 `MAILCHECK`，再按实际启动配置调整。

## 总结

执行命令后出现 `You have new mail.`，通常是 Shell 在下一次显示提示符前发现本地邮箱有新内容。常见的邮件来源是 Cron 输出，也可能是脚本、服务或系统报告。先读邮件头和正文、检查邮箱文件是否变化，再查对应任务日志，就能区分“命令刚好执行完”和“命令确实生成了邮件”。

参考资料：[Zsh 参数文档](https://zsh.sourceforge.io/Doc/Release/Parameters.html)、[GNU Bash 手册](https://www.gnu.org/software/bash/manual/)、[crontab(5) 手册](https://man7.org/linux/man-pages/man5/crontab.5.html)。
