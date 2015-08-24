Welcome to the hanstyle wiki!

## 接口文档
[登录接口文档](https://github.com/bindoon/hanstyle/wiki/login)


## 数据接口
HOST: http://121.41.83.170:3000/

###接口信息
#### **getindex**

url | method|描述
----|----|----
http://121.41.83.170:3000/getindex | get|首页接口

返回：

参数 | 描述
----|----
无|无

#### **getcategory**

url | method|描述
----|----|----
http://121.41.83.170:3000/getcategory | get|主题集合

返回：

参数 | 描述
----|----
cateid|主题分类id

例：[http://121.41.83.170:3000/getcategory?cateid=1](http://121.41.83.170:3000/getcategory?cateid=1)

#### **getexpert**

url | method|描述
----|----|----
http://121.41.83.170:3000/getexpert | get|专家信息

返回：

参数 | 描述
----|----
expertid|专家id

例：[http://121.41.83.170:3000/getexpert?expertid=301](http://121.41.83.170:3000/getexpert?expertid=301)


#### ** h5文章页 **
url | method|描述
----|----|----
http://121.41.83.170:3000/article/{articleid} | get| 获取文章


参数 | 描述
----|----
articleid|文章id

例：[http://121.41.83.170:3000/article/30](http://121.41.83.170:3000/article/30)
