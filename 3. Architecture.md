# Architecture of the system

The system is module-component based.
#### Explanation
* All system is divided into parts: Core, GUI and etc.
* Functional unit of the system is module, that operates as a plug-in software: CBR, RBR and etc.
* Some modules grouped into components: Dialogue is ANNs and Dialogue Manager.
* Arrows is data transfer symbols.

![Architecture](arch.png)  
Fig.1. Architecture of the system  

#### BLocks in the Architecture Diagram

![Legend](arch-legend.png)  
Fig.2. Legends of the architecture diagram  

#### Diagram explanation

- GUI - web-pages
  - Login page - page where you choose user.
  - Control page - dialogue with system.
  - Preferences page - page to change the preferences of the users (no implementation yet)
  - Rules page - page of rules of the system (no implementation yet): forex, turn off kettle from 9.00 pm till 10.00 pm.
- Front end
  - Flask microwebframework for python 3 - controls GUI.
- Cloud API
  - Speech recognition - Google API to recognise voice input. [Google Cloud API](https://cloud.google.com/speech/)
  - Speech generation - Google HTML5 API TtS. [Google Voice Generator](https://developers.google.com/web/updates/2014/01/Web-apps-that-talk-Introduction-to-the-Speech-Synthesis-API)
- Core System
  - Dialogue Manager - module to communicate with the user; send data to the other modules;
  - Order Classification - Feed-Forward Artificial Neural Network: Perceptron with one hidden 10 neurons
layer, back-propagation optimisation method (gradient descent parameter = 1), that classifies orders into
4 groups (on and off state of two devices).
  - Reason Classification - Feed-Forward Artificial Neural Network: Perceptron with one hidden 10 neurons
layer, back-propagation optimisation method (gradient descent parameter = 1), that classifies reasons into
health, food, work, entertainment, security and energy consumption of the devices.
  - Rule-Based Reasoner - module that checks rules of the system and states of the devices
to control system if there is no conflict between user order and system state.
  - Case-Based Reasoner - module that controls the system if there is a conflict between
user input and system state or other user input.
  - Device Control Unit - module that controls and monitors state of the devices (in this particular case: Kettle and Lamp) via get/post requests to VeraSecure controller.
- Databases
  - MySQL database - as a database was used MySQL.
- Devices
  - Kettle and Lamp controlled by [VeraSecure](http://getvera.com/)
