# Bandit algorithm for website optimization 笔记
## 背景
网站优化，使用红色和绿色背景。
## A/B test 缺点
* It jumps discretely from exploration into exploitation, when you might be able to smoothly transition between the two.
* During the purely exploratory phase, it wastes resources exploring inferior options in order to gather as much data as possible. But you shouldn’t want to gather data about strikingly inferior options.
## The the epsilon-Greedy Algorithm 
page 27
### bandit algorithm feature:
* N个手臂, 要付出一定钱（pay），才能得到一定回报（reward）
* 每个手臂的回报率不一样，并且只有通过实验才能知道。
### epsilon-Greedy Algorithm
* 设置一定概率e，如果随机数大于e，选择最佳手臂；否则，生成一个随机数，随机选择手臂。更新被选择手臂的value
* 当 e = 1， 则完全explore，当 e = 0， 则完全explation