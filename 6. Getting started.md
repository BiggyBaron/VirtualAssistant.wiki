
## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

### Prerequisites

1. Linux Uubuntu 16.04 (can be used any other Linux, but with other steps below)
2. Git 2.7.4.
```Shell
sudo apt install git
```
3. Python 3.6 and PIP for Python 3.6.
```Shell
sudo apt install python3-dev python3-pip
```
4. Copy repository of the system to your machine:
```Shell
git clone https://github.com/BiggyBaron/VirtualAssistant.git
cd VirtualAssistant
```
5. Install all libraries:
```Shell
sudo pip3 install -r requirements.txt
```
6. Download Natural Language Toolkit database:
```Shell
python3 install_nltk.py
```

### Installing MySQL
1. Update package index and packages:
```Shell
sudo apt-get update
sudo apt-get upgrade
```
2. Install MySQL:
```Shell
sudo apt-get install mysql-server
```
3. Set up MySQL (user=root, password="123"):
```Shell
sudo mysql_secure_installation
```
4. Check if MySQL is running:
```Shell
systemctl status mysql.service
```
5. Create MySQL database "virtass":
* Enter to MySQL command line (password=123):
```Shell
mysql -u root -p
```
* Enter MySQL command to create it:
```SQL
CREATE DATABASE virtass;
```
6. Import database from repository:
```Shell
cd VirtualAssistant/DataBaseBackup
mysql -u root -p virtass < virtass.sql
```

## Running all system

To run all system, go to the repository folder and start main.py:
```Shell
cd VirtualAssistant
python3 main.py
```
In browser open:  
https://localhost:8090/  
Or:  
https://your_ip:8090/  
