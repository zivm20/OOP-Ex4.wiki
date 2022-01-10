## Agent pokemon assignment algorithm

The idea is simple, for each agent we have, we do the following:

1. init a stack holding all the agents

2. while the stack isn't empty:

 i. find the best pokemon target for the agent

 ii. if the pokemon has already been assigned, push the slower agent into the stack, update the pokemon available to that agent


The calculation for route speed:

value = route_length/value_of_all_pokemon_on_route