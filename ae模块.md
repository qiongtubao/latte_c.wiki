ae模块主要是事件驱动引擎

从用法中了解如何使用， 下面是最简单的用法

``` c

ae_event_loop_t* el = ae_event_loop_new(1024);   //创建事件循环对象，  1024表示最多打开1024个fd （进程文件句柄）
/* 先通过
   ae_time_event_new ,
   ae_file_event_new, 
   ae_add_before_sleep_task, 
   ae_add_after_sleep_task 
  添加事件之后 再运行*/
ae_main(el);                                     //这里是一直while 循环处理事件  除非中间调用aestop 才会停止
ae_event_loop_delete(el);                        //释放掉事件循环对象

```
