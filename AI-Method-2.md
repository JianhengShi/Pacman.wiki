# AI Method 2 - Heuristic Search Algorithms: Hill Climbing

We tried the Hill Climbing method to find actions for the agent. As a local heuristic search method, Hill Climbing is a very intuitive and simple method, since we used it to improve the baseline performance, as to compared with other advanced methods. Different from other methods, it only considers possible actions in the next step, and ignored all other useless information on the layout. Therefore, it takes up very little memory and runs extremely fast. Nevertheless, its performance is very limited. Because of its short-sightedness, we can’t plan for the situation a few steps later.

<br/>
<br/>

# Table of Contents
- [Heuristic Search Algorithms: Hill Climbing](#Heuristic-Search-Algorithms-Hill-Climbing)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Heuristic Search Algorithms: Hill Climbing  

### Motivation  
When we observe the default baseline method, we find that it works with a method similar to hill climbing. Its heuristic function is the Q value of each node. This Q value is obtained by features and weights. However, its selection of features is very limited. For example, Pacman only considered eating food and didn't consider avoiding ghosts. Therefore, we intuitively think that when adding some map preprocessing steps and features, its performance can be improved.

[Back to top](#table-of-contents)

### Application  

Our implementation of Hill Climbing algorithm can be found in [commit cbd9c22](https://github.com/COMP90054-classroom/contest-a-team/commit/cbd9c227543f3bd4e4977ba0afa2416d61f8cec9).

We use h = -Qvalue = - features * weightsT as our heuristic function.

We only modified the offensive agent. The added features are: avoid getting too close to the visible ghost, avoid entering a dead-end, and choose to go home when the agent is carrying too much food.

1. add a feature of maze distance to visible ghost, assign a weight of it with 5.
2. add a feature of agent location in dead-end or in stop status, assign a weight of it with -10.
3. add a feature of maze distance to the home side, assign a weight of -1. When going back, all other features is 0.

Then, hill climbing will choose an action which minimizes heuristic h.

[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  
As a local heuristic search method, Hill Climbing is easy to implement and has a fast computation speed. What's more, compared to A* and Q-learning and MCTS, it is the most memory saving method.


#### *Disadvantages*
The performance of Hill Climbing is limited. Thus, we just use it as a baseline improvement method.

[Back to top](#table-of-contents)

### Future improvements  

Pacman games are dynamic with many different states and situations. Therefore, different heuristic calculation methods can be used according to different situations. When choosing an action, first, a set of features and their corresponding weights should be chosen by decision logic and game status, then calculate heuristics. This may improve the performance of this Hill Climbing method.

[Back to top](#table-of-contents)