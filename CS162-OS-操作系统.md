# 操作系统学习

## 参考资料
视频的选择：  
https://www.youtube.com/watch?v=pPzVV2kkGHc&list=PLF2K2xZjNEf97A_uBCwEl61sdxWVP7VWC&index=1  
2020年，够新。授课者英语母语，这种声音模式方便信息的传输和接收。内容跟2017年一样齐全，分类合理。

https://www.youtube.com/watch?v=5D6-Br8PgMQ&list=PLRdybCcWDFzCag9A0h1m9QYaujD0xefgM&index=3  
2017年，比较旧了。背景声音嘈杂。讲者年轻，咳嗽音在2x倍速下有点明显。讲解起来可能不够融会贯通。

https://www.youtube.com/watch?v=YfHY0pvpRkk  
链接出自csdiy网站。只有第一集。链接是unlisted。据说教授是大佬，但口音比较难以倍速听。

自学的大本营：  
https://csdiy.wiki/%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F/CS162/  
https://www.learncs.site/docs/curriculum-resource/cs162  

## 经验与感悟 理性与感性
用你的母语或者方言思考和阅读。这样搭建起来的知识，更接近于你底层的神经元簇。  
善用谷歌全页翻译。
- 这样学习效率更高。
- 不要逞强偏要逐字啃英文原文，影响了全局整体的理解吸收。
- 学习是给自己看的，不是向社会或者雇主证明什么。
- 人生只有几十年，不值得于细节处浪费时间。即便你按自己理想主义的方式，百分百掌握了全部的细节，最后也是一抔土。
- 我雅思阅读8分，还有Painter语法分词工具辅助，依然觉得理解英语文字本身很影响速度和全文的快速理解。

```
INTP的Ti功能是一个理解的能力（认知、接受），不是一个创造的能力。理解事物之间的关系。理解各种理论、真理，还能进行甄别。  
不是叫你做理论发明家、闭门造车、编造出什么来、自己发明出什么高级的高难度的解法。  
Ti去理解他人的想法、解题思路，融会贯通。进而刺激和丰富Ne直觉，创造发现联系和真理。
ref: https://v.douyin.com/iyVar8mP/  
```

你不会因为聪明、自己想出问题的解决方法而得到奖赏、金钱、升职、reward、positive feedback。企业工程界要的是你身经百战了解各种前人提供的解题思路，帮他把功能设计实现出来，知道哪种设计方式更好避免bug，好卖钱。  

Mr. Young的安排，是每门安排1.5周，60h/周\~熟练后35h/周，学完一门课程。内容有：视频、项目、期中期末。50分过。大多数学校60%或65%算你掌握（亦即不挂科）。  
先快速拓展广度，这足以令INTP和聪明人融会贯通了。再按自己的兴趣钻研某一方面。你要了解、见过一个东西，才好发挥你的临场推导联想扩展创新能力。  
既然本科知识迟早会忘记，那学一个大概，有印象就足够了。你知道解题方向，具体工作用到的时候，会google会提示词工程足够了。   
所以按我的理论，看视频足够了。1.5x\~2x倍速。不懂的地方10s回看、问ChatGPT。


## 学习案例 进展
我本身很幸运学过了`ENGI 9875 Real-time Operating Systems`，有了一定的OS基础。  
27集/7天=3.8 平均每天要学4集。  

```
2025/01/09 L1完成。1.75倍速
2025/01/09 L2完成。1.75倍速
2025/01/09 L3完成。1.75倍速
2025/01/10 L4
2025/01/10 L5
2025/01/10 L6
2025/01/10 L6.5
2025/01/10 L7 1.5x
2025/01/11 L8 1.5x



```

## 学习总结与感悟
```
进程作为执行的unit。  
OS对底层硬件所做的抽象：线程 地址空间 文件 管道 (CPU MEM Storage Network)
进程：container 线程：执行者
地址空间 转换封装
双模式 (kernel mode v.s. user mode)、多模式（VM/docker） 对程序进行管理和隔离
进程切换动机：yield，打断，timer，syscall，IO，出错
PCB工作台切换
PCB (Process Control块): 
    PC (program counter / next(inst))
    SP (stack pointer / -> local var.)
    Register
    Register附属标记位 (<>=)
    FH file handler
    ...

single core context:
    don' worry about multi-core when study multi threading spawn join.

多线程：
    共享：
        data segment
        code segment
        heap
        IO
    单独：
        TCB
        new registers
        new stack

interleaving 编织竹席
多线程竞走状态：保证编码时逻辑就已经正确 correctness by design
locking:
    wait for lock: blocking state (sleep)
    IO: waiting state
pthread_create()

[thread_]fork() forks process, not threads.
kernel -> init() process -> start other processes


semaphore: 客厢容量. down(): 踩踏 压下. up() 离开. down会block；up会wakeup down的等待线程
PCB: + file mapping, cwd
only the thread that did fork() is recreated in the new process

fd <-> ofd
thread pool
concurrency: 翻译成轮流才对
parallelism: 并行 并排

semaphore: 放行线路总数 1:等同于锁 >1: 等待后续事件发生

1. lock的实现，kernel层，利用disable interrupt：
利用单核只有1个线程在运行的特性，原子化包裹{lock==BUSY? lock=BUSY}. 2条语句要连续不能中断，如何实现原子化？用到disable interruption {} enable interruption. 
lock.acquire(busy? sleep()), sleep()会调用kernel里的scheduler，scheduler唤起另一个进程，规定enable interruption是新进程的责任。
缺点：调用syscall和涉及context switch，限制了每秒钟课创建的锁和多线程的数量。
disk to pull data into mem: a million instructions

2. lock的实现，MEM层，利用指令集硬件支持的RMW操作：
原子化的内存内的单原子操作(instruction, test&set, compare&swap)(不可分割)，保证了只有一个线程能够看到修改前的值。他就抢占(锁)成功。大多数情况下不需要执行sleep()的syscall。

有了lock之后，原子化区域就可以扩张，排他性必须连续执行的几条指令也可以实现，比如把多条指令包裹起来原子化。
semaphore：复杂。混杂了互斥锁的功能(lock)和条件判断触发或限制的功能(cv)。方便理解和编程，可以进行拆分。
monitor: 拆分后的形式，lock+cv.
condition variable:
    (多个)线程进入睡眠模式，拿着状况条件和锁睡着。

    状况条件：醒来后根据状况决定继续下一次睡眠，还是说条件允许进行排他性操作了。这些条件变量可以被等待（被睡在）、可以接听唤醒通知和广播。
    关于锁，还有锁的作用：醒来时他手里还是拿着锁的。至于睡着期间，他也不知道OS会不会有没有偷偷把锁交给其他人用。在他醒着的两个（所有）期间，他都是占有锁的，进行的所有排他性操作逻辑上都没问题。


    例子：数据库单写多读的支持。


```
