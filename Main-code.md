This folder contains the main program's operating system and algorithms.

## client
The client has the following api (all json based):
* Init the server with a case [0-15] from a command line.
* Get the underlining weighted (directed) graph - assume it is strongly connected (getGraph).
* Get the list of Pokemons (getPokemons), e.g., {"Pokemons":[{"Pokemon":{"value":5.0,"type":-1,"pos":"35.197656770719604,32.10191878639921,0.0"}}]} where value is the weight (grade), type is positive if the edge_dest > edge_src (else negative), and pos is the 2D position of it (here you need to find the edge - by the position & type).
* Get a list of all the Agents (in case an agent is on a node its “dest” is -1).
* Locate each Agent on a node (addAgent) - before the game starts.
* Start a game - each game has a fixed time - mostly 30-120 seconds.
* Get the remaining time (in mili seconds) for the game to be played
* Direct each agent to the next destination (chooseNextEdge) - this can be done only when the agent is on a node (not on an edge) - this is the main api for the algorithm.
* Move the agents: this is the main method that “plays the game” - in order for an Agent to grab a pokemon, the agent needs to be on the same (directed edge) & the server should be called (move) when the Agent is “close-enough” to the pokemon - Note: the exact distance is not given.
* Get the game info (getInfo): returns the grade, and the number of moves of the current game. This data is printed at the end of each game.

## game
The game class is the main operating system of the program. At first, before starting the game, the `distances` dictionary of the GraphAlgo will be calculated in order to efficient the `allocateAgent` function so it would run faster and will have an easier access to the available paths in the graph. 

## GraphAlgo
GraphAlgo contains the program's main algorithms. This class is based on 8 main variables:
1. `Nodes` - a dictionary containing the graph's nodes.
2. `Edges` - a list containing the graph's edges.
3. `distances` - a dictionary containing the distances(float) and paths(List) of the graph's nodes
4. `center` - the id of the graph's center point.
5. `up` - a list containing the upwards edges in the graph.
6. `down` - a list containing the downwards edges in the graph.
7. `pokemons` - a list of the given pokemons.
8. `agents`- a list of the given agents.

methods of the interface:
* _**load_json**_ - load a graph from a JSON format.
* _**load_agents**_ - load the agent's data from a JSON format.
* _**load_Pokemon**_ - load the pokemon's data from a JSON format.
* _**distances_nodes**_ - Using the Dijkstra's algorithm, this function update `distances` by calculating the shortest path between each and every node in the graph.
* _**center_point**_ - Finds the node which minimizes the max distance to all the other nodes, by looping through the graph's nodes, extracting the max distance of the node and returning the node with the lowest max distance.
* _**allocateAgent**_ - this method allocates an agent to a specific pokemon by reviewing the shortest path and lowest distance.

