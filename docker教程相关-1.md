卸载旧版本：
友情提示：请先本地保存配置文件，必须删除旧的安装目录或挂载目录。

pm2 stop all  #停止所有pm2挂机程序

docker rm -f jd  #删除jd容器（具体以实际为准）

rm -rf /appdata    #删除挂载目录脚本目录

apt remove -y git perl moreutils nodejs npm 或 yum remove -y git perl moreutils nodejs npm  #删除依赖

docker rmi -f registry.cn-hangzhou.aliyuncs.com/supermanito/jd   #删除容器镜像

一键部署docker命令

bash <(curl -sSL https://raw.githubusercontent.com/allabandon/Dream/master/docker/Docker.sh)

--------------------------------------移除docker依赖相关-----------------------------------------------
sudo yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-selinux \
                  docker-engine-selinux \
                  docker-engine

----------------------------------安装下载Docker依赖的工具--------------------------------------------

sudo yum install -y yum-utils device-mapper-persistent-data lvm2

--------------------------------（可选）添加阿里云的软件源----------------------------------------------

sudo yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo

--------------------------------升级以及更新yum缓存----------------------------------------------

sudo yum updata

sudo yum makecache fast
