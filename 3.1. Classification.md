# Order and Reason Classification

## Feed-Forward 2-layer Backpropogation Neural Network
Text classification is non-trivial complex task that is cannot be solved sequentially or by sequential algorithms
artificial neural network systems (ANN) provides the better solution. Backpropagation
as an ANS is very useful in recognizing complex patterns and performing nontrivial 
mapping functions. The figure below represents a simple Feed forward neural network (FNN)
diagram. The rounded
objects represent the artificial neurons or processing elements of a neural
network. The directed lines that are connecting the neurons are
called weights that are the multiplication coefficients for input signal. 
Also every line of processing elements is a layer
of a network.  
![FNN](./ANN.png)  
Fig. 1. Order and Reason Classification Neural Network Topology  
### Topology of the ANN
#### Input layer
Input layer consist of input neurons that are binomial representation of the unique stemmed
words (stemmed by LancasterStemmer from Natural Language Toolkit library) inside the text that
is already cleaned from punctuation and meaningless words like articles.  
In a text document a word may exist in a different morphological
variants. For example the word “love” may also exist in other 
morphological variants such as “loving”, “loved”. While these
morphological variants are different word forms, that represent
same concept. In text categorization and other similar tasks it is
desirable to combine these morphological variants of the same
word into one canonical form and represent it like vector that is called stemmed version.  
For example, stemmed word "paracetamol" is:
```Python
{"paracetamol", [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]}
```
#### Hidden layer
A feed-forward neural network applies a series of functions to the data. 
The exact functions will depend on the neural network used: 
most frequently, these functions each compute a linear transformation of 
the previous layer, followed by a squashing nonlinearity.
While training the ANN (see below) it was concluded that the accuracy of the neural network does not
significantly changes between one hidden layer neural network and multiple hidden layer neural network.  
The most efficient number of hidden layer neurons (14) was found by calculation of the delta
that was calculated by 1000 iterations of Backpropogation training algorithm with standard
training/test set especially created for this experiment.  
![DeltaXHiddenLayer](./HL.png)  
Fig. 2. 1000 iteration of different sized ANNs  

#### Output layer
Output layer gives vector of possibilities that the text is inside of classes.
The most possible class is the classification answer of the neural network.  
```Shell
python3 ./FNN/ReasonClassifier/bot.py
Your reason is: I need to finish my project about flu.
Output vector for your reason classification is: 
I need to finish my project about flu. 
 classification: [['Work', 0.99951473383654765], ['Health', 0.056650409249493161], ['Entertainment', 0.0011293354032656073], ['Energy', 1.4169164768812246e-05], ['Security', 1.238332260956378e-05], ['Food', 3.1674436013529605e-07]]

Process finished with exit code 0
```
In this example user typed that he wants to change device status because he needs to finish 
a project about flu. Classifier says that it is 99.9% about work, and a little bit (0.05%) about heath issue,
because his project about flu. The system normally does not accept any classification lower that
80% possibility, and if user says something not correlated to the predefined preferences, the system
will skip classification and ask again.  
```Shell
python3 ./FNN/ReasonClassifier/bot.py
Your reason is: Gylym janyp turg`an s`yraq
Output vector for your reason classification is: 
Gylym janyp turg`an s`yraq 
 classification: []

Process finished with exit code 0
```
For example, here user typed "Gylym janyp turg'an s'yraq" (Kazakh Language: Science is a burning candle).
The system did not managed to classify this reason.

### Training

It was used Backpropogation method for artificial neural network 
weights of the synapses optimisation.
The Backpropagation learning rule based on
supervised learning. In order to train neural network, a set of
training documents and a specification of the pre-defined
categories the documents belong to are required. Training and testing
sets were created specially for this experiment. There were used 
common English phrases and their synonyms to create set of sentences
and their class. 
During training, the connection weights of the neural network
are initialized to random values. The training examples in
the training set are then presented to the neural network
classifier in random order, and the connection weights are
adjusted according to the Backpropagation learning rule. This
process is repeated until the learning error falls below a predefined
tolerance level (99.95%). Below there is a training of the Reason Classifier.
```Shell
python3 ./FNN/ReasonClassifier/train.py
Input matrix: 260x198    Output matrix: 1x6
delta after 10000 iterations:0.00195103818538
delta after 20000 iterations:0.00132469839464
delta after 30000 iterations:0.00105975676227
delta after 40000 iterations:0.000905619354028
delta after 50000 iterations:0.000802125845806
delta after 60000 iterations:0.000726645045015
delta after 70000 iterations:0.000668536139359
delta after 80000 iterations:0.000622059862315
delta after 90000 iterations:0.000583815748815
delta after 100000 iterations:0.000551645861196
saved synapses to: ./include/synapses.json
processing time: 103.20042490959167 seconds

Process finished with exit code 0
``` 
#### Backpropogation Rule
Let`s assume that *N* is neural network, *c* is number of connectors, *n* inputs and *m* outputs.  
> Below, *I<sub>1</sub>, I<sub>2</sub>, ...* will denote vectors in ***R**<sup>n</sup>* (inputs), 
*O<sub>1</sub>, O<sub>2</sub>, ...* will denote vectors in ***R**<sup>m</sup>* (outputs),
*w<sub>1</sub>, w<sub>2</sub>, ...* will denote vectors in ***R**<sup>c</sup>* (weights).  

1. Neural network is the function *O = F<sub>N</sub>(w,I)*.  
2. Backpropogation trains ANN by taking as input set (*k*) of training examples *(I<sub>1</sub>, O<sub>1</sub>) ... (I<sub>k</sub>, O<sub>k</sub>)*.
3. It starts with random weights *(w<sub>1</sub>) ... (w<sub>c</sub>)*.
4. Algorithm executes ANN with that inputs and weights and calculates delta from output set.
5. Then it is applied Gradient Descent to the function *w↦E(F<sub>N</sub>(w, I), O)* with *w* from random value.
6. Because *N* is superposition of the sigmoid functions it is obvious that it is differentiable, so at the point **a** which is defined by random weights and training set, *F<sub>N</sub>(w, I)* decreases at the direction of Negative gradient of *F<sub>N</sub>* at **a**, -𝝯*F<sub>N</sub>*.
7. Then it gives us that *F<sub>N</sub>(w<sub>0</sub>, I)*\>*F<sub>N</sub>(w<sub>1</sub>, I)*\>*F<sub>N</sub>(w<sub>t</sub>, I)* because *(w<sub>t</sub>, I) = (w<sub>t-1</sub>, I) - 𝞭*𝝯*F<sub>N</sub>(w<sub>t-1</sub>, I), t≥0*. So, sequence converges to local minimum of *F<sub>N</sub>*. (𝞭 - Step size)
8. Repeat with next sequence.  

##### Python example
The gradient descent algorithm is applied to find a local minimum of the function f(x)=x4−3x3+2, with derivative f'(x)=4x3−9x2.  
```Python
# From calculation, it is expected that the local minimum occurs at x=9/4

cur_x = 6 # The algorithm starts at x=6
gamma = 0.01 # step size multiplier
precision = 0.00001
previous_step_size = cur_x

df = lambda x: 4 * x**3 - 9 * x**2

while previous_step_size > precision:
    prev_x = cur_x
    cur_x += -gamma * df(prev_x)
    previous_step_size = abs(cur_x - prev_x)

print("The local minimum occurs at %f" % cur_x)
```

## Usage of code
### Training
1. Create or edit dictionary of classes inside the ./<Reason or Order>Classifier/dict/ folder.
2. Name of the txt file is the name of the class, phrases inside is the sentences of classes.
3. To add class: create new txt file with name: <Classname.txt>.
4. Fill up file with examples.
5. Go to folder ./<Reason or Order>Classifier/ and create new dictionary:
```Shell
python3 createDict.py
```
6. Run training function:
```Shell
python3 train.py
```
7. It will output you result:
```Shell
python3 ./FNN/ReasonClassifier/train.py
Input matrix: 260x198    Output matrix: 1x6
delta after 10000 iterations:0.00195103818538
delta after 20000 iterations:0.00132469839464
delta after 30000 iterations:0.00105975676227
delta after 40000 iterations:0.000905619354028
delta after 50000 iterations:0.000802125845806
delta after 60000 iterations:0.000726645045015
delta after 70000 iterations:0.000668536139359
delta after 80000 iterations:0.000622059862315
delta after 90000 iterations:0.000583815748815
delta after 100000 iterations:0.000551645861196
saved synapses to: ./include/synapses.json
processing time: 103.20042490959167 seconds

Process finished with exit code 0
```
### Usage
1. Go to folder ./<Reason or Order>Classifier/
```Shell
cd ./ReasonClassifier/
```
2. Run robot:
```Shell
python3 bot.py
```
3. It will ask you to give answer and shows classification:
```Shell
python3 ./FNN/ReasonClassifier/bot.py
Your reason is: I need to finish my project about flu.
Output vector for your reason classification is: 
I need to finish my project about flu. 
 classification: [['Work', 0.99951473383654765], ['Health', 0.056650409249493161], ['Entertainment', 0.0011293354032656073], ['Energy', 1.4169164768812246e-05], ['Security', 1.238332260956378e-05], ['Food', 3.1674436013529605e-07]]
Your reason is: 
```
That is all.