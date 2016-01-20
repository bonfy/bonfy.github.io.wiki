# build-web-application-with-golang

## 写在最前
> [build-web-application-with-golang](https://astaxie.gitbooks.io/build-web-application-with-golang/content/zh/index.html)

> 作者 [astaxie](https://github.com/astaxie) 惊喜的发现location是上海

## 第一章 Go环境配置

## 第二章 Go语言基础

```go
package main

import "fmt"

func main() {
    fmt.Printf("Hello, world or 你好，世界 or καλημ ́ρα κóσμ or こんにちはせかい\n")
}
```

```cmd
go run xx.go
go build -o xx.exe
```

输出：
输出：

```cmd
Hello, world or 你好，世界 or καλημ ́ρα κóσμ or こんにちはせかい
```
Go程序是通过package来组织的

包的概念和Python中的package类似，它们都有一些特别的好处：模块化（能够把你的程序分成多个模块)和可重用性（每个模块都能被其它应用程序反复使用）。

> Go是天生支持UTF-8的，任何字符都可以直接输出，你甚至可以用UTF-8中的任何字符作为标识符。

> Go使用UTF-8字符串和标识符(因为UTF-8的发明者也就是Go的发明者)，所以它天生支持多语言。


## 第三章 Web基础