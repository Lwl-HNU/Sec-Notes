## 题目 7：PHP LFI/RFI Code Executor（日志包含实战）
- **考点**：本地文件包含（LFI）、伪协议过滤绕过、Nginx 日志投毒（Log Poisoning）、RCE
- **环境**：Web 靶场在线环境、Burp Suite

## 解题步骤
1. **探测路径与过滤**：
   - 输入 `/var/log/nginx/access_log`，页面回显报错 `No such file or directory`，并泄露了网站绝对路径 `/var/www/html/`。
   - 输入 `php://filter` 等伪协议，页面提示 `Invalid input`，说明伪协议被 WAF 过滤。
2. **日志投毒（Log Poisoning）**：
   - 既然伪协议走不通，尝试包含 Nginx 的真实日志路径 `/var/log/nginx/access.log`。
   - 开启 Burp Suite 拦截，修改请求头中的 `User-Agent` 为：`<?= system('ls'); ?>`（绕过对 php 关键字的可能过滤）。
   - 放行请求，将恶意代码写入服务器日志。
3. **触发代码执行**：
   - 在网页输入框包含日志文件：`/var/log/nginx/access.log`。
   - 成功回显当前目录文件列表，发现 `flag.php`。
4. **读取 Flag**：
   - 再次通过 Burp 拦截，修改 `User-Agent` 为：`<?= system('cat flag.php'); ?>`（或绝对路径 `cat /flag.php`）。
   - 再次包含日志文件，成功获取 Flag。


## 复盘与总结
- **信息泄露的价值**：靶场报错暴露了服务器的绝对路径（`/var/www/html/`），这是后续盲猜和路径穿越的重要基石。
- **日志包含的本质**：只要 `include` 能够读取日志文件，而日志文件又记录了我们可控的输入（如 UA 头、URL 参数），即可实现代码执行。
- **WAF 绕过意识**：遇到 `php://` 被拦截时，不要死磕伪协议。转向读取系统本地文件（`/etc/passwd`、日志文件）往往能柳暗花明。