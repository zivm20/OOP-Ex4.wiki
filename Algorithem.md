## Agent pokemon assignment algorithm

### Agent params

* let P = [order of pokemon this agent will collect], |P| = n

* let R be the route this agent will take to collect all pokemon in P

### Algorithm param

* let t be some new pokemon on the graph

### Algorithm

for each agent a1:

* let a1.new_p=P+{t}

* let a1.new_R be the route of the fastest route between all pokemon in a1.new_P

* let a1.time_diff be the difference in cost to reach each pokemon using the route R vs the time it takes to reach each pokemon in a1.new_P using the route a1.new_R

* cost = sum(a1.time_diff)

* for each other agent a2:

* * let a2.new_p be all the pokemon in a2.P that are not on any edges in a1.new_R

* * let a2.new_R be the route of the fastest route between all pokemon in a1.new_P 

* * let a2.time_diff be the difference in cost to reach each pokemon using the route a2.R vs the time it takes to reach each pokemon in a2.new_P using the route a2.new_R

* * cost -= sum(a2.time_diff)

Now find the agent such that cost is minimal, add the pokemon to that agent's route and update the rest of the agents