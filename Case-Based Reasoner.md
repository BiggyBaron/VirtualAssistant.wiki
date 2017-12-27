# Case-Based Reasoner
Case-Based Reasoner works by finding the lowest distance of input case to the cases inside the
database. CBR is an artificial intelligence approach to determine a similarity amongst a
set of cases. This method indexes cases from history of the system usage and retrieves best similar
case by measurement of distance between the input case and past cases. The result of finding best
match is stored inside the cases database to update the cases database and adapt old solution to
the new variables and environment.  
CBR is based on a suggestion that the similar cases have similar solution. The decisions in our
system is binary (0 for not change device status, 1 for change it). As a result, it is accessible
that CBR assumption works in our system.  
Most of the CBR systems uses k-nearest neighbour algorithm. The accuracy of this classification
algorithm seriously depends on the metrics or system of measurement used to compute distances
between different cases. The nearest neighbour algorithm determines the similarity or dissimilarity 
of a new case with the case base and follows a cyclical process of 
Retrieve-Reuse-Revise-Retain.  
In our case inputs to the system are in different system of measurements.
Cases in the system are build on preferences and priority of users of the system. Both two variables
have different basis. As a result, standard Euclidean Distance cannot be used as a distance measurement
algorithm. It was proposed to use Mahalanobis distance that is the global linear transformation tool 
of the input spaces of the cases from different classes separated by a large margins. Using of Mahalanobis
distance significantly increases kNN accuracy.  
![Mahalanobis](mahalanobis.png)
Fig. 1. Mahalanobis distance  

### Genetic Algorithm
In addition, there was used a Genetic Algorithm to find best value of Mahalanobis covariance matrix.
It is was set 3393 types of mutations patterns. The covariance matrix was used as genome of each speci 
in the epoch. As a result, each epoch system chooses best accuracy model and mutates it`s one hundred children
with different not significant mutations in the genome. Then the system iterate again while accuracy of the best
model (king) will not reach threshold value.  
![Genetic Algorithm](GA.png)
Fig. 2. Genetic Algorithm  

We have used two types of Case-Based Reasoner. First one was created without weights of the 
user`s personal preferences. Second one has it. As a result, second one reached best result (94%)
in 32 epochs. THe first one reached only 81,5% and stacked at it at 10th epoch.  
![GA with different CBR](CBR.png)  
Fig. 3. Different results of GA with CBRs  

We tested it with training/test (75%/25%) with 200 cases. GA reached best value at 32th generation.
##### 1st generation genome		
	
Input type |Usertype 1|	Usertype 2|	Reason 1|	Reason 2
----|------|------|------|-------	
Usertype 1	|0.0298|	-0.2119|	-0.3002|	0.2011
Usertype 2	|-0.0787|	0.4933|	-0.2002|	-0.0210
Reason 1	|-0.1792|	0.0087|	-0.0670|	-0.1022
Reason 2	|0.0890|	0.0100|	0.0287|	0.1011

#### 10th generation genome

Input type |Usertype 1|	Usertype 2|	Reason 1|	Reason 2
----|------|------|------|-------
Usertype 1	|1.0510|	-0.2039|	-0.6441|	0.4230
Usertype 2	|-0.2816|	0.2063|	0.3541|	-0.0887
Reason 1	|0.1314|	-0.5903|	0.0530|	-0.6356
Reason 2	|-0.2164|	-0.0895|	-0.5862|	-0.1165

#### 32th (best) generation genome

Input type |Usertype 1|	Usertype 2|	Reason 1|	Reason 2
----|------|------|------|-------
Usertype 1	|1.5882|	-0.3039|	-1.1047|	0.6826
Usertype 2	|-0.7584|	0.2737|	0.1781|	-0.2904
Reason 1	|0.1010|	0.0266|	0.3134|	-0.8066
Reason 2	|-0.3870|	-0.0481|	-0.1985|	-0.7557

  
There are some behaviour patterns in the genomic transformations between epochs that can be
mentioned. First of all, role of user that was changing the status (Usertype 1) was steadily
growing (Cell Usertype 1 x Usertype 1). On the other hand, the priority of second user was
steadily decreasing (Cell Usertype 2 x Usertype 2). The same pattern for reasons. For example,
the Cell Reason 1 x Reason 1 was steadily growing, while the Cell Reason 2 x Reason 2 decreasing step
by step at each epoch.  
There is possibility that the population has prematurely converged to a sub-optimal solution,
which can be efficient but not the best solution as usual for heuristic algorithms. To eliminate such scenario, there were multiple
executions of the genetic algorithm. As a result, all of them lead to the similar solution.  
What is more, there was not implemented cross-over function, we just declared set of mutations.
```Python
# Creating mutation patterns
    items = [-0.001, -0.01, 0, 0, 0.001, 0.01, -0.1, -0.0001, 0, 0, 0.1, 0.0001]  # Mutation types
    newI = []
    for p in permutations(items, 4):  # Permutation of mutation types
        newI.append(list(p))
    newI.sort()
    newI = list(newI for newI, _ in itertools.groupby(newI))  # It creates pattern of mutations
```  
New genome is created from superposition of old genome and mutation. 
![New genome](./mutation11.png)  
Fig. 4. Creation of the new genome    
It reached the best result at 32th generation that is the 3200 genomes later.   

![GA](chartGA.png)

  
### Modular diagram
There is modular diagram of CBR module.  
All comments exist in the python script too.  
![Main function blocks](CBR1.png)