An evaluation function is a function used to estimate the value or goodness of a position (usually at a leaf or terminal node) in the game tree.

In this library, the estimation is represented by an integer. It is recommended, but not mandatory, to have evaluations able to be coded by a short (It made it compact enough for storage in [transposition tables](AI-engines#transposition-tables), and usually, precise enough to get a good evaluation accuracy.
The default win score returned by the ```com.fathzer.games.ai.evaluation.Evaluator``` complies with this advice.

# Static functions
A static evaluator is the simplest kind of evaluators. It evaluates the position represented by a [move generator](Move-generators) that is passed to its ```evaluate``` method. It is usually stateless and thread safe, so quite easy to develop. In the other hand it could be far slower than [incremental evaluation functions](#Incremental-functions).

The ```com.fathzer.games.StaticEvaluator``` interface implements the appropriate behavior of most of the ```com.fathzer.games.ai.evaluation.Evaluator``` interface and let you implements the only relevant method: ```int evaluate(B board)```.

# Incremental functions

# Zero-sum games