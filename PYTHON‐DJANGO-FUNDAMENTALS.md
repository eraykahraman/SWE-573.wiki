



# Django installation: 
cmd
mkdir djangogirls  -- creates a folder  
cd djangogirls -- changes directory to the created folder

python -m venv myvenv -- creates a virtual enviroment

myvenv\AScripts\activate  enables script on your virtual enviroment

python -m pip install --upgrade pip -- to be sure you havr latest version of pip sw

create a .txt file and type django 4.2.11 in it, dont worry latests version will be set.

pip install -r requirements.txt


# Start Django project
(myvenv) ~/djangogirls$ django-admin.exe startproject mysite . -- dot is very important
mysite folder will be ctreated in your directory that includes several python files, libraries etc...


# Start Django start application

Above steps sets django for yourapplication but now we need to set our main project.

python manage.py startapp mysite--- or blog in tutorial

then you have your application settings in blog folder and main settings in mysite fodler







