## Parameters

* route - List of the edges the agent must pass through
* target - current targeting pokemon
* position - position since the last update
* time - timestamp at the last update
* speed - speed of the agent
* interval - interval size to test proximity
* weight - distance passed on the current edge
* src - the source (Node) of the current edge
* dest - the destination (int) of the agent

## Functions

* update(GraphAlgo,Client,pokemons) - handle updating the parameters using calculations

* server_update(json_string, time, GraphAlgo) - update the agent using the given parameters from the server

* update_route() - update our destination and return the new destination to be handled

* distance(p1,p2) - return the distance between 2 points

* collide(GraphAlgo,p) - return true iff the agent collides with the point in this time interval

* calcPos(distance,GraphAlgo) - return the position that is "distance" units away from our agent

* set_pokemon_target(GraphAlgo,pokemons) - set the target of our agent to the best pokemon from pokemons

* path_to_pokemon(GraphAlgo,pokemon) - return the fastest path to pokemon from this position