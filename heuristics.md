Heuristic functions, which can be used to grade game state, are put in heuristics.js file. Best way to use them is put in code of your agent:

	var heuristics = require('../heuristics');
	
	class MySuperAgent{
	   constructor(){
	      ...
	      this.evalState = heuristics.betterHeuristic;
	   }
	}

and later call it like evalState(state).
