Environments have:

* cell state map : boolean map of live/dead cells
* list of protein maps: boolean (or int density?) maps of protein present/not present for each protein


each iteration, the environment:

1. calls each cell's internal run() function to allow protein synthesis/responses
2. executes the "rule" of the game (e.g. Conway's GoL rules)