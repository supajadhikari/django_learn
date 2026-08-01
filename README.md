Link = https://www.youtube.com/watch?v=1dlLxeri-Pg
Completed upto time : 40 min

Things that i have learned: 

- Django uses the mvt architecture also known as "Model view template architecture". Its different from other mvc arcitecture "model view controller" which is used by other frameworks and a lot of things.
	- The major first step is to create a virtual environment which is crusial to do into the python project which has simple command (**python -m venv .venv**) this is the command where python -m venv is crusial we cant miss it and the .venv is a file name the name of the virtual environment of the python in every kind of project without virtual environment python is useless. This is the crusial step to  perform before starting any kind of python projects."
- Then you have to activate the virtual env to work. It also has a command called for (cmd) : **venv\Scripts\activate.bat** for the (powershell) : **.\venv\Scripts\Activate.ps1**
- Venv stands for the name of virtual env you have created.


- **MVC Frameworks**: Used by Ruby on Rails, Laravel (PHP), and Spring MVC (Java).
- **MVT Frameworks**: Used primarily by Django in Python.
- **Microservices** : Used primarily by spring boot , node.js , Fastapi etc..

**MVC frameworks Advantages**: 
1. High flexibility,
2. Total control 
3. Component Reuse
4. Strict Sepration

**MVC framework Disadvantages**: 
1. High complexity 
2. Steep Learning Curve
3.  Slower Initial Setup 

**MVT framework Advantages** 
1. Rapid Development
2. Framework Automation
3. Built in Security 
4. Loosely Coupled

**MVT frameworks Disadvantages**
1. Less control
2. Monolithic Overhead 
3. Tightly Bundled : Replacing default components (like the built in  ORM : object relational mapping) is difficult and complex. 

Now after completing all this lets start a django project by using command: 

before starting a django project we have to install django into the virtual env not into the global env where we need a command called **pip install django**. 

 (**django-admin startproject learning .**)  
1. Short explain of this command : **django-admin startproject** is the main command of the django application and the learning is the file name of the django project. and the . is also required in the project to point the exact location of the given file it holds it into current dir its the best practise to add . into the file.
2. After that we need to run the server by using command (**python manage.py runserver**) this command runs the server into the port 8000 local host. 
3. 
