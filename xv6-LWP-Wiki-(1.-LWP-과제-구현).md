### 1 - 1. 자료구조

**자료구조 선언부**

LWP는 Thread와 똑같은 일을 하는 구조체입니다. 

현재 xv6에서는 Thread가 존재하지 않기 때문에 직접 구현해줘야합니다.

Thread를 구현하기에 앞서 특징에 대해서 알아보면, Thread들은 프로세스와 stack 영역을 제외한 나머지 영역 (자원, 주소공간등)을 모두 공유합니다. 

그렇기 때문에 thread 또한 proc 구조체로 만들것이며, 지금부터 thread를 생성하는 process또한 thread와 같은 존재라고 생각하겠습니다.

위의 정보를 바탕으로 Thread의 생성에 따른 Address Space 구조의 변화를 알아봅시다.

![Untitled 2](https://github.com/SH0123/HYU-OS/assets/26588989/a683b09b-b0ff-4c63-bcce-b3cc963cac34)


프로세스와 해당 프로세스에서 생성한 쓰레드들은 같은 위의 그림처럼 메모리 영역을 공유하게 됩니다.

text, datat, heap영역은 함께 공유하며, 각자만의 user stack과 kernel stack을 갖게 됩니다.

xv6의 Address Space 구조 특성상 Thread가 생성되고 heap 영역에 메모리가 할당되는것이 반복된다면 아래와 같이 조금은 어색한 구조를 볼 수 있게 됩니다.

![Untitled 3](https://github.com/SH0123/HYU-OS/assets/26588989/b66b428c-6ccc-42ab-bc29-89cb0bbffd70)


구조체 자료구조의 코드를 살펴본뒤에 더 자세한 설명을 하도록 하겠습니다.

**th_share**

```c
enum thshare_state { EMPTY, USING };

// process, thread들이 공유하고 한 번 할당된 이후에 변경이 발생할 가능성이 있는 변수들
// threads sharing information
struct th_share {
  uint sz;                     // Size of process memory (bytes)
  struct proc *parent;         // Parent process
  struct file *ofile[NOFILE];  // Open files

  int memory_limit;            // Memory limit for process (including threads)
  int stacksize;
  struct proc *th_family_hd;      // Threads with same pid
  struct proc *th_last;        // Thread at last in family
  enum thshare_state state;    // Whether Using or not
};
```

**proc**

```c
enum procstate { UNUSED, EMBRYO, SLEEPING, RUNNABLE, RUNNING, ZOMBIE };

// Per-process state
struct proc {
  
  char *kstack;                // Bottom of kernel stack for this process
  enum procstate state;        // Process state
  struct trapframe *tf;        // Trap frame for current syscall
  struct context *context;     // swtch() here to run process
  void *chan;                  // If non-zero, sleeping on chan
  int killed;                  // If non-zero, have been killed

	// process, thread들이 공유하지만 한 번 할당된 이후에는 변경이 발생하지 않는 변수들
  pde_t* pgdir;                // Page table
  int pid;                     // Process ID
  char name[16];               // Process name (debugging)
  struct inode *cwd;           // Current directory
  struct th_share *shared_info;           // Threads sharing information

  thread_t tid  ;                 // Thread id
  struct proc *th_next;           // Next thread in th_family
  struct proc *th_main;         // thread that creates threads
  void *retval;                   // retval at exit
};
```

**ptable**

```c
struct {
  struct spinlock lock;
  struct proc proc[NPROC];
  struct th_share th_share[NPROC];
} ptable;
```

위의 구조체에 대해서 아래에 그림과 함께 설명해보겠습니다.

**th_share**

위에서 우리는 프로세스와 쓰레드들이 stack을 제외한 많은 데이터를 공유한다고 했습니다. 

이 때 공유하는 데이터를 효율적으로 관리하기 위해서 th_share이라는 구조체를 만들었고, 쓰레드들은 이 값을 포인터로 참조하여 공유할 수 있게 됩니다.

![Untitled 4](https://github.com/SH0123/HYU-OS/assets/26588989/b0228ff0-fa22-4420-9a30-0a0f87e7f565)


**th_family_hd, th_last, th_next**

thread들은 th_share을 통해서 같은 값들을 공유하고 있습니다.

또한 thread 자원들을 효율적으로 관리하기 위해서 singly linked list로 연결되어 있습니다.

th_family_hd는 thread들을 생성한 process에 연결되어 있고, th_last는 마지막으로 생성한 thread에 연결되어있습니다.

thread는 th_next를 통해서 다음에 생성된 thread를 가리키고있습니다.

![Untitled 5](https://github.com/SH0123/HYU-OS/assets/26588989/0a3ca5d1-2f94-4bfc-a014-7d6c03e990d6)


### 1 - 2. thread_create

우리는 thread_create를 통해서 위에서 본 그림들처럼 thread를 생성합니다.

1) 아래처럼 allocproc()을 통해서 새로운 thread를 생성합니다

```c
if((nthread = allocproc()) == 0) {
    cprintf("fail: thread allocation error\n");
    return -1;
  }
```

2) thread를 생성한 프로세스와 공유하는 데이터들을 할당해줍니다.

그리고 thread만의 user stack을 할당해줍니다

```c
// share same value ex. pgdir, pid, name, shared_info, cwd
  nthread->pgdir = curproc->pgdir;
  nthread->pid = curproc->pid;
  safestrcpy(nthread->name, curproc->name, sizeof(curproc->name));
  nthread->cwd = idup(curproc->cwd);
  nthread->shared_info = curproc->shared_info;
  nthread->th_next = 0;
  nthread->th_main = curproc;

  // allocuvm, check memory_limit for process . reference: exec
  sz = nthread->shared_info->sz;
  sz = PGROUNDUP(sz);
  if((sz = allocuvm(nthread->pgdir, sz, sz + 2*PGSIZE)) == 0) {
    kfree(nthread->kstack);
    nthread->kstack = 0;
    nthread->state = UNUSED;
    release(&ptable.lock);
    return -1;
  }
  clearpteu(nthread->pgdir, (char*)(sz - 2*PGSIZE));
  sp = sz;
```

3) thread family linked list에 새롭게 추가된 thread를 추가합니다

```c
// add thread to thread family
  if(nthread->shared_info->th_family_hd == 0) {
    nthread->shared_info->th_family_hd = nthread;
    nthread->shared_info->th_last = nthread;
  } else {
    nthread->shared_info->th_last->th_next = nthread;
    nthread->shared_info->th_last = nthread;
  }
```

4) start routine에서 thread가 시작하도록 하기 위해서 trapframe의 eip에 해당 start routine의 주소값을 할당해줍니다.

```c
// stack push argument, fake return pc . reference: exec
  sp -= 4;
  *((uint *)sp) = (uint)(arg);
  sp -= 4;
  *((uint *)sp) = 0xffffffff; // fake return PC

  // set trapframe ex. eip, esp
  nthread->shared_info->sz = sz;
  *nthread->tf = *curproc->tf;
  nthread->tf->eip = (uint)start_routine;
  nthread->tf->esp = sp;
  *thread = nthread->tid;
```

exec 함수, fork 함수, 아래의 그림을 참조하여 위와 같은 코드를 작성했습니다.

<img width="519" alt="Untitled 6" src="https://github.com/SH0123/HYU-OS/assets/26588989/fdf73707-decb-4b20-ae73-db154179970f">


### 1 - 3. thread_exit

thread는 thread_exit을 통해서 thread를 정리할 수 있습니다.

이 때 자원을 회수하기 위해서 thread를 생성해준 th_main을 깨워줘야합니다.

그리고 ZOMBIE 상태로 만들어 더 이상 스케쥴링이 되지 못하게 하며, thread_join에서 자원 회수가 될 수 있도록 합니다.

```c
void 
thread_exit(void *retval)
{
  struct proc *cthread = myproc();

  if(cthread->th_main == cthread) {
    cprintf("fail: proc %d(tid %d) is main thread, so it cannot call thread_exit\n", cthread->pid, cthread->tid);
    return;
  }

  // deal with cwd
  begin_op();
  iput(cthread->cwd);
  end_op();
  cthread->cwd = 0;

  acquire(&ptable.lock);
  // store retval
  cthread->retval = retval;

  // wakeup parents
  wakeup1(cthread->th_main);

  // set this thread state zombie
  cthread->state = ZOMBIE;

  // sched
  sched();
  panic("zomebie exit");
}
```

### 1 - 4. thread_join

thread_join에서는 thread를 생성한 thread가 sleep 상태로 있다가, thread_exit을 하여 ZOMBIE 상태가 되는 thread가 생기게 되면 자원 회수를 하게 됩니다.

그리고 thread family로 묶여있던 linked list에서 해당 thread를 제외시킵니다.

![Untitled 7](https://github.com/SH0123/HYU-OS/assets/26588989/8dbbe9b5-babf-4ae9-bf38-0ce71c5fd995)


```c
int
thread_join(thread_t thread, void **retval)
{
  struct proc *p;
  struct proc *tmp;
  struct proc *cthread = myproc();

  acquire(&ptable.lock);

  for(;;) {
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
      if(p->tid != thread)
        continue;
      if(p->state == ZOMBIE) {
        *retval = p->retval;
        kfree(p->kstack);
        p->kstack = 0;
        p->pid = 0;
        p->name[0] = 0;
        p->killed = 0;
        p->state = UNUSED;
        p->tid = 0;
        p->th_next = 0;
        p->retval = 0;
        p->th_main = 0;

        // threads family linked list set
        delete_thread(p);

        release(&ptable.lock);
        return 0;
      }
    }

    if(cthread->killed) {
      release(&ptable.lock);
      return -1;
    }
    
    sleep(cthread->th_main, &ptable.lock);
  }
}
```

### 1 - 5. systemcalls

systemcall 중에서 exit과 kill은 프로세스를 죽이겠다고 선언하는 부분에서 비슷한 역할을 합니다.

각각이 어떤 과정을 통해서 프로세스를 죽이는지 살펴본 뒤에, thread와 공존하기 위해서 systemcall을 어떻게 수정했는지 살펴봅시다.

**exit** 

1) exit을 호출하면 해당 프로세스가 죽은뒤에 자원을 회수해줄 부모 프로세스를 깨워줍니다.

2) 곧 죽게될 프로세스의 자식 프로세스들을 initproc의 자식들로 만들어줍니다. (자식 프로세스들이 죽을 때 자원회수를 해줄 프로세스가 있어야하기 때문에)

3) 죽게될 프로세스의 상태를 zombie로 바꿔줍니다.

```c
void
exit(void)
{
  struct proc *curproc = myproc();
  
	...

  // 1. Parent might be sleeping in wait().
  wakeup1(curproc->shared_info->parent);

  // 2. Pass abandoned children to init.
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->shared_info->parent == curproc){
      p->shared_info->parent = initproc;
      if(p->state == ZOMBIE)
        wakeup1(initproc);
    }
  }

	// 3. Set zombie
  p->state = ZOMBIE;
  sched();
}
```

이렇게 exit이 호출된 이후에 sched()를 통해서 스케쥴링이 발생하게 되고, 1)에서 깨웠던 부모 프로세스들로 스케쥴링 될 가능성이 생깁니다.

부모 프로세스들은 기존에 wait() 함수에서 sleep 하고 있다가 깨어나 함수를 실행하게 됩니다. 

아래의 코드를 통해 자세히 알아보겠습니다.

```c
int
wait(void)
{
  struct proc *p;
  struct th_share *shared_info;
  int havekids, pid, fd, zombiekids;
  struct proc *curproc = myproc();
  
  acquire(&ptable.lock);
  for(;;){
    // Scan through table looking for exited children.
    havekids = 0;
    zombiekids = 0;
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->shared_info->parent != curproc)
        continue;
      havekids = 1;
      if(p->state == ZOMBIE){
        // ZOMBIE 프로세스들 자원 회수
				...
        }
      }
    }
		
		...

    // Wait for children to exit.  (See wakeup1 call in proc_exit.)
    sleep(curproc, &ptable.lock);  //DOC: wait-sleep
  }
}
```

sleep 상태에서 깨어난 부모 프로세스들은 ZOMBIE 상태의 자식프로세스들을 발견하게 되면, 자원을 회수하고 메모리를 해제하게 됩니다.

그렇다면 우리는 thread가 exit을 호출했을 때 어떻게 쓰레드들을 처리해주면 좋을까요?

같은 pid 값을 가진 thread들을 모두 자원 해제를 해주고싶습니다. 그렇기 때문에 linked list로 연결된 thread들을 순회하며 상태를 ZOMBIE로 바꿔주겠습니다. 

아래의 그림처럼 해보겠습니다.

![Untitled 8](https://github.com/SH0123/HYU-OS/assets/26588989/34a31f9d-3d50-4c34-bb85-22a225ec3454)


위의 그림처럼 구현하기 위해서 kill 함수에 아래의 코드를 추가해주겠습니다.

```c
void
exit(void)
{
	...
	// Set all proc(same pid with curproc) family state as ZOMBIE
  for(p = curproc->shared_info->th_family_hd; p != 0; p = p->th_next) {
    p->state = ZOMBIE;
  }
	...
}
```

**kill**

kill 함수를 호출하면 해당 pid 값을 가진 프로세스를 찾아 killed 값을 1로 세팅해줍니다.

```c
int
kill(int pid)
{
  struct proc *p;
  struct proc *tmp;
  int findproc;

  acquire(&ptable.lock);
  findproc = 0;
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == pid){
      p->killed = 1;
      findproc = 1;
      break;
    }
  }
	...
}
```

그 뒤에 scheduling이 될 타이밍이 되면 trap.c 의 아래 코드를 통해서 exit 함수를 호출하게 됩니다.

```c
// Force process exit if it has been killed and is in user space.
  // (If it is still executing in the kernel, let it keep running
  // until it gets to the regular system call return.)
  if(myproc() && myproc()->killed && (tf->cs&3) == DPL_USER)
    exit();
```

kill을 호출했을 때도 exit을 호출했을 때와 마찬가지로 같은 pid 값을 가진 thread들을 모두 죽이고 자원회수를 하고싶습니다.

그렇기 때문에 아래의 그림처럼 linked list로 연결된 thread들을 순회하며 killed 상태를 1로 만들어줍니다.

![Untitled 9](https://github.com/SH0123/HYU-OS/assets/26588989/5f44a5fc-fedd-4dac-b8e3-8b7a45f4c327)


이 부분을 구현한 코드를 아래에서 살펴보겠습니다.

```c
// Wake process from sleep if necessary.
  if(findproc != 0) {
    for(tmp = p->shared_info->th_family_hd; tmp != 0; tmp = tmp->th_next) {
      tmp->killed = 1;
      if(tmp->state == SLEEPING)
        tmp->state = RUNNABLE;
    }
    release(&ptable.lock);
    return 0;
  }
```

**exec**

thread에서 exec이 호출되면 해당 쓰레드를 제외한 나머지 쓰레드들은 모두 자원이 회수되고, 죽어야합니다.

그리고 남아있는 thread에서 새로운 프로그램이 시작되어야 합니다.

아래의 그림에서  thread2, 3, 4, 5를 만들어낸 메인 프로세스는 thread1입니다.

이 상황에서 thread2, thread3에서 exec을 호출했다고 가정해보겠습니다.

![Untitled 10](https://github.com/SH0123/HYU-OS/assets/26588989/02862add-e618-4e88-b86e-357d1798df0e)


exec을 호출하고 새로운 프로그램을 실행할 수 있는 thread는 단 하나여야하기 때문에 

thread2, thread3에서 동시에 exec을 호출하지 못하도록 해야합니다.

thread2만 놔두고 나머지 thread들을 모두 아래처럼 zombie 상태로 만들어 정리해줍시다.

![Untitled 11](https://github.com/SH0123/HYU-OS/assets/26588989/c98fe1ba-2c01-4def-9e51-750003d91ed1)


그리고 exec을 호출했던 thread2를 main thread로 만들고, thread family에서 유일한 thread로 만들어줍니다.

![Untitled 12](https://github.com/SH0123/HYU-OS/assets/26588989/0aa4bb15-b60d-446b-a6e6-f05b767375e4)


이의 과정을 아래에 코드로 작성해봤습니다.

```c
int
kill_threads(struct proc* curproc)
{

  for(struct proc *p = curproc->shared_info->th_family_hd; p != 0; p = p->th_next) {
    if(p != curproc) {
      p->state = ZOMBIE;
    }
  }

  curproc->shared_info->th_last = curproc;
  curproc->shared_info->th_family_hd = curproc;
  curproc->th_main = curproc;
  curproc->th_next = 0;
  curproc->shared_info->memory_limit = 0;
  return 0;
}
```

#