```
VirtualAssistant
├── CBR: Case-Based Reasoner Folder
│   ├── CBR.py: Execution of Case-Based Reasoner (Training and Usage)
│   └── kings.txt: Logging file of Train Function
├── DataBaseBackup: Backup of the MySQL Database 
│   └── virtass.sql: Tables of the Database
├── FNN: Feed-Forward Neural Network folder (Classification Modules)
│   ├── OrderClassifier: Module of Order Classification
│   │   ├── dict: Training dictionaries of Order Classification 
│   │   │   ├── KettleOff: Dictionary of phrases to turn off the Kettle
│   │   │   ├── KettleOn: Dictionary of phrases to turn on the Kettle
│   │   │   ├── LampOff: Dictionary of phrases to turn off the Lamp
│   │   │   └── LampOn: Dictionary of phrases to turn on the Lamp
│   │   ├── include: Directory of include files of the Order Classification
│   │   │   ├── classes.json: Classes of classification (orders)
│   │   │   ├── output.json: Output of training sets (classes)
│   │   │   ├── synapses20_0.1.json: Synapses of the FNN
│   │   │   ├── synapsesOrder.json: Copy of previous file
│   │   │   ├── training.json: Training sets
│   │   │   └── words.json: Word bags
│   │   ├── lib: Library created to make the Classification work
│   │   │   ├── __init__.py
│   │   │   ├── modsGlobal.py: Library to be executed from root directory
│   │   │   └── mods.py: Library to be executed from OrderClassifier directory
│   │   ├── bot.py: Script to play with Order Classifier
│   │   ├── createDict.py: Core function used by train module - creates dictionary from dict files
│   │   ├── __init__.py
│   │   └── train.py: Trains FNN
│   └── ReasonClassifier: Module for Reason Classification
│       ├── dict: Training dictionaries of Reason Classification
│       │   ├── Energy: Dictionary of phrases about Energy issue
│       │   ├── Entertainment: Dictionary of phrases about Entertainment issue
│       │   ├── Food: Dictionary of phrases about Food issue
│       │   ├── Health: Dictionary of phrases about Health issue
│       │   ├── Security: Dictionary of phrases about Security issue
│       │   └── Work: Dictionary of phrases about Work issue
│       ├── include: Directory of include files of the Reason Classification
│       │   ├── classes.json: Classes of classification (reasons)
│       │   ├── output.json: Output of training sets (classes)
│       │   ├── synapses20_0.1.json: Synapses of the FNN
│       │   ├── synapsesOrder.json: Copy of previous file
│       │   ├── training.json: Training sets
│       │   └── words.json: Word bags
│       ├── lib: Library created to make the Classification work
│       │   ├── __init__.py
│       │   ├── modsGlobal.py: Library to be executed from root directory
│       │   └── mods.py: Library to be executed from ReasonClassifier directory
│       ├── bot.py: Script to play with Reason Classifier
│       ├── createDict.py: Core function used by train module - creates dictionary from dict files
│       ├── __init__.py
│       └── train.py: Trains FNN
├── images: Images for README.md
│   ├── arch.png: Architecture of the system
│   └── UML.png: UML Sequence diagram
├── static: Emojies used by Virtual Assistant to show emotions
│   ├── already.gif
│   ├── hello.gif
│   ├── reason.gif
│   ├── sorry.gif
│   ├── sucsses.gif
│   ├── waiting.gif
│   └── yesno.gif
├── templates: HTML pages used by Flask to render weg-pages
│   ├── js: Backup of Javascript files (they are inside of templates)
│   │   ├── googleAPI.js: Speech recognition
│   │   └── tts.js: Text-to-Speech Generator
│   ├── layout.html: Layout HTML of footer and menu, etc.
│   ├── login.html: Login page
│   ├── main.html: Control Page
│   ├── reason.html: Control Page - Reason Classification
│   ├── summary.html: Control Page - Summary of the Evaluation
│   └── yesno.html: Yes/No Page of Control Page
├── answer.txt: Instructions for Evaluation test created by Randomizer
├── Classification.py: Order and Reason Classification Module that uses library and files from FNN folder
├── _config.yml: Git configuration file
├── DM.py: Dialogue Manager, uses RBR, CBR, Classification Modules
├── install_nltk.py: Installation file for Natural Language Toolkit
├── LICENSE: MIT license
├── main.py: Project execution file, controls everything
├── manual.txt: Manual for Evaluation Test created by Randomizer
├── RBR.py: Rule-Based Reasoner, connects to MySQL and VeraSecure
├── README.md: README.md file for Git home page
├── requirements.txt: requirements for Python 3 envieronment, install by sudo pip3 install -r requirements.txt
└── summary.txt: Summary text for Evaluation Test created by Randomizer
```

Summary: 20 directories, 89 files