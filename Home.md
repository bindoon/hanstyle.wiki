Welcome to the hanstyle wiki!

## 接口文档

http://121.41.83.170:3000/

url: /login
method: POST

| 参数           | 描述           | 值  |
| ------------- |:-------------: | -----:|
| otype        |ajax接口必填           | json  |
| email        |邮箱作为唯一           |  |
| password      |密码          |  |


url: /register
method: POST

| 参数           | 描述           | 值  |
| ------------- |:-------------: | -----:|
| otype        |ajax接口必填           | json  |
| email        |邮箱作为唯一           |  |
| nickname      |昵称          |  |
| password      |密码          |  |

url: /getindex
method: get
返回：
first:第一个楼层
second：第二个楼层
third：第三个楼层

###首页接口：http://121.41.83.170:3000/getindex
###配置后台url：  http://121.41.83.170:3000/insertIndex