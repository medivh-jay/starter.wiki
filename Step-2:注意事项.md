### 注意

- 程序其实是有一些服务依赖的, 目前依赖 mongo, redis, mysql, elasticsearch
- 建议使用docker进行本地开发的搭建

#### mongo
1. 拉取 mongo 镜像
```bash
docker pull mongo 
```

2. 下载完成后创建和启动容器
```bash
docker run -p 27017:27017 --name=mongodb -d mongo
```

#### redis 
1. 拉取 redis 镜像
```bash
docker pull redis
```

2. 启动redis
```bash
 docker run -p 6379:6379 --name=redis -d redis
```

#### mysql
1. 拉取 mysql 镜像
```bash
docker pull mysql
```

2. 启动mysql
```bash
docker run -p3306:3306 --name=mysql -e MYSQL_ROOT_PASSWORD=123456 -d mysql
```

#### elasticsearch
1. 拉取 elasticsearch 镜像
```bash
docker pull elasticsearch:7.3.1
```

2. 启动 elasticsearch
```bash
docker run -p9200:9200 --name=elasticsearch -e "discovery.type=single-node" -d elasticsearch
```

* 如果docker报没有权限使用 sudo 


#### docker-compose 
* 如果你本机安装了 docker-compose ， 这里提供了更快捷的方式
```bash
docker-compose up
```
静待启动, 现在的3个示例模块中的 services 模块编译时swag会解析api文档, 会花一些时间