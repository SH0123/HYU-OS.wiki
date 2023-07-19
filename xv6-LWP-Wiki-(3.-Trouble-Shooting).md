### 3 - 1. thread 생성에 따른 address space sz 값 쓰레드간의 동기화

같은 pid값을 갖는 thread들은 같은 sz 값을 공유해야합니다.

thread_create을 통해 thread를 생성할 때, 기존에 작성한 코드에서는 thread를 생성하여 sz가 변했음에도 불구하고 쓰레드간의 sz 변수 값을 동기화해주지 않았었습니다.

이 때문에 아래처럼 thread가 생성되었음에도 불구하고 sz값은 thread 1개 생성되었을 때의 크기만큼만 차지하고 있었고, 이로 인하여 문제가 생겼습니다.

![Untitled 20](https://github.com/SH0123/HYU-OS/assets/26588989/5ad94015-3f7b-46f2-b0f5-06b4786f8cec)



이를 해결하기 위해서 아래의 코드를 추가하였습니다. 

```c
nthread->shared_info->sz = sz;
```

### 3 - 2. thread의 sleep과 join

thread_join과 thread_exit에서 기존에는 아래처럼 코드를 작성했습니다.

thread를 회수하기 위해서 기다리고 깨워지는 존재를 부모 프로세스로 정해놨었습니다.

```c
void 
thread_exit(void *retval)
{
	// ... 생략

  // wakeup parents
  wakeup1(cthread->parent);

  // set this thread state zombie
  cthread->state = ZOMBIE;

  // sched
  sched();
  panic("zomebie exit");
}
```

```c
int
thread_join(thread_t thread, void **retval)
{
  struct proc *p;
  struct proc *tmp;
  struct proc *cthread = myproc();

	// ... 생략

    sleep(cthread->parent, &ptable.lock);
  }
}
```

아래의 그림처럼 thread_join에서 자원을 회수 하도록 코드를 작성해야 했습니다.

그렇게 해야 모든 thread_join이 올바르게 동작을 하고 프로그램이 종료됩니다.

![Untitled 21](https://github.com/SH0123/HYU-OS/assets/26588989/15ac18d2-2ae6-4caa-88a1-256868aeab2a)


하지만 위의 코드는 아래의 그림처럼 작동하고 있습니다.

![Untitled 22](https://github.com/SH0123/HYU-OS/assets/26588989/365a1784-907b-40ba-9cf1-8218b2dcc81f)


이렇게 하다보니 thread_exit이 호출되고 sched()가 호출되었을 때 thread_join에서 자원을 회수하는 경우 외에도 생각하지 못한 상황이 발생했습니다.

wait() 함수에서 sleep 상태로 있던 부모 프로세스가 깨어나서 해당 thread를 정리하려했고, 이 때문에 thread_join이 올바르게 진행되지 못해 sleep 상태에서 깨어나지 못하게 되어버렸습니다.

<img width="720" alt="Untitled 23" src="https://github.com/SH0123/HYU-OS/assets/26588989/7a39e975-fdec-450d-8287-213d305a7002">


이런 문제를 해결하기 위해서 thread의 자원을 회수해주는 대상을, 아래의 코드처럼 해당 쓰레드를 생성한 쓰레드로 코드를 수정했고 문제가 해결되었습니다.

```c
void 
thread_exit(void *retval)
{
	// ... 생략

  // wakeup th_main
  wakeup1(cthread->th_main);

  // ... 생략
}

int
thread_join(thread_t thread, void **retval)
{
	// ... 생략
    sleep(cthread->th_main, &ptable.lock);
  }
}
```