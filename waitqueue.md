[Home](#wiki/Linux-kernel-rehearsal)
[Set up access to private repos](#set-up-access-to-private-repos)

```
static DECLARE_WAIT_QUEUE_HEAD(my_wq);
static int data_ready;

int consumer(void)
{
    pr_info("Waiting...\n");

    wait_event(my_wq, data_ready);

    pr_info("Woken up!\n");
    return 0;
}

void producer(void)
{
    msleep(1000);

    data_ready = 1;
    wake_up(&my_wq);
}
```