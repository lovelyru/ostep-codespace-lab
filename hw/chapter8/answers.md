## Chaper8
# Q1
```
if -m 10
所以工作表大致如下：
work     startTime    runTime   T_completion   ioFreq
job0     0            8         8              0
joe1     0            4         12             0

job0:
     T_response = 0 - 0 = 0;
     T_turnaround = 8 - 0 = 8
job1:
     T_response = 8 - 0 = 8;
     T_turnaround = 12 - 0 = 12

Total T_response = 0+8 = 8
Total T_turnaround = 8+12 = 20

Avg T_response = 8/2 = 4
Avg T_turnaround = 20/2 = 10

if -m 20
我读取到：
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is  10
queue = 10
所以工作表大致如下：
time    job0       job1
0       RUN:cpu    ready
1       run        ready
2...9   run        ready
10      ready      RUN:cpu
11      ready      run
12...17 ready      run
18      RUN:cpu    done
19      run        done
20...24 run        done
25      done       done

work     startTime    runTime   T_completion   ioFreq
job0     0            17        25             0
joe1     0            8         18             0

job0:
     T_response = 0 - 0 = 0;
     T_turnaround = 25 - 0 = 25
job1:
     T_response = 10 - 0 = 10;
     T_turnaround = 18 - 0 = 18

Total T_response = 0+10 = 10
Total T_turnaround = 25+18 = 43

Avg T_response = 10/2 = 5
Avg T_turnaround = 43/2 = 21.5

当 -m 10 时，两个工作的运行时间都比较短，job0 运行 8 ms 后就完成了，job1 随后运行 4 ms 也完成了。因此，两个工作都没有用完整个时间片，也没有因为时间片用完而降低优先级。当 -m 20 时，job0 需要运行 17 ms，第一次使用完 10 ms 时间片后还没有完成，因此会被降低到较低优先级队列。此时 job1 仍然处于较高优先级队列，所以 job1 会先获得 CPU，并在运行 8 ms 后完成。之后 job0 再继续运行剩余的 7 ms，最终完成。通过比较两次实验可以发现，MLFQ 会根据工作的 CPU 使用情况调整优先级。运行时间较短的工作可以在高优先级队列中快速完成，而需要较长时间的工作则可能因为使用完时间片而进入低优先级队列。
```
# Q2
```
EX1:  ./mlfq.py -n 3 -q 10 -l 0,200,0 -c
EX2:  ./mlfq.py -n 3 -q 10 -l 0,180,0:100,20,0 -c
EX3:  ./mlfq.py -n 3 -q 10 -i 9 -S -l 0,120,0:0,20,1 -c
4a/4b:  ./mlfq.py -n 3 -q 10 -i 1 -S -l 0,100,0:0,100,9 -c
Rule4:  ./mlfq.py -n 3 -q 10 -i 1 -l 0,100,0:0,100,9 -c
reproduces Fig. 8.7:  ./mlfq.py -n 3 -Q 10,20,40 -l 0,110,0:0,110,0 -c

通过设置不同的队列数量、时间片和工作运行时间，可以模拟出课件中的不同调度情况。例如，长工作会随着时间片的使用逐渐进入低优先级队列，而后来到达的短工作可以先在高优先级队列中执行。对于需要频繁进行 I/O 的工作，可以通过调整 I/O 参数观察它对调度顺序的影响。因此，只要根据每个实例的要求设置相应参数，就可以重现课件中的调度结果。
```

# Q3
- 预测:
```
设置一个队列，时间片为 10 ms，安排两个工作同时到达
工作表如下：
work      startTime    runTime    T_completion    ioFreq
job0      0            20         30              0
job1      0            20         40              0

time       job0          job1
0          RUN:cpu       ready
1...9      run           ready
10         ready         RUN:cpu
11...19    ready         run
20         RUN:cpu       done
21...29    run           done
30         done          RUN:cpu
31...39    done          run
40         done          done

job0:
    T_response = 0 - 0 = 0
    T_turnaround = 30 - 0 = 30

job1:
    T_response = 10 - 0 = 10
    T_turnaround = 40 - 0 = 40

Total T_response = 0 + 10 = 10
Total T_turnaround = 30 + 40 = 70

Avg T_response = 10 / 2 = 5
Avg T_turnaround = 70 / 2 = 35

将队列数量设置为 1 后，所有工作都处于同一个优先级队列中，不会发生优先级升高或降低的情况。每个工作执行完一个时间片后，就会重新排到队尾，等待下一次执行机会。因此，多个工作可以按照顺序轮流使用 CPU，这与 Round-Robin（时间片轮转调度）的工作方式相同。
```

# Q4
```
本题要求设计两个工作，其中一个工作利用旧规则，在时间片结束前主动进行 I/O，从而保持较高优先级。
工作表如下：
work      startTime    runTime    ioFreq
job0      0            1000       0
job1      0            990        99

time       job0          job1
0          RUN:cpu       ready
1...98     run           ready
99         run           ready
100        ready         RUN:cpu
101...198  ready         run
199        RUN:cpu       IO
200        ready         RUN:cpu
201...298  ready         run
299        RUN:cpu       IO
300        ready         RUN:cpu
301...398  ready         run
399        RUN:cpu       IO
400        ready         RUN:cpu


在旧规则 4a/4b 中，工作如果在时间片结束前主动进行 I/O，就可以保留当前的优先级。因此，job1 可以在每次时间片即将结束时主动进行 I/O，避免因为用完时间片而降低优先级。相比之下，job0 使用完整个时间片后会被降低优先级。这样 job1 就能一直保持较高的优先级，从而获得更多的 CPU 执行时间。
```

# Q5
```
最高优先级队列时间片 = 10 ms
长工作最低 CPU 占比 = 5%
优先级提升周期 = S
工作表如下：
work      startTime    runTime    ioFreq
job0      0            1000       0

time       job0
0          RUN:cpu
1...9      run
10...199   run / 可能在低优先级队列等待
200        priority boost
201...209  run
210...399  run / 可能在低优先级队列等待
400        priority boost
401...409  run

时间区间       CPU执行时间
0...199        至少10 ms
200...399      至少10 ms
400...599      至少10 ms
600...799      至少10 ms

CPU占用率 = 10/200x100% = 5%

为了让长时间运行的工作至少获得 5% 的 CPU 时间，需要定期将它提升到最高优先级队列。最高优先级队列的时间片为 10 ms，因此可以根据 CPU 占比计算出优先级提升的最大间隔为 200 ms。也就是说，每隔 200 ms 或更短时间进行一次优先级提升，就能让长工作重新获得执行机会，避免它长时间得不到 CPU。
```
# Q6
```
不使用-I时
工作表应该如下：
time       job0          job1          job2
0          RUN:cpu       ready         ready
1...4      run           ready         ready
5          IO            RUN:cpu       ready
6...9      IO            run           ready
10         ready         run           ready
11...14    ready         run           ready
15         ready         ready         RUN:cpu
16...24    ready         ready         run
25         RUN:cpu       ready         ready
26...29    run           ready         ready
30         IO            RUN:cpu       ready
31...34    IO            run           ready
35         ready         run           ready
使用-I时
工作表应该如下：
time       job0          job1          job2
0          RUN:cpu       ready         ready
1...4      run           ready         ready
5          IO            RUN:cpu       ready
6...9      IO            run           ready
10         ready         run           ready
11...14    ready         run           ready
15         RUN:cpu       ready         ready
16...19    run           ready         ready
20         IO            ready         RUN:cpu
21...24    IO            ready         run
25         RUN:cpu       ready         ready
26...29    run           ready         ready
30         IO            RUN:cpu       ready
31...34    IO            run           ready

默认情况下，工作完成 I/O 后会被放到当前队列的队尾，因此需要等待前面的工作执行完毕才能获得 CPU。使用 -I 参数后，工作完成 I/O 就会被放到队首，可以更早获得 CPU。对于需要频繁进行 I/O 的交互型工作来说，放在队首能够减少等待时间，提高工作的响应速度。
```