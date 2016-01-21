## 关于选型

### 条件

Windows部署， SQL Server 2005/2012

### 语言选择

翻看了 .Net, Node.js, Python, Go

* .Net: 都合适,但是总是变，看见啥流行就抄它丫的，.Net 1.0 到 4.0 每次一种写法（真心不喜欢，过不了自己这关）
* Node.js: Windows OK ， 链接SQL SERVER 比较困难
* Python: SQL SERVER OK , Windows 部署比较困难
* Go: 编译成exe 貌似还行

暂定Go


### Go 链接SQL SERVER服务器

#### odbc

包依赖： [https://github.com/weigj/go-odbc](https://github.com/weigj/go-odbc) 

```
cd $GOPATH/src
git clone git://github.com/weigj/go-odbc.git odbc
cd odbc
go install
```

```go

package main

import (
	"database/sql"
	"fmt"
	_ "odbc/driver"
)

func main() {
	db, err := sql.Open("odbc", "driver={sql server};server=.;uid=sa;pwd=xxx;database=Spider")
	if err != nil {
		fmt.Println(err)
		return
	}

	/*stms, err := db.Prepare("INSERT INTO dbo.Test (playname, MATCH ) VALUES ( ?, ? )")
	  _, err = stms.Exec("zk", 23)
	  CheckError(err)*/
	/*stmt, err := db.Prepare("delete from Test where playname=?")
	  CheckError(err)

	  res, err := stmt.Exec("zk")
	  CheckError(err)

	  affect, err := res.RowsAffected()
	  CheckError(err)

	  fmt.Println(affect)*/

	/*stms, err := db.Prepare("update Test set Match=? where playname=?")
	  _, err = stms.Exec(12, "p")
	  CheckError(err)*/
	rows, err := db.Query("select Name from Brand")
	var Name string
	for rows.Next() {
		rows.Scan(&Name)
		fmt.Println(Name)
	}

}

func CheckError(err error) {
	if err != nil {
		panic(err)
	}
}

```


#### adodb

参考 [beego\mssql](https://github.com/astaxie/beedb/blob/master/example/mssql.go)

目前安装 [go-adodb](https://github.com/mattn/go-adodb) 出错： too many errors

#### xorm

xorm: [https://github.com/go-xorm/xorm](https://github.com/go-xorm/xorm) 文档: [http://xorm.io/docs](http://xorm.io/docs)

依赖包：
```cmd
go get github.com/denisenkom/go-mssqldb
go get github.com/go-xorm/xorm
```

```go
package main

import (
	"fmt"
	"github.com/go-xorm/xorm"
	_ "github.com/lunny/godbc"
)

type User struct {
	Id   int64 `pk`
	Name string
}

func main() {

	orm, err := xorm.NewEngine("odbc", "driver={sql server};server=.;uid=sa;pwd=xxx;database=Spider")
	if err != nil {
		fmt.Println("connect error")
		fmt.Println(err)
		return
	}
	//defer orm.Close()
	orm.ShowSQL = true

	err = orm.CreateTables(&User{})
	if err != nil {
		fmt.Println("create table error")
		fmt.Println(err)
		return
	}

	_, err = orm.Insert(&User{1, "xlw"})
	if err != nil {
		fmt.Println("Insert error")
		fmt.Println(err)
		return
	}

}

```


### Go Web Framework Beego