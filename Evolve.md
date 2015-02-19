### Evolve: a Javascript Genetic Solver

Evolve is a simple genetic solver that iterates from a starting
generation until a solution is found or the maximum number of
generations is exceeded. From each generation, a number of elite candidates are retained and included in the next generation.
Each generation is culled to a given number of survivors, which are used to populate the next generation.
Evolve requires the following client-provided functions:

* **compare(candidate1, candidate2)** will be used to enforce a partial ordering of candidates and should return <0 iff __candidate1__ is more fit than __candidate2__.
* **generate(parent1, parent2, mutate)** will be called to construct the next generation from random pairs of current generation survivors. It should return an array of candidates derived from the given parents. Evolve provides a quasi-Gaussian interval mutator which can be used to generate these candidates. The given parents are ordered by decreasing fitness.
* **isDone(n, generation)** should return true when an acceptable solution is found and false to continue iterating. Non-convergent termination is handled by returning anything else. The returned result is stored in the __status__ attribute of the Evolve instance.

### Usage
To solve a problem using Evolve, simply declare the __generate__,
__compare__, and __isDone__ functions and pass them to an Evolve instance:
<code>

	function generate(parent1, parent2, mutate) { ... return [...]}
	function compare(candidate1, candidate2) { return ... ? -1 : 1 }
	function isDone(n, generation) { return ... ? true : false }

	var evolve = new firepick.Evolve(generate, compare); 
	var solutions = evolve.solve([guess1], isDone);
	if (evolve.status === true) {
		console.log("Solution is: " + JSON.stringify(solutions[0]));
	} else {
		console.log("No solution found");
	}
</code>

### Customization
Customization is supported with the following fluent interface chained methods:

* **withElite(nElite)** sets the number of top candidates that are retained from generation to generation. Default is `1`.
* **withSurvivors(nSurvivors)** sets the number of survivors that are used to seed the next generation. Non-survivors are culled. Default is `20`.
* **withMutate(mutate)** sets the default mutator passed to __generate(parent1, parent2, mutate)__. Default mutator is __mutate(value,low,high)__, which is a quasi-Gaussian number generator that returns a number within the [low,high] interval using a probability distribution whose median is __value__.

### Example
We can use Evolve to calculate the square root of 200:
<code>

	var N = 200;
	var N2 = N == 2 ? 2 : N/2

	function isDone(n, generation) {
		if (Math.abs(N - generation[0]*generation[0]) < N/1000) {
			console.log("Solved in " + n + " generations: " + generation[0]);
			return true;
		}
		if (n >= 100) {
			console.log("Giving up after " + n + " generations");
			return null;
		}
		return false;
	};

	function generate(parent1, parent2, mutate) {
		var kids = [mutate(parent1, 1, N2)]; // broad search
		if (parent1 === parent2) {
			kids.push(mutate(parent1, 1, N2)); 
		} else {	// deep search
			var spread = Math.abs(parent1-parent2);
			var low = Math.max(1, parent1-spread);
			var high = Math.min(N2, parent1+spread);
			kids.push(mutate(parent1, low, high));
		}

		return kids;
	};

	function compare(a,b) {
		return Math.abs(N-a*a) - Math.abs(N-b*b);
	};

	var evolve = new firepick.Evolve(generate, compare);
	console.log("guess1:" + guess1);
	var solutions = evolve.solve([(1+N2)/2], isDone);
	if (evolve.status === true) {
		var solution = solutions[0];
		console.log("The square root of " + N + " is " + solutions[0]);
	} else {
		console.log("No acceptable solution found after " + evolve.iGeneration + " generations");
	};
	console.log("Last generation:" + JSON.stringify(solutions));
</code>

Sample output:
<code>

	The square root of 200 is 14.141570085623052
	Last generation:[14.141570085623052,14.150935461527204,14.153892698614934,14.17426997671429,14.19392792483326,14.332573518864258,13.91076108853851,14.688915834371711,14.733652675545184,15.560874432759821]

</code>

### See Also

* [Evolve.js](https://github.com/firepick1/FireREST/blob/master/www/js/Evolve.js)
