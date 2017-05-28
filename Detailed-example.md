This module was created to play with grammar evolution ideas.

Simply saying it is a brute-force generator for given grammar with ability to catch matching constructs.

For instance, following code will define grammar to catch constructs that produce the very same output for given formula.

	var lang = {
		entry: "<expr>",
		"<expr>": [
			"<expr> <op> <expr>",
			"<fn>(<expr>)",
			"<var>",
			"<const>"
		],
		"<op>": ["+", "-", "*", "/"],
		"<fn>": ["sin", "cos",],
		"<var>": ["x",],
		"<const>": ["1", "2"],
		bindings: {
			sin: Math.sin,
			cos: Math.cos,
		}
	};

    // we are going to prove that given grammar can produce this formula: sin(2*x)
	var testFunc = x => 2 * Math.sin(x) * Math.cos(x); 
	var testPoints = [-1, -.9, -.8, -.76, -.72, -.68, -.64, -.4, -.2, 0, .2, .4, .63, .72, .81, .9, .93, .96, .99, 1];
	var testResults = testPoints.map(x => testFunc(x));

	var gebf = require('gebf');

	var result = gebf(lang, testFunc, testPoints, testResults);

	console.log(result);

After a while, it produces following result:

    [ 'sin(2 * x)', 'sin(x * 2)', 'sin(x + x)' ]