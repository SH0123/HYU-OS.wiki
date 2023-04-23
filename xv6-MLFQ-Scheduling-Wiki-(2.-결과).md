
# 2.  Result


## 2 - 1. MLFQ

아래 이미지는 MLFQ가 올바르게 동작하는 부분을 보여줍니다.

piaza에 올라온 mlfq_test 유저 프로그램을 동작한 결과로서, 초기에 mlfq0에 존재하던 process들이 mlfq2까지 순차적으로 내려가는 모습입니다.

순서상의 역전이 발생한 부분은 Sleep Queue가 별도로 존재하기 때문에 wakeup1을 호출 할 때 mlfq0, mlfq1에서 기존과 완전히 동일한 순서로 돌아오는것은 보장하지 못하기 때문입니다.

하지만 이렇게 구현하는것이 성능에 큰 영향을 미치지 않을 뿐만 아니라, Sleep Queue를 별도로 만들어 시간 복잡도를 줄이는 문제가 제가 만들어낸 순서상의 역전으로 인해 발생하는 오버헤드 시간을 보완할 수 있습니다.

<img width="677" alt="Untitled 6" src="https://user-images.githubusercontent.com/26588989/233831295-429223b4-7718-47b9-b0ba-5d671ba320ed.png">

## 2 - 2. Priority Boosting

아래 이미지는 100ticks가 지남에따라 올바르게 priority boosting이 일어나는 모습을 보여줍니다.

priority boosting 구현부와 관련해서는 1번의 priority boosting 내용을 참고하시면 됩니다.

2번큐에 존재하던 3, 4번의 프로세스들은 100ticks가 지난뒤에 mlfq0으로 올라가게 됩니다.

<img width="559" alt="Untitled 7" src="https://user-images.githubusercontent.com/26588989/233831310-ba00012c-b4da-4535-b237-eff6fa2c00d4.png">


## 2 - 3. SchedulerLock & SchedulerUnlock

scheduler lock 이 의도대로 잘 실행되는지 아래의 코드를 사용하여 테스트했습니다.

```c
void scheduler_lock_test() {
    schedulerLock(2017029416);
    int pid = fork();
    if(pid == 0) {
        while(1) {
            printf(1, "child is called\n");
        }
    } else {
        while(1) {
            printf(1, "parent is called\n");
        }
    }
}
```

아래 이미지를 통해서 fork()를 호출하기전에 lock을 잡은 부모 프로세스가 진행되다가, priority boosting으로 인해 lock이 풀리면서 자식 프로세스와 번갈아가며 실행되는 모습을 볼 수 있습니다.

<img width="559" alt="Untitled 7" src="https://user-images.githubusercontent.com/26588989/233831319-d87d1694-e460-4f84-a64e-568371ffd62b.png">

scheduler lock과 unlock이 의도대로 잘 실행되는지 아래의 코드를 이용하여 테스트했습니다.

```c
void scheduler_lock_unlock_test() {
    schedulerLock(2017029416);
    int pid = fork();
    if(pid == 0) {
        printf(1, "child is called\n");
    } else {
        printf(1, "parent is called\n");
        schedulerUnlock(2017029416);
        wait();
    }
}
```

아래의 사진을 통해 부모 프로세스가 lock을 잡고 fork 했기 때문에 부모 프로세스가 항상 먼저 실행되다가, unlock을 하자마자 자식 프로세스가 실행되는 모습을 볼 수 있습니다.

<img width="611" alt="%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-04-16_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9 57 09" src="https://user-images.githubusercontent.com/26588989/233831349-deab5428-8b73-46b5-9cce-c54bb2c89c3d.png">

