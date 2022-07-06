# Quick start for beginners

## :white_check_mark: Requirements

Before starting :checkered_flag:, you need to have [Python](https://code.visualstudio.com/docs/python/python-tutorial#_prerequisites) and [virtual environment](https://code.visualstudio.com/docs/python/environments#_creating-environments) installed.

## :checkered_flag: Starting

```bash
# Clone this project
$ git clone https://github.com/jocile/nutrilab

# Access
$ cd nutrilab/backend

# Create a python virtual environment
$ python3 manage.py -m venv venv

# In Linux terminal run the project virtual environment
$ source venv/bin/activate

# In Windows prompt run the project virtual environment
$ venv\Scripts\Activate.bat

```

## Getting started in python language

create an index.py file to test the following commands:
```python

name = input('Digite your name: ')
age = input('Digite your age: ')
weight = 70.85
is_developer = True

print(type(name))
print(f"hello, {name} your age is {age} and your weight is {peso} kg. Is you developer? {is_developer}")
```

```bash
# Run the python program and and enter the name and age
$ python3 index.py

```
## References
To learn more read:
- [Getting started guide](https://www.python.org/about/gettingstarted/)
- [Thinking like a computer scientist with python](https://openbookproject.net/thinkcs/python/english3e/index.html)
- [Python Bibliotheca](http://www.openbookproject.net/pybiblio/)