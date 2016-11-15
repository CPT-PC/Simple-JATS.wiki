In the process of transformation of a non-structured document into a structured one, we add tags, complexity and make decisions. As non-structured document have informal and subjective content model, it is impossible to ensure, for any document, a reliable transformation. But it is possible to check errors and some kind of confidence level of each process step. 

Whenever there is more than one possible option, the decision can be reconsidered based on your degree of confidence. And when CPU time is not a problem, the confidence levels of each option can be compared, to do better choices. 

... Anyway, the most usual is a option correlated to a probability, like "template probability", so we have a priory probabilities and confidences as parameters in decisions. And usually there are a human decision: when automated decision seems dangerous, ask to human.

The big picture is: each step make decisions, and after some advance it is possible to review decisions, deciding whether to return to a previous step.  This  big picture seems a [backtracking algorithm](https://en.wikipedia.org/wiki/Backtracking).
  
...

  