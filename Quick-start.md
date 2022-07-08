# Quick start for beginners

## :white_check_mark: Requirements

Before starting :checkered_flag:, you need to have [Python](https://code.visualstudio.com/docs/python/python-tutorial#_prerequisites) and [virtual environment](https://code.visualstudio.com/docs/python/environments#_creating-environments) installed.

## :checkered_flag: Starting

1. Clone this project\
`git clone https://github.com/jocile/nutrilab`
1. Access\
`cd nutrilab/backend`
1. Create a python virtual environment\
`python3 manage.py -m venv venv`
1. In Linux terminal run the project virtual environment\
`source venv/bin/activate`

### For Windows:
* In Windows prompt run the project virtual environment\
`venv\Scripts\Activate.bat`
* If there are security issues on windows use\
`Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`

## install the software libraries
`pip install django`\
`pip install pillow`

## Starting the django project
`django-admin startproject nutri_lab .`

