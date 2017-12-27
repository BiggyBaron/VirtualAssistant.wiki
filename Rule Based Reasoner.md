# Rule Based Reasoner

Rule Based reasoner checks is there any conflict between user`s order and rules.
Algorithm:
1. Check is the device already in the status user wants, if yes -> return that it is already in the status user needs, else -> go to 2.
2. Check is there rule which states that the status of the device has to be at the opposite status that user needs, if yes -> return information about conflicting rule, else -> change device status.
3. If user says that he wants to change device`s status even there is conflict -> send conflict to CBR, else -> return to normal.

## Rule Based Reasoner Diagram
There is modular diagram of RBR module.  
All comments exist in the python script too.   
![Diagramm](./RBR.png)