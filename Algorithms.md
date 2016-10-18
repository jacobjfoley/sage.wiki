SAGE allows algorithms to be added to its source code so that they can be used for different types of projects or compared against one another. You will find these in the /app/algorithms subdirectory. SAGE also allows the same evaluation code to be run against different algorithms. You'll find these in the /app/evaluations subdirectory. These features require you to have access to the server that is running your copy of SAGE and a degree of familiarity with programming.

## Algorithms
SAGE comes with a number of debugging algorithms, including algorithms that recommend none, shuffled, annotated and all items as suggestions. SAGE also contains SAGA and its variants, as well as the Rank, Vote, RankPlus and VotePlus algorithms. 

Algorithms can be changed by going to any project, clicking "Edit", and then typing the name of the algorithm in the algorithm field. Visiting an object or concept, causing the suggestion mechanism to trigger, will indicate whether the specified algorithm was able to be used. To revert to defaults, simply leave the project's algorithm field blank.

## Custom Algorithms
You can create your own algorithm by extending the SimilarityAlgorithm class in /app/algorithms and overriding the suggestions method. You should then register this algorithm in the Object and Concept classes in their ALGORITHMS constants hash, which maps the name provided in the project algorithm field to an actual class to be used for that object/concept. At this point it should be ready to go!

## Evaluations
SAGA comes with a selection of evaluations in the /app/evaluations subdirectory. These classes can usually be accessed in an interactive console (`rails c`), but rake job wrappers can also be created and provided to allow them to be accessed from the terminal.

* Acceptance provides the algorithms user acceptance rates for samples derived from a project. 
* Performance compares the true positives, true negatives, false positives and false negatives provided by an algorithm in the form of Precision, Recall, F Measure and Matthew's Correlation Coefficient (a.k.a. Phi Coefficient).
* Complexity analyses the distribution of concept and object interconnections formed by annotations.
* Analytics provides general statistics about a project, and is available in SAGE's user interface.