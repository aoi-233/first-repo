## go
### 不要打分号
### 变量定义和类型
+ var a int（a默认0）
+ var a int= 10
+ var a =10
+ var a, b = 10, 3.14
+ var(
+ 	a = 10
+ 	b = 20
+ )
+ a := 10 仅限函数内部
+ 不初始化 默认零 不论函数内外部
+ fmt.Printf("%T",a)输出类型
+ 变量定义了就要使用

### 导包
+ import (
+ 	"fmt"
+ 	"time"
+ )
+ import  "fmt"
+ import .
+ import aa (别名)
+ import _
+ 
+ 函数的左括号和函数名同行
+ 导包打双引号
+ 导包可以取别名
+ ![image-20261209210833891](assets/image-20261209210833891.png)
+ 加.  可以使得在调用函数时 不引用包名
+ 包导入一定要有使用（不包括init）
+ 除非导包前加 _ 下划线

### 常量
+ const（）关键字 iota 每行的iota都会累加1，第一行默认值为0
+ const（
+ 	a = iota
+ 	b
+ 	c
+ ）
+ **（a=0，b=1，c=2）**
+ iota也可以进行数乘 x * iota
+ const（
+ 	a,b = iota+1, iota +2   **1,2**
+ 	c,d     **2,3**
+ 	e,f      **4,5**
+ 	g,h = iota * 2, iota * 3     **8,12**
+ )

### 函数
+ 数据类型写在变量后面
 ```
 go
 func fool(a string, b int) int{
	c := 10
   return c
 }
 
 func fool2(a string, b int) (int, int){
	return 6,7
 }
 
 func fool3()(r1 int, r2 int)//(r1,r2 int){
 	r1 = 10
 	r2 = 10
 	return
 	// return 10,20
 }
```

+ init 优先main函数执行
+ ![image-20261209210245539](assets/image-20261209210245539.png)

### 指针
+ ![image-20261209212809421](image-20261209212809421.png)
+ 未初始化 默认为0
+ 
