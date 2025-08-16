1. [zmalloc模块](url)
   1. api定义
   2. 底层实现
      1. glibc
      2. jemalloc
2. [sds模块]()
3. [ae模块](https://github.com/qiongtubao/latte_c/wiki/ae%E6%A8%A1%E5%9D%97)
   1. [整体流程和用法](https://github.com/qiongtubao/latte_c/wiki/ae-%E6%95%B4%E4%BD%93%E6%B5%81%E7%A8%8B)
   2. 事件
      1. file
      2. time
      3. before_sleep
      4. after_sleep 
   3. api定义
   3. api底层实现
      1. epoll(linux内核）
      2. iouring(linux 5.x内核）
      3. kqueue(mac os)
      4. select(通用）
4. [object模块]()
   1. vector
   2. list
   3. tree 
   4. dict
5. [config模块]()
   1. sds
   2. int64
   3. sds数组
   4. 
