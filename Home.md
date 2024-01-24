Welcome to the games-core wiki!

This library helps implement two players games.  
It is game agnostic, this means that, although this library was developed with the chess game in mind, it can also be used to implement other two-player games.

Here are the concepts that it manipulates and for which it provides a framework:  
- [AI engine](AI-engines)
  - Tree search
  - [Transposition tables](AI-engines#transposition-tables)
  - Iterative deepening
- [Move generators](Move-generators)
  - [Move sorter](Move-generators#move-sorter)
- [Evaluation functions](Evaluations-functions)
  - [Static functions](Evaluations-functions#static-functions)
  - [Incremental functions](Evaluations-functions#incremental-functions)

