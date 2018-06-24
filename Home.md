
# ioredis_express
use ioredis in Express successful

ioredis在redis中操作指南，redis客户端使用RedisDesktopManager，redis在express中的用法参考菜鸟教程实现。  


##### 1.1 在config文件夹中新建redisClient文件

```
var Redis = require('ioredis');
var redis = new Redis();
module.exports = redis;
```
##### 1.2 在需要引入的文件中引入

```
var redis = require('../config/redisClient');
```