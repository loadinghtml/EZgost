原项目地址：https://github.com/KANIKIG/Multi-EasyGost

更新gost为最新版本

启动脚本

国外机器

wget --no-check-certificate -O gost.sh https://raw.githubusercontent.com/loadinghtml/EZgost/main/gost.sh && chmod +x gost.sh && ./gost.sh

国内机器

wget --no-check-certificate -O gost.sh https://mirror.ghproxy.com/https://raw.githubusercontent.com/loadinghtml/EZgost/main/CN/gost.sh && chmod +x gost.sh && ./gost.sh

再次运行本脚本只需要输入./gost.sh回车即可


## IPv4 优先

更新脚本后运行 `bash gost.sh`，选择菜单 **12：IPv4 优先设置**。选择启用并填写服务器可访问的 IPv4 DNS（可带端口，多个以逗号分隔），已有代理规则会重新生成配置并重启。新规则和后续菜单重启也会自动应用。

设置保存在 `/etc/gost/ipv4-dns.txt`，不修改 `/etc/gost/rawconf` 的规则格式；支持 SS、SOCKS5、HTTP 代理规则，包括多规则配置。关闭菜单中的全局设置后，规则恢复原有解析参数；手工写在 rawconf 中的参数会保留。两份脚本使用相同设置文件。

这是 IPv4 优先而非 IPv4-only：域名没有 IPv4 结果时可能回退到 IPv6，客户端直接指定 IPv6 地址也不受优先级影响。转发到上游代理时，最终出口由上游决定。无需关闭服务器全局 IPv6。
