# Welcome to the gin-based-login-register wiki!

## the aim of the code is to estublish a sign-in page
### created by goland
```
package main

import (
	"github.com/gin-contrib/cors"
	"github.com/gin-gonic/gin"
	"gorm.io/driver/mysql"
	"gorm.io/gorm"
	"gorm.io/gorm/logger"
)

type User struct {
	ID       uint `gorm:"primarykey;AUTO_INCREMENT"`
	Name     string
	Password string
}

func register(context *gin.Context) {
	dsn := "root:jh407115@tcp(127.0.0.1:3306)/demo?charset=utf8mb4&parseTime=True&loc=Local"
	db, _ := gorm.Open(mysql.Open(dsn), &gorm.Config{
		Logger: logger.Default.LogMode(logger.Info),
	})
	db.AutoMigrate(&User{})
	u := User{}
	context.BindJSON(&u)
	rse := db.Where("name = ? AND password = ?", u.Name, u.Password).First(&User{})
	if rse.RowsAffected != 0 {
		context.JSON(200, gin.H{
			"msg": "登陆成功",
		})
	} else {
		context.JSON(200, gin.H{
			"msg": "登陆失败，用户名或密码不正确!",
		})
	}
}
func login(context *gin.Context) {
	dsn := "root:jh407115@tcp(127.0.0.1:3306)/demo?charset=utf8mb4&parseTime=True&loc=Local"
	db, _ := gorm.Open(mysql.Open(dsn), &gorm.Config{
		Logger: logger.Default.LogMode(logger.Info),
	})
	db.AutoMigrate(&User{})
	u := User{}
	context.BindJSON(&u)
	//查询用户名
	res := db.Where("name = ?", u.Name).First(&User{})
	if res.RowsAffected != 0 {
		context.JSON(200, gin.H{
			"msg": "注册失败，用户名已存在！",
		})
	} else {
		db.Create(&u)
		context.JSON(200, gin.H{
			"msg": "注册成功",
		})
	}

}
func main() {
	server := gin.Default()
	server.Use(cors.Default())
	//注册
	server.POST("/user/register", register)
	//登录
	server.POST("/user/login", login)
	server.Run(":8080")
}
```
run it you'll recieve msg like this:
`[GIN-debug] Listening and serving HTTP on :8080`

then we need a html to show us the result of this api
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>User Registration and Login</title>
    <script>
        // 注册功能函数
        function registerUser() {
            var name = document.getElementById('register-name').value;
            var password = document.getElementById('register-password').value;

            var userData = {
                Name: name,
                Password: password
            };

            var xhr = new XMLHttpRequest();
            xhr.open('POST', 'http://localhost:8080/user/register', true);
            xhr.setRequestHeader('Content-Type', 'application/json');

            xhr.onload = function () {
                if (xhr.status === 200) {
                    alert(JSON.parse(xhr.responseText).msg);
                } else {
                    alert('Error: ' + xhr.statusText);
                }
            };

            xhr.send(JSON.stringify(userData));
        }

        // 登录功能函数
        function loginUser() {
            var loginName = document.getElementById('login-name').value;
            var loginPassword = document.getElementById('login-password').value;

            var loginData = {
                Name: loginName,
                Password: loginPassword
            };

            var xhr = new XMLHttpRequest();
            xhr.open('POST', 'http://localhost:8080/user/login', true);
            xhr.setRequestHeader('Content-Type', 'application/json');

            xhr.onload = function () {
                if (xhr.status === 200) {
                    var response = JSON.parse(xhr.responseText);
                    if (response.success) {
                        alert('注册成功！');
                        // 这里可以添加登录成功后的处理逻辑，比如跳转到另一个页面
                    } else {
                        alert('注册失败：' + response.msg);
                    }
                } else {
                    alert('Error: ' + xhr.statusText);
                }
            };

            xhr.send(JSON.stringify(loginData));
        }
    </script>
</head>
<body>
<h1>用户注册和登录</h1>

<!-- 注册表单 -->
<form>
    <h2>注册</h2>
    <label for="register-name">姓名:</label>
    <input type="text" id="register-name" name="register-name" required><br><br>
    <label for="register-password">密码:</label>
    <input type="password" id="register-password" name="register-password" required><br><br>
    <input type="button" value="注册" onclick="registerUser()">
</form>

<!-- 登录表单 -->
<form>
    <h2>登录</h2>
    <label for="login-name">姓名:</label>
    <input type="text" id="login-name" name="login-name" required><br><br>
    <label for="login-password">密码:</label>
    <input type="password" id="login-password" name="login-password" required><br><br>
    <input type="button" value="登录" onclick="loginUser()">
</form>

</body>
</html>
```
After start u can check the result by visit `127.0.0.0:8080/login/register`
then you will see like this:
<img width="609" alt="600D7FED235CC0B2AE44AAB0DECBB60C" src="https://github.com/MuelsyseJay/gin-based-login-register/assets/162792962/1375a7d0-80f3-4e73-9894-f0d1f684a02e">
we can sign in or log in.
