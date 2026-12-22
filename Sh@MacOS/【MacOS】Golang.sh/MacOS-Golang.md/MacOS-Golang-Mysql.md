# <span id="前言">利用 Golang 向 Mysql 数据库 增/删/改 数据</span>

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#jobs-toc-heading-1)
- [1、本地查看 Mysql 数据库](#jobs-toc-heading-2)
  - [1.1、启动/关闭/重启 Mysql 服务（大前提）](#jobs-toc-heading-3)
  - [1.2、命令行进入 Mysql 数据库](#jobs-toc-heading-4)
- [2、下载 Mysql 的驱动包](#jobs-toc-heading-5)
- [3、建表和字段](#jobs-toc-heading-6)
- [4、数据库的操作代码](#jobs-toc-heading-7)
  - [4.1、对数据的增（insert）操作](#jobs-toc-heading-8)
  - [4.2、实现对数据的删（delete）操作](#jobs-toc-heading-9)
  - [4.3、实现对数据库的改（update）操作](#jobs-toc-heading-10)
- [5、章节索引](#%E7%AB%A0%E8%8A%82%E7%B4%A2%E5%BC%95)

</details>
<!-- jobs-toc:end -->

## <span id="jobs-toc-heading-1" data-jobs-toc="v2">🔥 前言</span><!-- jobs-toc:heading-end -->

> 当前总行数：124（有效行，不计空行、以 # 开头的行和代码围栏行，代码正文计入）

*资料来源*

[go语言中文网/在golang中操作mysql数据库实现增删改操作](https://studygolang.com/articles/14642)

## <span id="jobs-toc-heading-2" data-jobs-toc="v2">1、本地查看 Mysql 数据库 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

*参见 `MacOS-MySql.md`*

### <span id="jobs-toc-heading-3" data-jobs-toc="v2">1.1、**启动/关闭/重启 Mysql 服务（大前提）** <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

```mysql
brew services restart mysql // 重启MySQL
brew services stop mysql // 关闭MySQL
brew services start mysql // 启动MySQL

或者

(sudo) mysql.server stop // 关闭MySQL
(sudo) mysql.server start // 启动MySQL
(sudo) mysql.server restart // 重启MySQL
```

### <span id="jobs-toc-heading-4" data-jobs-toc="v2">1.2、**命令行进入 Mysql 数据库** <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

```mysql
MySQL -u root -p
```

## <span id="jobs-toc-heading-5" data-jobs-toc="v2">2、下载 Mysql 的驱动包 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

```go
go get github.com/go-sql-driver/mysql
```

## <span id="jobs-toc-heading-6" data-jobs-toc="v2">3、建表和字段 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

```mysql
CREATE TABLE IF NOT EXISTS `test`.`user` (
 `user_id` INT(11) UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '用户编号',
 `user_name` VARCHAR(45) NOT NULL COMMENT '用户名称',
 `user_age` TINYINT(3) UNSIGNED NOT NULL DEFAULT 0 COMMENT '用户年龄',
 `user_sex` TINYINT(3) UNSIGNED NOT NULL DEFAULT 0 COMMENT '用户性别',
 PRIMARY KEY (`user_id`))
 ENGINE = InnoDB
 AUTO_INCREMENT = 1
 DEFAULT CHARACTER SET = utf8
 COLLATE = utf8_general_ci
 COMMENT = '用户表'
```

## <span id="jobs-toc-heading-7" data-jobs-toc="v2">4、数据库的操作代码 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

### <span id="jobs-toc-heading-8" data-jobs-toc="v2">4.1、**对数据的增（insert）操作** <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

```go
package main
import (
    "fmt"
    "database/sql"
    //导入mysql的驱动
    _ "github.com/go-sql-driver/mysql" 
)

func main(){
    //使用database/sql包中的Open连接数据库
    db,err := sql.Open("mysql","root:root@tcp(localhost:3306)/test?charset=utf8")
    if err != nil {
        fmt.Println("连接数据库失败:",err)
        return 
    }
    //使用DB结构体实例方法Prepare预处理插入,Prepare会返回一个stmt对象
    stmt,err := db.Prepare("insert into `user`(user_name,user_age,user_sex)values(?,?,?)")
    if err!=nil{
        fmt.Println("预处理失败:",err)
        return         
    }
    //使用Stmt对象执行预处理参数
    result,err := stmt.Exec("pengjin",33,"男")
    if err!=nil{
        fmt.Println("执行预处理失败:",err)
        return         
    }else{
        rows,_ := result.RowsAffected()
        fmt.Println("执行成功,影响行数",rows,"行" )
    }
}
```

### <span id="jobs-toc-heading-9" data-jobs-toc="v2">4.2、**实现对数据的删（delete）操作** <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

```go
package main
import (
    "fmt"
    "database/sql"
    //导入mysql的驱动
    _ "github.com/go-sql-driver/mysql" 
)

func main(){
    //使用database/sql包中的Open连接数据库
    db,err := sql.Open("mysql","root:root@tcp(localhost:3306)/test?charset=utf8")
    if err != nil {
        fmt.Println("连接数据库失败:",err)
        return 
    }
    //直接调用db实例中的Exec方法实现预处理
    result,err := db.Exec("delete from `user` where user_id=?",1)
    if err!=nil{
        fmt.Println("预处理失败:",err)
        return         
    }

    if err!=nil{
        fmt.Println("执行预处理失败:",err)
        return         
    }else{
        rows,_ := result.RowsAffected()
        fmt.Println("执行成功,影响行数",rows,"行" )
    }
}
```

### <span id="jobs-toc-heading-10" data-jobs-toc="v2">4.3、**实现对数据库的改（update）操作** <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

```go
package main
import (
    "fmt"
    "database/sql"
    //导入mysql的驱动
    _ "github.com/go-sql-driver/mysql" 
)

func main(){
    //使用database/sql包中的Open连接数据库
    db,err := sql.Open("mysql","root:root@tcp(localhost:3306)/test?charset=utf8")
    if err != nil {
        fmt.Println("连接数据库失败:",err)
        return 
    }
    //直接调用db实例中的Exec方法实现预处理
    result,err := db.Exec("update `user` set user_age=?,user_name=? where user_id=?",
    34,"zhangsan",2)
    if err!=nil{
        fmt.Println("预处理失败:",err)
        return         
    }

    if err!=nil{
        fmt.Println("执行预处理失败:",err)
        return         
    }else{
        rows,_ := result.RowsAffected()
        fmt.Println("执行成功,影响行数",rows,"行" )
    }
}
```

## 5、<span id="章节索引">章节索引</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- [利用 Golang 向 Mysql 数据库 增/删/改 数据](#利用-golang-向-mysql-数据库-增删改-数据)
  - [1、本地查看 Mysql 数据库](#1本地查看-mysql-数据库)
    - [1.1、**启动/关闭/重启 Mysql 服务（大前提）**](#11启动关闭重启-mysql-服务大前提)
    - [1.2、**命令行进入 Mysql 数据库**](#12命令行进入-mysql-数据库)
  - [2、下载 Mysql 的驱动包](#2下载-mysql-的驱动包)
  - [3、建表和字段](#3建表和字段)
  - [4、数据库的操作代码](#4数据库的操作代码)
    - [4.1、**对数据的增（insert）操作**](#41对数据的增insert操作)
    - [4.2、**实现对数据的删（delete）操作**](#42实现对数据的删delete操作)
    - [4.3、**实现对数据库的改（update）操作**](#43实现对数据库的改update操作)

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>
