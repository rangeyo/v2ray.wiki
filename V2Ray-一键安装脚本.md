支持 V2Ray 绝大多数传输协议，WebSocket + TLS，HTTP/2，Shadowsocks，动态端口，集成 BBR 和锐速优化等。

## **前言**
V2Ray 官网：https://www.v2ray.com

V2Ray 是一个于 Shadowsocks 之后非常好用的代理软件，但是由于 V2Ray 的配置略复杂，GUI 客户端不完善，所以 V2Ray 并没有像 Shadowsocks 在科学上网人群之中那么流行。
不过我想，像我这种小小白萌新，更需要的是一个好用的一键安装脚本……
所以，此脚本是为了方便像我这种小小白萌新更加容易去使用 V2Ray，配置 V2Ray。希望对你有帮助 ^_^
## **安装或卸载**
要求：Ubuntu 16+ / Debian 8+ / CentOS 7+ 系统
推荐使用 Debian 9 系统，脚本会自动启用 BBR 优化。
备注：不推荐使用 Debian 8 系统，因为 Caddy 申请证书可能会出现一些莫名其妙的问题
强烈推荐使用[搬瓦工VPS](https://bwh88.net/cart.php?gid=1)，稳定，快速，针对中国线路专门优化，完全无须担心跑路，服务好，30天退款保证。
在这里可以找到 搬瓦工 VPS 套餐大全 ，优惠码在这里： 搬瓦工 VPS 优惠码 
使用 root 用户输入下面命令安装或卸载
> bash <(curl -s -L https://git.io/v2ray.sh)

> 如果提示 curl: command not found ，那是因为你的 VPS 没装 Curl

> ubuntu/debian 系统安装 Curl 方法: apt-get update -y && apt-get install curl -y

> centos 系统安装 Curl 方法: yum update -y && yum install curl -y

> 安装好 curl 之后就能安装脚本了