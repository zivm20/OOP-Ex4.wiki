Each agent will store its route, start time


general Algorithm:

for each agent:

* let $P = $[order of pokemons this agent will collect], $|R| = n$

* let $R$ be the route this agent will take to collect all pokemon in $P$

* let $t$ be some new pokemon on the graph

* let $new_R$ be the route of the fastest route between all pokemon in $P \cup {t}$ and let $time_diff$ be the difference in time to reach
each pokemon in $P$ using the route $R$ vs the time it takes to reach each pokemon in $P$ using the route $new_R$

* **return $(sum(time_diff) + time_to_reach_t)$**

Now find the agent such that the value returned is minimal, and add the pokemon to that agent's route




## Functions

* update() - 

* 