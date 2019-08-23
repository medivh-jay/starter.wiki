- 以下结构只是作为示例，实际开发可自己组织结构
- 建立 internal/entities/order.go, 输入以下代码

```go
package entities

import "starter/pkg/orm"

type Order struct {
	orm.Database
	ItemId string `json:"item_id" gorm:"column:item_id" form:"item_id"`                        // 订单id
	Total  int    `json:"total" gorm:"column:total" form:"total" binding:"max=99"`             // 总数量
	Amount int    `json:"amount" gorm:"amount" form:"amount" binding:"min=100,max=1000000000"` // 总金额
}

// 该方法必须实现以获取表名
func (Order) TableName() string {
	return "orders"
}
```

- 建立 internal/manager/router.go 输入以下代码
```go
package manager

import (
	"github.com/gin-gonic/gin"
	"starter/internal/entities"
	"starter/internal/manager/controllers"
	"starter/pkg/managers"
	"starter/pkg/middlewares"
	"starter/pkg/sessions"
)

var engine = gin.Default()

func GetEngine() *gin.Engine {
	managers.New().Register(entities.Order{}, managers.Mysql).Start(engine)
	return engine
}

```

- 建立 cmd/manager/main.go 输入以下代码
```go
package main

import (
	"starter/internal/manager"
	"starter/pkg/server"
)

func main() {
	server.Mode = "manager"
	server.Run(manager.GetEngine())
}

```

- 编译 cmd/manager/main.go 并将执行程序输出到项目根目录, 这里假设执行程序名字为 manager
- 保证自己在项目根目录下, 执行 manager,   ./manager
- manager 将会读取configs下面的development.toml配置文件, 请按自己本地环境更改配置文件的值
- 分别对 http://localhost:端口/orders 进行 GET(get请求时还需要在/orders拼接/list, http://localhost:端口/orders/list) POST DELETE PUT 请求
- 完成上述操作你将得到一个完整的针对 orders 表的curd接口, 别忘了操作之前按照定义的表结构在数据库建表或者使用 **gorm** 建立对应数据表

- 你的接口将对另外一个域名提供跨域请求吗 ? 
 打开刚才创建的 router.go ， 在 GetEngine 方法的第一行加入以下代码吧
```go
engine.Use(middlewares.CORS)
```
当然了, 别忘了导入对应包 starter/internal/entities，  starter 或许因为更改项目module名称已经修改过了，注意一下哦，如果使用的GoLand, 也许他会帮你完成这些工作
- 或许你的程序需要验证一个用户的有效性, 毕竟数据不能对所有用户开放
在 engine.Use(middlewares.CORS) 的下一行加入以下代码吧
```go
middlewares.AuthInfo = middlewares.Auth{Entity: entities.Staff{}, ParseId: func(s string) interface{} {
		id, _ := primitive.ObjectIDFromHex(s)
		return id
	}}
// 使用 jwt 验证中间件
engine.Use(middlewares.VerifyAuth)
```
需要解释一下，这个中间件使用的 mongo 驱动, 所以别忘了配置一个mongo数据表来存储用户基本信息,因为我觉得基本的信息没必要使用MySQL之类的
那么来建立一个用户表吧
建立 internal/entities/staff.go 输入以下代码
```go
package entities

import (
	"go.mongodb.org/mongo-driver/bson/primitive"
)

type Staff struct {
	Id        primitive.ObjectID `json:"_id" bson:"_id"`
	Username  string             `json:"username" bson:"username" form:"username" binding:"required,max=12"`
	Password  string             `json:"-" bson:"password" form:"password"`
	LoginAt   map[string]int64   `json:"login_at" bson:"login_at"`  // 这个字段记录的使用户的登录时间
	CreatedAt int64              `json:"created_at" bson:"created_at"`
	UpdatedAt int64              `json:"updated_at" bson:"updated_at"`
}

func (Staff) TableName() string {
	return "staffs"
}

```
接下来来解释一下 middlewares.AuthInfo 这个东西吧
因为我假定这一切是可以自定义的, 也就是说, 你不一定会使用我上边的这个表
middlewares.AuthInfo 需要的是一个 middlewares.Auth 数据, 你需要提供你的表和主键id转换的方法
表名就是mongo或者其他数据库的你的结构体的表名或集合名
表结构就像上边的代码一样，比如 entities.Staff{}
你可能不一定会使用 ObjectId 来作为主键, 但是 jwt 解析之后的token数据会把主键id转为string, 因为我需要使用主键id来查询用户信息
所有, mongo对类型要求是很严格的, 所有你需要提供将字符串id转为你的id类型的方法，就像上边一样,
接下来要说一下这个 LoginAt 字段, 他是一个map，在数据库里也许是json也许是子文档, 记录的是用户的登录时间, 你需要在用户每次登录时更新,他的key代表了用户的平台, 比如web, android等,对于平台的判断需要web或者APP等客户端显示传入 platform， 默认为web,
现在假设你在 staffs 表中存在以下数据,这里提供的是一份bson文档数据
```bson
{
    "_id": ObjectId("5d4bc41a80a1cd400ae715f7"),
    "updated_at": NumberLong("1565320498"),
    "username": "medivh",
    "password": "123456",
    "created_at": NumberLong("1565246490"),
    "login_at": {
        "web": NumberInt("1")
    }
}
```
我们调用 
```go
	id, _ := primitive.ObjectIDFromHex("5d4bc41a80a1cd400ae715f7") // 获得object id
	log.Println(middlewares.NewToken(id, 1, time.Now().Add(36000*time.Second).Unix())) // 生成token 
```
将会输出一个token, 这个 token 需要客户端存入自己的 http header中, Key 值为 JWT,里边的三个参数分别是
主键id,登录时间, 和过期时间, 比如上边的就是，登录时间1，过期时间36000秒之后,当然了，当你开发出具体的登录接口的话,
这些东西就不是手动写死的了，你会在用户登录成功之后生成这些数据并将 token 返回个客户端

- 也许你觉得过于繁琐了, 想试试 session， 可以的
- 在 GetEngine 方法中调用以下代码
```go
sessions.Start(engine)
```
你就可以使用session处理用户会话了,比如在一个控制器里边使用 sessions.Set(key, val), 当然对应还提供了 Del, Get 方法,
使用 sessions 需要redis, 别忘记在配置文件中配置 redis 信息
- 需要防止表单重复提交吗？
- 在 GetEngine 方法中调用以下代码
```go
engine.Use(middlewares.CsrfToken)
```
注入该中间件之后, 程序将会在所有Get请求接口对客户端种下 csrf_token 的cookie, 然后在其他请求方式接口中进行判断，以阻止重复提交等问题
- 也许你对上边的 Order 表结构体的接口操作需要一些自定义操作, 比如 list 接口你希望在返回之前想在终端输出个日志
- 建立 internal/manager/controllers/order.go
```go
package controllers

import (
	"github.com/gin-gonic/gin"
	"log"
	"starter/pkg/managers" // 注意包名哦
)

type Order struct {
	managers.MysqlManager // MySQL继承这个, 你的表是mongo继承 managers.Mongo ， Mgo 继承 managers.Mgo
}

// 你可以自已定义重写4个方法, 分别是 List, Post, Delete, Put, 分别代表 查  增  删  改
func (custom *CustomOrder) List(ctx *gin.Context) {
	log.Println("called this method")
	custom.MysqlManager.List(ctx)
}
```
- 然后将你的router.go 里边的managers.Register(entities.Order{}, managers.Mysql)修改为
```go
managers.RegisterCustomManager(&controllers.Order{}, entities.Order{})
```
这样修改之后, 请求 List 就会执行你自定义的方法了
- 对了managers.Register 和  managers.RegisterCustomManager 默认使用表名作为基础路由哦, 希望自定义路由吗 
在 这两个方法最后传入一个参数
```go
managers.SetRoute("/hello_world")
```
即可, 这样你的路由就会由 localhost:端口/orders 变为 localhost:端口/hello_world 了