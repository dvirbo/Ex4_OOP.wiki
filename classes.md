This folder contains the main objects in the program. While `agent` and `pokemon` are the main characters in the program, `node`, `edge` and `position` are the main objects in the graph's structure.

## agent
The agents are one of the 2 main characters in the game. Each agent has an id, value, src, dest, speed and pos.
* `id` - an identity number of the agent
* `value` 
* `src` 
* `dest` - in case an agent is on a node its “dest” is -1.
* `speed` - the speed of the agent
* `pos` - a geo position of the agent, depending on the number of agents:
  1. when the number of agents is 1, the position of the agent will remain as the initial position.
  2. when the number of agents is 2, the position of the first agent will remain as the initial position, and the second agent's position will be the center of the graph.
  3. when the number of agents is 3, the position of the first agent will remain as the initial position, the second agent's position will be the center of the graph, and the third agent's potion will be assign to a random node in the graph.

## pokemon
The pokemons are the other main character in the game. Each Pokemon has value, type, pos, edge, myAgent.
* value - the grade of the pokemon
* type - will be 1 if the pokemon is on an edge that goes upwards, and -1 otherwise. 
* pos - a geo position of the pokemon.
* edge - by using the `findEdge` function in the GraphAlgo class, the edge of the pokemon will be set by its pos.
* myAgent - by using the `allocateAgent` function in the GraphAlgo class, an agent will be assign to the pokemon.

## node
The vertex in the graph. Each node in the graph has a key, tag, inEdges, outEdges, pos.
* key - an identity number of the node.
* tag 
* inEdges -  a dictionary containing the in edges to the node.
* outEdges -  a dictionary containing the out edges to the node.
* pos - a geo position of the node.

## edge
The edge in the graph, Each edge has src, dest, weight and tag.
* src - the id of the edge's source node
* dest - the id of the edge's destination node
* weight - the weight of the edge
* tag

## position
A geo position represented by (x,y,z) coordination.