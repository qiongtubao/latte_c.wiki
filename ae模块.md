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
关于ae_process_events  我们这里抓重点的讲

```c
int ae_process_events(ae_event_loop_t *eventLoop, int flags) {
   int processed = 0;
   ae_api_before_sleep();         //           获得事件之前 api触发事件
   ae_do_before_sleep(eventLoop); //           用户定义的获得事件前触发的事件
   numevents = ae_api_poll(eventLoop, tvp);    //获得事件 以及个数
   ae_do_after_sleep(eventLoop);  //           用户定义的获得事件后触发的事件
   for (j = 0; j < numevents; j++) {           //循环处理事件
        ae_file_event_t *fe = &eventLoop->events[eventLoop->fired[j].fd]; //返回的事件存储在eventLoop->fired数组内
        ...
        fe->rfileProc(eventLoop,fd,fe->clientData,mask);   //触发用户定义的文件读事件
        ...
        fe->wfileProc(eventLoop,fd,fe->clientData,mask);   //触发用户定义的写事件
        processed++;
   } 
   ae_api_after_sleep(eventLoop);              // 事件处理完后的触发的事件
   processed += process_time_events(eventLoop);//处理定时器事件
   return processed;                           //返回处理的事件个数
}
```

