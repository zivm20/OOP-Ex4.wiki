## Parameters

* route - List of the edges the agent must pass through
* pokemon_route - List of pokemon assigned to the agent
* position - position since the last update
* time - timestamp at the last update
* current_edge - current edge of agent

## Functions

* update() - send move/next_node commands to the server iff the agent is close enough to the pokemon

* simulate_add(pokemon p) - returns the cost of adding some pokemon to the route and the new route

* simulate_remove(agent a) - returns the cost of removing all the pokemon that agent a will reach before this agent and the new route

* getState(int time) - get the expected parameters at the time "time"