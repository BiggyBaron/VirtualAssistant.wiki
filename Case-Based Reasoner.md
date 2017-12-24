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
  
In addition, there was used a Genetic Algorithm to find best value of Mahalanobis covariance matrix.
It is was set 82 types of mutations patterns. The covariance matrix was used as genome of each speci 
in the epoch. As a result, each epoch system chooses best accuracy model and mutates it`s one hundred children
with different not significant mutations in the genome. Then the system iterate again while accuracy of the best
model (king) will not reach threshold value.  
![Genetic Algorithm](GA.png)
Fig. 2. Genetic Algorithm  
  
There is modular diagram of CBR module.  
All comments exist in the python script too.  
![Main function blocks](main.png)