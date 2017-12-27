## Welcome to the Virtual Assistant wiki!

![Virtual Assistant](./hello.gif)

### Wiki pages
There are wiki pages about this project, you can find all information there.
* [Home page](https://github.com/BiggyBaron/VirtualAssistant/wiki)
* [Terminology used](https://github.com/BiggyBaron/VirtualAssistant/wiki/1.-Dictionary)
* [Project structure: folders and files (What they do)](https://github.com/BiggyBaron/VirtualAssistant/wiki/2.-Project%20structure)
* [Architecture of the system](https://github.com/BiggyBaron/VirtualAssistant/wiki/3.-Architecture)
0. [Main function that controls all systems](https://github.com/BiggyBaron/VirtualAssistant/wiki/3.0.-Main%20functions)
1. [Classification Component](https://github.com/BiggyBaron/VirtualAssistant/wiki/3.1.-Classification)
2. [Rule-Based Reasoner Module](https://github.com/BiggyBaron/VirtualAssistant/wiki/3.2.-Rule-Based%20Reasoner)
3. [Case-Based Reasoner Module](https://github.com/BiggyBaron/VirtualAssistant/wiki/3.3.-Case-Based%20Reasoner)
* [All processes inside the system](https://github.com/BiggyBaron/VirtualAssistant/wiki/4.-Sequences%20inside%20the%20System)
* [Evaluation test and how we did it](https://github.com/BiggyBaron/VirtualAssistant/wiki/5.-Evaluation%20Test)
* [How to install and run this system](https://github.com/BiggyBaron/VirtualAssistant/wiki/6.-Getting%20started)

### About project
Virtual Assistant is the project of the Erasmus-Plus program students in the Middlesex University, London.
The main idea of the system is to control Smart-Home environment with dialogue based control interface.
The system is developed to assists people with different preferences in their Activities of Daily Life (ADL).
The system uses Graphical User Interface with text based dialogue
window; speech recognition and text to speech generating software (Google API). 
Virtual Assistant uses pre-defined preferences based on age of the user profile
with differentiated priorities of the needs including health, food, work, entertainment, security and
energy consumption of the devices. Virtual Assistant passed the validation tests done by
the developers and showed acceptable results in conflict resolution. The system uses Case-Based
Reasoning module to resolve conflicts, Feed-Forward Artificial Neural Networks to classify 
orders of the users and the reasons of the orders. Place of the research Sunny Hill House, Middlesex University, London.

![VirtAss demo page](./mockup.png)
Fig.1. Virtual Assistant Demo Page
## Research Question and Methodology

The aim of the research is to create a voice based dialogue manager for multi-users
with identical priority that allows controlling actuators inside the Sunny Hill House in
conflict situations. Conflict Resolution sub-system will communicate with different users
to collect the data about reasoning behind the actions they want to be done by the system.
For example, if two identical users want conflicted actions to be done they will
communicate with system to give reasons to act in the way they want. After that, the system
will make a decision based on the new information gained from users and will give
recommendations till the conflict will be eliminated. An example of that situation is
described in the scenario template in the end of the proposal.


## Built With

* [Flask web framework](https://www.jetbrains.com/pycharm/)
* [Lucid chart diagram online editor](https://www.lucidchart.com)
* [Pycharm IDE](https://www.jetbrains.com/pycharm/)
* [Una animated emojies](https://github.com/una/animated-emojis)
* [W3School CSS templates](https://www.w3schools.com/w3css/w3css_templates.asp)
* [Smart Home Controller VeraSecure](http://getvera.com/)

## Authors

* **Bauyrzhan Ospan** http://t.me/naboox *He wrote this project and wiki, by the way*
* **Mario Jose Quinde Li Say Tan**
* **Kenzhegali Nurgaliyev**

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details

## Acknowledgments

* Diseases and condition list is from https://www.cdc.gov/diseasesconditions/index.html
* Perceptron made on work of http://www.tarnlab.com/text-classification-using-neural-networks/

## Bibliography

* [Improved Multi-user Interaction in
a Smart Environment Through a Preference-Based Conflict Resolution Virtual Assistant](http://ieeexplore.ieee.org/document/8114654/)
* [A Sensitivity Analysis of (and Practitioners' Guide to) Convolutional Neural Networks for Sentence Classification](https://arxiv.org/abs/1510.03820)
* [Using argumentation to manage users’ preferences](https://www.sciencedirect.com/science/article/pii/S0167739X1630379X)
* [Is Context-aware Reasoning = Case-based Reasoning?](http://eprints.mdx.ac.uk/21527/)
* [A survey on managing users’ preferences in ambient intelligence](https://link.springer.com/article/10.1007/s10209-017-0527-y)
* [Learning frequent behaviours of the users in 
Intelligent Environments](http://ieeexplore.ieee.org/document/6516530/)
* [Distance Metric Learning for Large Margin Nearest Neighbor Classification](http://www.jmlr.org/papers/v10/weinberger09a.html)
* [Convolutional Neural Networks for Sentence Classification](https://arxiv.org/abs/1408.5882)
* [An Agent-Based Architecture for Sensor Data Collection and Reasoning in Smart Home Environments for Independent Living](https://dl.acm.org/citation.cfm?id=2966058)
* [Design and evaluation of a smart home voice interface for the elderly: acceptability and objection aspects](https://link.springer.com/article/10.1007/s00779-011-0470-5)
* [Configuration of smart environments made simple: Combining visual modeling with semantic metadata and reasoning](http://ieeexplore.ieee.org/document/7030116/)
* [Towards adaptive control in smart homes: Overall system design and initial evaluation of activity recognition](https://dspace.lboro.ac.uk/dspace-jspui/handle/2134/24473)
* [Machine Learning Based Adaptive Context-Aware System for Smart Home Environment](https://pdfs.semanticscholar.org/8cf5/fe5062727744f5429bb34d9c0bd24f439ee6.pdf)
* [An Ontology-based Context-aware System for Smart Homes: E-care@home](https://www.ncbi.nlm.nih.gov/pubmed/28684686)
* [Policy Conflict Resolution in IoT via Planning](https://link.springer.com/chapter/10.1007/978-3-319-57351-9_22)
* [Context-based conflict management in pervasive platforms](http://ieeexplore.ieee.org/document/7917567/)
* [SVM-Based Multimodal Classification of Activities of Daily Living in Health Smart Homes: Sensors, Algorithms, and First Experimental Results](http://ieeexplore.ieee.org/abstract/document/5352277/)
* [Context-Aware User Modeling and Semantic Interoperability in Smart Home Environments](http://ieeexplore.ieee.org/document/6735563/)
* [Text Categorization by Backpropagation Network](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.206.4349&rep=rep1&type=pdf)
* [Simulation of a Simple Bio-Mimetic Robot with Neuromorphic Control System and Optimization Based on the Genetic Algorithm](http://ijiet.com/wp-content/uploads/2017/09/9.pdf)
