## The sources.list
`echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf > /dev/null`\
`sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak`\
`sudo gedit /etc/apt/sources.list`

## Modify the sources.list with:
`# deb cdrom:[Ubuntu 16.04 LTS _Xenial Xerus_ - Release amd64 (20160420.1)]/ xenial main restricted`\
`deb-src http://archive.ubuntu.com/ubuntu xenial main restricted`\
`#Added by software-properties`\
`deb http://mirrors.aliyun.com/ubuntu/ xenial main restricted`\
`deb-src http://mirrors.aliyun.com/ubuntu/ xenial main restricted multiverse universe`\
`#Added by software-properties`\
`deb http://mirrors.aliyun.com/ubuntu/ xenial-updates main restricted`\
`deb-src http://mirrors.aliyun.com/ubuntu/ xenial-updates main restricted multiverse universe`\
`#Added by software-properties`\
`deb http://mirrors.aliyun.com/ubuntu/ xenial universe`\
`deb http://mirrors.aliyun.com/ubuntu/ xenial-updates universe`\
`deb http://mirrors.aliyun.com/ubuntu/ xenial multiverse`\
`deb http://mirrors.aliyun.com/ubuntu/ xenial-updates multiverse`\
`deb http://mirrors.aliyun.com/ubuntu/ xenial-backports main restricted universe multiverse`\
`deb-src http://mirrors.aliyun.com/ubuntu/ xenial-backports main restricted universe multiverse`\
`#Added by software-properties`\
`deb http://archive.canonical.com/ubuntu xenial partner`\
`deb-src http://archive.canonical.com/ubuntu xenial partner`\
`deb http://mirrors.aliyun.com/ubuntu/ xenial-security main restricted`\
`deb-src http://mirrors.aliyun.com/ubuntu/ xenial-security main restricted multiverse universe`\
`#Added by software-properties`\
`deb http://mirrors.aliyun.com/ubuntu/ xenial-security universe`\
`deb http://mirrors.aliyun.com/ubuntu/ xenial-security multiverse`\
`deb [arch=amd64] http://mirrors.aliyun.com/docker-ce/linux/ubuntu xenial stable`\
`# deb-src [arch=amd64] http://mirrors.aliyun.com/docker-ce/linux/ubuntu xenial stable`\

## Save the sources.list and run:
`curl -fsSL http://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | sudo apt-key add -`\
`sudo apt-get update`\
`sudo apt-get install docker-ce`

The docker community edition will be installed.

## Image source of Docker in China
`sudo gedit /etc/docker/deamon.json`\
Add the following to the deamon.json:\
`{`\
  `"registry-mirrors": ["https://registry.docker-cn.com"]`\
`}`

Then in the terminal try out the following:\
`sudo docker run hello-world`