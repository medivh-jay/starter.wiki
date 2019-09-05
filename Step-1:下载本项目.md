### 这里提供了一个简便的下载安装方式

- 当然, 你首先要配置好你本身的golang环境,并且将 GOPATH/bin 添加到了 PATH 中
- 需要注意的是, 在 Windows 下此项目无法启动， 需要docker的配合

#### 获取安装工具
```bash
go get github.com/medivh-jay/gocreator
```

#### 创建你的项目
- 需要你的bash环境有 git 

```bash
gocreator -m 你的项目mod名称
# 比如 gocreator -m myapp
```

* 也可以自行 clone github.com/medivh-jay/gocreator 该项目编译出 gocreator