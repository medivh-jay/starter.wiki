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


#### 启动项目
* 启动之后，本机安装 nginx 
* 增加NGINX配置
1. 在 nginx 的配置目录下新建 文件夹 projects
2. 然后进入projects并创建vhost.conf
3. 在vhost.conf 中输入以下内容
```text
server {
        listen       80;
        server_name  golang-project.com;
        location /{
             try_files  $uri  @go;
        }

        location @go{
            proxy_set_header X-Forwarded-For $remote_addr;
            proxy_set_header Host            $http_host;
            proxy_pass  http://127.0.0.1:22222;
        }
}


server {
        listen       80;
        server_name  admin.golang-project.com;

        location /{
             try_files  $uri  @go;
        }

        location @go{
            proxy_set_header X-Forwarded-For $remote_addr;
            proxy_set_header Host            $http_host;
            proxy_pass  http://127.0.0.1:22224;
        }
}

server {
        listen       80;
        server_name  manager.golang-project.com;
        client_max_body_size 10M;

        location /{
             try_files  $uri  @go;
        }

        location @go{
            proxy_set_header X-Forwarded-For $remote_addr;
            proxy_set_header Host            $http_host;
            proxy_pass  http://127.0.0.1:22223;
        }
}

```
4. 保存退出并重启 nginx
5. 修改本机 hosts 文件
6. 在 hosts 中加入以下内容
```text
127.0.0.1 admin.golang-project.com
127.0.0.1 manager.golang-project.com
```
7. 保存退出
8. 打开浏览器, 如果上述操作均已完成, 检查 docker-compose ps 都已处于启动状态, 浏览器访问 admin.golang-project.com
9. 账号 root  密码 123456