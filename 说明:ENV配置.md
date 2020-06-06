主要是针对根目录下.evn的配置说明  
```
//数据库配置
DB_TYPE = "mysql" //数据库类型
MYSQL_DRIVER = "mysql" //mysql驱动
MYSQL_HOST = "127.0.0.1" //mysql地址
MYSQL_PORT = "3306"  //mysql端口
MYSQL_DATABASE = "dcrphp"  //mysql数据库
MYSQL_USERNAME = "root"  //mysql用户名
MYSQL_PASSWORD = "root"  //mysql密码
MYSQL_CHARSET = "utf8"  //mysql字符集

//session
SESSION_SAVE_HANDLER //session存放介质
SESSION_SAVE_PATH  //session存放路径
session_life_time  //session有效期

//cache
CACHE_ENABLE //启用cache
CACHE_DRIVER  //cahce介质
MEMCACHE_HOST
MEMCACHE_PORT

MEMCACHED_HOST
MEMCACHED_PORT

MONGODB_HOST
MONGODB_PORT
MONGODB_DATABASE
MONGODB_COLLECTION

PHP_CACHE_PATH
FILE_CACHE_PATH
REDIS_CLUSTER_HOSTS

REDIS_HOST
REDIS_PORT
REDIS_PASSWORD

SQLITE_PATH
SQLITE_DATABASE
```