# AI Method 3 - Monte Carlo Trees Search

Monte Carlo Tree Search (MCTS) is a heuristic search algorithm for some kinds of decision processes, most notably those employed in software that plays board games. It has been used in chess, games with incomplete information such as bridge and poker, as well as in turn-based-strategy video games. In this section, we tried Monte Carlo Tree Search algorithm as our Pacman AI planning method. 

<br/>
<br/>

# Table of Contents
- [Monte Carlo Trees Search](#Upper-Confidence-Trees)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Monte Carlo Trees Search
### Motivation 

As mentioned, the Pacman game is a dynamic game with multiple specific situations. Online planning such as Monte Carlo Tree Search sounds better for this kind of games compared with offline planning. At the same time, we know that Monte Carlo Tree Search already proved to have a satisfactory performance in a lot of Atari games. Therefore, we think MCTS should also perform well in Pacman games. Also, with Upper Confidence Bounds or Epsilon greedy method, we can change the exploration or exploitation of MCTS easily. Pacman is not a non-deterministic problem, every action has a deterministic outcome, which helps us simplify the MCTS algorithm.

[Back to top](#table-of-contents)

### Application  

Our implementation of Monte Carlo Trees Search algorithm can be found in [commit 2613682](https://github.com/COMP90054-classroom/contest-a-team/commit/2613682d453b7a4420bf04ebba1efab210ece9e4).

Because of the time consumption of simulations, we are not running MCTS all the time. Instead, we are just using it when Pacman is catching by the enemy's ghosts. Because we already know, when there are no enemy's ghosts or our agent is going back home, classical planning like A* is already performed very well. 

<img src="https://github.com/COMP90054-classroom/contest-a-team/blob/master/img/%E6%88%AA%E5%B1%8F2020-10-25%20%E4%B8%8B%E5%8D%889.56.27.png" width="50%" height="50%">

When implementing the MCTS algorithm, first we need to choose when to terminate. Because the calculation time of each step is very limited, it is hard to calculate the convergent tree within the pre-defined time limit, therefore, we choose to use up the simulation time (0.5 seconds per agent) as the terminal of MCTS.

Then, we define node class, each node contains a gamestate, q value, visit times and other tree data structure things. MCTS has 4 stages: Selection, Expansion, Simulation and Backpropagation. We implement these stages in main function of MCTS.
```python
    def MCTS(node):
    timeLimit = 0.5
    start = time.time()
    while(time.time()-start < timeLimit):
        # Selection and expansion
        n = getExpandedNode(node) 
        # Simulation and calculate rewards
        reward = getReward(n)
        # Backpropagation
        backpropagation(n,reward)
    return getBestChild(node).action
```

In the selection stage, we simply use the epsilon greedy method and assign epsilon with 0.1.

In fact, what determines the performance of the MCTS algorithm is the calculation process of the reward. Given the number of features need to be considered, we use features*weights again to calculate the reward. Generally speaking, when running away, we want our agent to eat capsule/avoid eaten by ghost/stay away from ghosts, at the same time, taking into account the efficiency of eating dots. Therefore, we assign 'avoid eaten' and 'eat capsule' feature with major weight, 'stay away from ghost' with middle weight, 'get closer to food' and 'eat food' with minor weight.

[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  
Through the experiment, we get a result above staff team top. Facts have proved that this online planning method is quite effective for solving dynamic planning problems.

#### *Disadvantages*
MCTS requires a lot of computing power. When the limited computing time is too short, the simulation will not be well performed. 

[Back to top](#table-of-contents)

### Future improvements  
Due to the limited project time, we only tried to use MCTS in a special case. We may try to use this method globally in the future to expect a more concise and unified idea and better performance.

[Back to top](#table-of-contents)