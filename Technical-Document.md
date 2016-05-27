#Technical Documentation

![Chart of Dependency](https://github.com/CBrooks12/greenFish/blob/master/greenFishDesign.png)

###System Requirements
  This web app has been tested on OSX Yosemite and Ubuntu 14.4.
###Basic Design of Current product
  This program runs a "good enough" sort* (revised during week 9) through all student response objects in the Response database. The Response database is filled by students filling out a form. They only see the form design of the given form number which correlates to a form held in the Course Form database. The Course Form objects hold the priorities of each question. These priorities are set by the instructor when they create a Form on their interface.
###Future Additions
  In the future, we would like to extend the team builder's use beyond 422. This would mean making a way for the instructor to design questions and answers within our algorithm specifications. We also like to optimize our algorithm more if possible. 

 - Note from Chris: The scoring algorithm can easily take new parameters. The algorithm goes through the list of scoring functions for each question, determines how each question is scored on the users, and returns that matrix and adds it to the running total. Currently there are about two questions that correctly score weighted responses that the sorting algorithm considers at this time. This number can easily grow to cover all the questions of the initial 10 given enough time. Two were used as an initial proof of concept.
Weighted priority is not considered at this time due to score balancing, but the functions support the input of the weights, they just are not implemented in the current scoring functions. Future functions may support them.

###Whiteboard Work
[Album](http://imgur.com/a/4iuOL)

###Slack text logs
[Paste Bin](https://justpaste.it/up3u)