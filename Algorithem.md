## Agent pokemon assignment algorithm

### Agent params

* let P = [order of pokemon this agent will collect], |P| = n

* let P_cost = [cost to reach each pokemon from the start]

* let R be the route this agent will take to collect all pokemon in P

### Algorithm param

* let t be some new pokemon on the graph

### Algorithm

for each agent a1:

* let a1.new_p=P+{t}

* let a1.new_R be the route of the fastest route between all pokemon in a1.new_P

* let a1.new_P_cost be the cost of each pokemon from the start according to a1.new_R

* let a1.time_diff = a1.new_P_cost-a1.P_cost

* cost = sum(a1.time_diff)

* edges_weight = {edge:a1.calcCost(edge) for edge in a1.R} // calc cost calculates the cost from the position of the agent until the specified edge

* for each other agent a2:

* * let a2.new_P = [p for p in a2.P if (a2.calcCost( p.edge )<edges_weight[p.edge]) ]

* * let a2.new_R be the route of the fastest route between all pokemon in a2.new_P 

* * let a2.new_P_cost be the cost of each pokemon from the start according to a2.new_R

* * let a2.time_diff = a2.new_P_cost-a2.P_cost

* * cost += sum(a2.time_diff)

* * edges_weight = {edge:min(a2.calcCost(edge), edges_weight[edge]) for edge in union(a2.new_R,edges_weight.keys())}

Now find the agent such that cost is minimal, add the pokemon to that agent's route and update the rest of the agents


### Explenation

Each iteration we "pick" one of the agents, we will refer to it as a1, we then get the best way to add the new pokemon t to a1's route,
we store the additional cost required to perform the update. since we changed the path that a1 takes, it might pass a pokemon that is assigned to another agent, so we store all the edges in edges_weight.
For every other agent, we now remove a pokemon that is on edge e iff the cost it takes the agent to reach edge e from its current position is higher than the cost it took some agent as listed in edges_weight, then we update this agent's path and update edges_weight to hold the minimum values for the cost of each edge since this agent might have found a faster path. In addition, we also remove from the total cost the cost we saved by removing some of the pokemon in this agent's path.
We find the agent a1 that got the minimum total cost and update all the agents according to it.