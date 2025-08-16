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

关于添加定时事件，文件事件，睡前，睡后事件 这里就不过多介绍了

这里主要了解ae_main函数  （ae的一切）

```c
#define AE_FILE_EVENTS (1<<0)
#define AE_TIME_EVENTS (1<<1)
#define AE_ALL_EVENTS (AE_FILE_EVENTS|AE_TIME_EVENTS)
void ae_main(ae_event_loop_t *eventLoop) {
    eventLoop->stop = 0;
    while (!eventLoop->stop) {                                       //一直循环
        ae_process_events(eventLoop, AE_ALL_EVENTS|
                                   AE_CALL_BEFORE_SLEEP|
                                   AE_CALL_AFTER_SLEEP);             //处理事件包括 文件事件 | 定时器 | 睡前 | 睡后  事件 
    }
}

```
