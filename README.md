# CSC-122-Wk15
## Clone of a Clone

Implement a class Person which contains a name, height, and age.

A person can be "cloned" using a copy constructor or copy assignment.

The person created via copy should keep track of their copy depth. In essence, a fresh person has a copy depth of 0, a copy of them has a depth of one, a copy of a copy has a depth of two, etc.



However, every time you copy a person, the resultant person has a chance to be wrong. The chance should increase with clone depth, such that each level increases the odds of deformity by 10%. When a clone is made wrong, their name, height, or age, should be in some way distorted.



Also answer these TPQs:



1) What is a real world scenario where you might want to track the amount of times something has been copied?

2) Does this class need to follow the rule of three?

3) Imagine we wanted to prevent copying person with a clone depth past some threshold. How could we prevent the copy constructor from working when it receives an invalid argument?
