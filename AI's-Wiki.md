
标签: AI
***

## Todo List

大于1人觉得ok即~~删除~~ 
    
1. 图论: 树链剖分 网络流 差分约束 ~~2-sat~~ 连通性 最小树形图  
2. 数据结构: 动态树 划分树 splay ~~LCA~~ 虚树 KD树 可持久化线段树  
3. DP: 斜率优化 插头DP 矩阵优化 概率DP  
4. 字符串: 后缀数组 后缀自动机 ~~manacher~~   
5. 计算几何: 半平面交 旋转卡壳  
6. 数学: FFT 卡特兰数 Polya 置换 调和级数 母函数  
7. ~~博弈~~  
8. 其他：~~莫队~~ 整体二分 cdq分治

重点是前三个,理解深入.

## Member
[Danliwoo](http://blog.csdn.net/danliwoo)  
数学,计算几何,数据结构,字符串  
todolist关键字  CF题集  
  
[Thea](https://thea-r.github.io/)  
网络流,DP,数据结构,图论  
todolist关键字 整理模板  
  
[Starry](https://starry-xin.github.io/)  
DP,图论,数学,字符串  

## Prepare
2016年9月10日  ICPC香港网络赛  **出线( •̀ ω •́ )y**  
2016年10月17-18日 CCPC杭州站  
2016年11月5-6日 ICPC香港现场赛   

## [Kattis](https://open.kattis.com)测试
1. gcc version g++ (Ubuntu 5.4.0-6ubuntu1~16.04.2) 5.4.0 20160609 with the following flags: -g -O2 -static -std=gnu++11 {files}. [文档](https://open.kattis.com/help/cpp)
2. 头文件： 可用`#include <bits/stdc++.h>`  
3. 行末空格、回车会返回AC，非PE非WA  
4. while死循环返回RE  
5. main函数：无返回值，按答案正确与否返回AC/WA；返回非零值，无论答案正确与否返回RE
6. long long: %lld  

## Training

***（加粗加斜的是尝试了但没过的题）***

1. [2014ACM/ICPC亚洲区广州站](https://njoj.org/Contest/841/)  2016-07-18 

    ~~A	Dogs' Candies 暴力(CDQ分治+动态凸包)~~  
    ~~B	The E-pang Palace~~  
    ***C	Yong Zheng's Death*** 字符串  
    D	Signal Interference 计算几何  
    ~~E	Song Jiang's rank list~~  
    F	Train Scheduling  
    G	Squared Frequency  
    H	Highway 计算几何  
    ~~[I	Little Zu Chongzhi's Triangles 暴力 (状压DP)](http://blog.csdn.net/danliwoo/article/details/51987130)~~  
    J	Yue Fei's Battle DP  
    ~~K	How Many Maos Does the Guanxi Worth~~  

2. [2016 Multi-University Training Contest 1](http://acm.hdu.edu.cn/userloginex.php?cid=704) [题解2016-07-19](http://bestcoder.hdu.edu.cn/blog/2016-multi-university-training-contest-1-solutions-by-hit/)

    ~~1001	Abandoned country	11.51%(346/3006) 图论 生成树~~  
    ~~[1002	Chess	7.61%(139/1826) 博弈 SG](http://blog.csdn.net/danliwoo/article/details/51968789)~~  
    1003	Game	10.48%(11/105) 图论  
    [~~1004	GCD	18.37%(153/833) 数据结构 RMQ MAP~~ *类似CF 475D*](http://blog.csdn.net/Danliwoo/article/details/51986407)  
    [~~1005	Necklace	9.95%(37/372) DFS~~](https://thea-r.github.io/problem2.html)  
    [~~1006	PowMod	10.22%(14/137) 数论 欧拉函数~~](http://blog.csdn.net/Danliwoo/article/details/51999865)  
    1007	Rigid Frameworks	61.36%(27/44) 图论 二分图 projecteuler 434  
    1008	Shell Necklace	17.19%(22/128) 数学 FFT  
    ***1009	Solid Dominoes Tilings	53.70%(29/54) 轮廓线DP 容斥***  
    1010	Subway	8.42%(8/95) 数据结构 树  
    ***1011	tetrahedron  17.23%(118/685) 计算几何 三维***  

3. [2016 Multi-University Training Contest 4](http://acm.hdu.edu.cn/userloginex.php?cid=707) [题解2016-07-28](http://bestcoder.hdu.edu.cn/blog/2016-multi-university-training-contest-4-solutions-by-fzu/)
 
     ~~1001 Another Meaning 25.33%(382/1508)DP+KMP~~  
    1002 After a Sleepless Night 16.48%(15/91) 数据结构 图论  
    1003 Bonds 8.58%(26/303) 图论 连通性  
    1004 Filling 12.50%(2/16) Burnside 轮廓线DP  
    [~~1005 Lucky7 17.91%(175/977) 数论 中国剩余定理~~](http://blog.csdn.net/danliwoo/article/details/52058069)  
    1006 Substring 22.07%(173/784) 字符串 后缀数组  
    1007 Treasure  15.38%(4/26) dfs 线段树  
    1008 Turn Game 25.00%(2/8) 染色 DP  
    1009 String problem 15.32%(34/222) 网络流  
    ~~1010 The All-purpose Zero 24.70%(271/1097) LIS~~   
    ~~1011 Where Amazing Happens 47.91%(710/1482) 简单~~   
    ~~1012 Bubble Sort 25.38%(484/1907)树状数组~~  

4. [2016 Multi-University Training Contest 5](http://acm.hdu.edu.cn/userloginex.php?cid=708) [题解2016-08-02](http://bestcoder.hdu.edu.cn/blog/2016-multi-university-training-contest-5-solutions-by-zstu/)

    ***1001 ATM Mechine 24.19%(141/583) 期望***  
    1002 Cycle 11.63%(35/301) 字符串  
    ~~1003 Divide the Sequence 28.14%(628/2232) 贪心~~  
    1004 How Many Triangles 11.00%(43/391) 暴力或two pointers  
    1005 Interesting 21.07%(63/299) 字符串 回文串  
    1006 Interval 10.00%(1/10) 区间处理  
    1007 K-wolf Number 24.56%(126/513) dp  
    1008 Level Up 27.27%(15/55) 数据结构 线段树  
    1009 Permutation 14.29%(6/42) 数据结构 树  
    1010 Prefix 17.86%(20/112) 数据结构 线段树  
    ***1011 Two 27.60%(414/1500) dp***  
    ***1012 World is Exploding 36.25%(340/938) 数据结构 树状数组***  

5. [2016 Multi-University Training Contest 7](http://acm.hdu.edu.cn/userloginex.php?cid=710) [题解2016-08-09 ](http://bestcoder.hdu.edu.cn/blog/2016-multi-university-training-contest-7-solutions-by-sysu/)

    1001 Ants 7.83%(9/115) kd树 分治  
    1002 Balls and Boxes 58.72%(485/826) 随机变量 概率统计  
    1003 Colosseo 12.77%(24/188) 拓扑排序 最长上升子序列 竞赛图  
    1004 Distance 26.80%(52/194) 数论 位压缩  
    ~~1005 Elegant Construction 41.08%(373/908) 图论~~  
    1006 Find the Period 10.74%(13/121) 基本子串字典  
    1007 Golden Week 20.51%(8/39) DP 状态转移  
    1008 Hearthstone 30.54%(146/478) 状态压缩dp  
    1009 Ice Walls 3.85%(1/26) 图论 最短路  
    ~~1010 Joint Stacks 15.33%(381/2485) 模拟~~  
    1011 Knights 23.28%(27/116) 概率  
    1012 Lights 7.01%(44/628) 线段树  

6. [2016 Multi-University Training Contest 8](http://acm.hdu.edu.cn/userloginex.php?cid=711) [题解2016-08-11](http://bestcoder.hdu.edu.cn/blog/2016-multi-university-training-contest-8-solutions-by-%e5%ad%a6%e5%86%9b%e4%b8%ad%e5%ad%a6/)

    ~~1001	Ball	32.84%(290/883) 贪心~~   
    1002	color	8.33%(1/12) 树的同构计数 树上dp 哈希 polya计数  
    ***1003	color II	8.62%(48/557) 状压dp n次or卷积***  
    1004	graph	22.73%(5/22) 图论 斯特林数 FFT  
    1005	permu	0.00%(0/38) 拓扑序  
    ~~1006	physics	52.61%(524/996) 物理题~~  
    1007	Rikka with Parenthesis	35.71%(5/14) 中国剩余定理 卡特兰数  
    ***~~[1008	Rikka with Sequence	7.90%(84/1063) 线段树 序列差分](https://thea-r.github.io/2016/08/13/HDU5828-Rikka-with-Sequence/)~~***  
    1009	Rikka with Subset	15.14%(28/185) FFT   
    1010	Rikka with Subset II	0.00%(0/22) BFS  
    ~~1011	Rikka with Parenthesis II	35.51%(913/2571)~~  

7. [2016中国大学生程序设计竞赛 - 网络选拔赛](http://acm.hdu.edu.cn/userloginex.php?cid=719) 2016-08-14

    ~~1001	A water problem	21.29%(1238/5814) 模拟  
    [1002	Zhu and 772002	19.99%(434/2171) 高斯消元](http://blog.csdn.net/Danliwoo/article/details/52214676)~~  
    1003	Magic boy Bi Luo with his excited tree	16.82%(107/636)  
    [~~1004	Danganronpa	48.67%(1102/2264) 暴力~~](https://thea-r.github.io/2016/08/20/HDU5835-Danganronpa/)  
    1005	Rubik's Cube	22.58%(7/31)  
    1006	Robots	15.00%(6/40)  
    [~~1007	Mountain	9.68%(48/496) 状压DP 容斥~~](https://thea-r.github.io/2016/08/16/HDU5838-Mountain/)  
    ~~1008	Special Tetrahedron	18.36%(94/512) 暴力~~  
    1009	This world need more Zhu	2.38%(3/126)  
    1010	Alice and Bob	9.89%(9/91)  
    ~~1011	Lweb and String	28.97%(1265/4367)~~  

8. [2016 Multi-University Training Contest 10](http://acm.hdu.edu.cn/userloginex.php?cid=713) 2016-08-18

    ~~1001 Median 18.65%(353/1893) 模拟~~  
    ~~1002 Hard problem 38.88%(474/1219) 数学 积分~~  
    1003 Captain is coding 11.11%(7/63) 二分  
    ***~~[1004 Death Sequence 26.41%(108/409)](https://thea-r.github.io/2016/08/19/HDU5860-Death-Sequence/)~~ 约瑟夫问题 递推***  
    [~~1005 Road 24.48%(202/825) 线段树 树状数组~~](https://thea-r.github.io/2016/08/19/HDU5861-Road/)  
    [~~1006 Counting Intersections 22.19%(201/906) 线段树~~](https://thea-r.github.io/2016/08/19/HDU5862-Counting-Intersections/)  
    ***1007 cjj's string game 44.80%(125/279) DP 矩阵快速幂***  
    1008 Cube again 13.24%(27/204) 哈希 同构  
    1009  Stone game 9.68%(6/62) 博弈 SG  
    1010 Lucky E 14.60%(20/137) 树上DP  
    ~~1011 Water problem 35.95%(568/1580) 模拟~~  


3. [2016 Multi-University Training Contest 2](http://acm.hdu.edu.cn/userloginex.php?cid=705) 2016-08-26

  ~~1001 Acperience 18.24%(504/2763) 推导公式 二次函数~~  
  1002 Born Slippy 12.27%(20/163) DP 可持久化  
  1003 Call It What You Want 0.00%(0/215) 图论 树  
  1004 Differencia 10.13%(8/79) 数据结构 有序表 线段树  
  ***1005 Eureka 6.13%(129/2103) 计算几何 计数***  
  1006 Fantasia 8.00%(30/375) 图论 连通性  
  1007 Glorious Brilliance 3.28%(2/61) 二分图最小权匹配问题  
  1008  Helter Skelter 5.62%(20/356) 凸包 二分  
  ~~1009 It's All In The Mind 34.33%(709/2065) 贪心~~  
  1010 Join The Future 14.81%(4/27) DP  
  ~~1011 Keep On Movin 47.73%(694/1454) 字符串~~  
  ***1012 La Vie en rose 33.41%(284/850) DP bitset***  
  1013 Memento Mori 4.17%(1/24) 有序表  

1. 第二次PK赛 2016-09-03  

2. NEERC CF组队赛 2016-09-04  

3. [Asia Hong Kong Online Preliminary](https://asiahk16prel.kattis.com/problems) 2016-09-10  

  Solved / Tries Average tries Averages tries to solve  
  ***A A+B Problem 22/150 (15%) 3.41 2.05***FFT  
  ***B Boxes 58/124 (47%) 2.03 1.93***数据结构 区间查询  
  ~~C Classrooms 33/102 (32%) 2.37 2.03~~贪心 STL multiset  
  [~~***D Curious Cupid 26/70 (37%) 1.94 1.73***~~莫队](http://blog.csdn.net/danliwoo/article/details/52728689)  
  E Dim Sum 6/7 (86%) 1.17 1.17  
  ~~F Crazy Driver 43/79 (54%) 1.61 1.47~~模拟  
  G k-Colouring of a Graph 3/8 (38%) 2.67 2.67图论  
  ***H Let's Meet 8/42 (19%) 2.62 1.88***期望DP Gauss消元  
  I Palindromes 4/7 (57%) 1.17 1.25  
  ~~J 0-1 Sequences 44/86 (51%) 1.91 1.93~~数学规律 逆元  
  ~~K Take Two Stones 80/86 (93%) 1.07 1.07~~博弈  

4. [2016 ACM/ICPC Asia Regional Dalian Online](http://acm.hdu.edu.cn/diy/contest_show.php?cid=30387) 2016-09-11  
 1001 Different Circle Permutation 0.00%(0/0)  
 1002 Different GCD Subarray Query 0.00%(0/0)  
 1003 Alice's Adventure in Wonderland 0.00%(0/0)  
 1004 Number of Connected Subgraph 0.00%(0/0)  
 1005 Seats 0.00%(0/0)  
 ~~1006 Football Games 100.00%(1/1)~~ 赛后发现是错的  
 1007 Friends and Enemies 0.00%(0/1)  
 1008 Function 0.00%(0/0)  
 ~~1009 Sparse Graph 0.00%(0/11)~~ dfs+树状数组  
 1010 Weak Pair 50.00%(1/2)  


4. [2016 Multi-University Training Contest 3](http://acm.hdu.edu.cn/userloginex.php?cid=706) 

7. [2016 Multi-University Training Contest 6](http://acm.hdu.edu.cn/userloginex.php?cid=709)

10. [2016 Multi-University Training Contest 9](http://acm.hdu.edu.cn/userloginex.php?cid=712)


5. 2016弱校联盟十一专场 2题 排名100+可忽略 2016-10-02  

6. 长春重现赛 5题 罚时 05:01:29 rank 71 2016-10-04  

7. CCPC东北重现赛 4题 罚时 04:14:22 rank 125 2016-10-06  

## Tips

1. WA了三次重新读题
2. 初始化,可以为负的情况,位置错了
3. 入坑容易退坑难
4. string很慢
5. 读题时mark高精度
6. 输出格式
7. 赛场带vimrc配置
8. 试机：递归深度，lld，PE，除以0


## STL
1. priority_queue
```c++
struct cmp
{
    bool operator ()(const int&a, const int&b)const
    {
        return dis[a]<dis[b];//小根堆
    }
}
priority_queue<int, vector<int>, cmp>;
```