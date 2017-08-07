# 《Bandit algorithm for website optimization》
1. 背景
网站优化，使用红色和绿色背景。
2. A/B test 缺点
* It jumps discretely from exploration into exploitation, when you might be able to smoothly transition between the two.
* During the purely exploratory phase, it wastes resources exploring inferior options in order to gather as much data as possible. But you shouldn’t want to gather data about strikingly inferior options.
3. The the epsilon-Greedy Algorithm 
page 27

