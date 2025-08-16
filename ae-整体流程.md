从用法中了解如何使用， 最简单的用法

```

ae_event_loop_t* el = ae_event_loop_new(1024);
ae_main(el);
ae_event_loop_delete(el);

```