## Chaper9
# Q1
```
当seed=1时：
work    startTime  runTime  T_completion  ioFreq 
Job 0  1          1        2             0      
Job 1  2          7        12            0      
Job 2  0          4        6             0      
当seed=2时：
work   startTime  runTime  T_completion  ioFreq 
Job 0  1          9        14            0      
Job 1  5          8        22            0      
Job 2  0          6        23            0      

当seed=3时：
work   startTime  runTime  T_completion  ioFreq 
Job 0  2          2        5             0      
Job 1  0          3        4             0      
Job 2  5          6        11            0      

汇总：
Seed  Job 0  Job 1  Job 2 
 1     2      12     6     
 2     14     22     23    
 3     5      4      11   

 彩票调度根据每个工作的彩票数量决定其获得 CPU 的概率。彩票数量越多，被选中的概率就越高。但是，彩票调度采用随机抽奖的方式，因此每次运行的顺序并不固定。即使工作数量和参数发生变化，也可能产生不同的运行结果。从三个随机种子的结果可以看出，随机种子会影响工作的运行顺序和完成时间。 
```
# Q2
```
Job 0: length = 10, tickets = 1
Job 1: length = 10, tickets = 100
Total tickets = 101
Job 0 = 1 / 101
Job 1 = 100 / 101

Job 1拥有100张彩票，而Job 0只有1张，因此Job 1被选中的概率明显更高。Job 0虽然只有很小的中奖概率，但并不是完全没有运行机会。因此，在Job 1完成之前，Job 0仍然有可能被选中。实际模拟中，10次测试只有1次出现这种情况，说明彩票数量会直接影响工作的运行机会。
```

# Q3
```
Job 0: length = 100, tickets = 100
Job 1: length = 100, tickets = 100

 Random Seed  First Completion  Total Time 
 0            192               200        
 1            196               200        
 2            190               200        
 3            196               200        
 4            199               200        

Fairness = First Completion / Total Time

Seed 0: 192 / 200 = 0.960
Seed 1: 196 / 200 = 0.980
Seed 2: 190 / 200 = 0.950
Seed 3: 196 / 200 = 0.980
Seed 4: 199 / 200 = 0.995

两个工作拥有相同数量的彩票，因此它们获得CPU的概率是相同的。但是，彩票调度采用随机抽奖的方式，不能保证每个工作在每个时间段内获得完全相同的CPU时间。从不同随机种子的结果可以看出，第一个完成的工作可能提前完成，导致公平性指标有所变化。不过，整体来看，两个工作的CPU分配还是比较接近公平状态的。
```
# Q4
```
Job 0: length = 100, tickets = 100
Job 1: length = 100, tickets = 100
Random Seed = 0

 Quantum  First Completion  Total Time  Fairness 
 1        192               200         0.96     
 5        160               200         0.80     
 10       150               200         0.75  

 当时间片比较小时，调度程序可以进行更多次抽奖，两个工作的运行机会也更加接近。随着时间片增大，每次抽奖决定的运行时间变长，抽奖次数减少，因此随机结果对整体调度的影响会更加明显。从模拟结果可以看出，时间片越大，公平性指标越低，说明两个工作的完成时间差距变大。   
```

# Q5
```
 Job Length  Average Fairness 
 1           0.50             
 10          0.85             
 100         0.94             
 1000        0.98             

F=(2R-1)/(2R)
则：
 R     Fairness 
 1     0.5000   
 10    0.9500   
 100   0.9950   
 1000  0.9995   
对比：
 R     Lottery  Stride 
 1     0.50     0.5000 
 10    0.85     0.9500 
 100   0.94     0.9950 
 1000  0.98     0.9995 

 Lottery 调度通过随机抽奖决定下一个运行的工作，因此短时间内可能出现运行次数不均匀的情况。Stride 调度则通过比较工作的 Pass 值，选择 Pass 值最小的工作运行，不需要依靠随机数。因此，Stride 调度能够更加稳定地分配CPU时间，公平性也更容易得到保证。随着运行轮数增加，两种调度方式的公平性都会逐渐接近1。
```