卸载旧版本：
友情提示：请先本地保存配置文件，必须删除旧的安装目录或挂载目录。

Linux 版本

pm2 stop /opt/jd/panel/ecosystem.config.js
pm2 stop jd_crazy_joy_coin
rm -rf /opt/jd
apt remove -y git perl moreutils nodejs npm 或 yum remove -y git perl moreutils nodejs npm
Docker 版本

docker exec -it jd /bin/bash pm2 stop panel/ecosystem.config.js
docker exec -it jd pm2 stop jd_crazy_joy_coin
docker rm -f jd
rm -rf /opt/jd
docker rmi -f registry.cn-hangzhou.aliyuncs.com/supermanito/jd
