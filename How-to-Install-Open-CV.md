* The goal of this wiki is to help you install python and OpenCV

# How to install Python
This wiki deal with python3 only as the python 2 is officially no longer supported.

## Mac
1. Download the latest package from the official python website - https://www.python.org/downloads/mac-osx/
> The latest version is 3.9.1
2. Double click on the downloaded package, you will see the below screen.
![Installation Screen](https://github.com/laidbackpeter/ImageAndVisionSystems/blob/main/installation%20screen.png)
3. Click continue until the installation process is completed.

### Confirm python3 is installed
1. Type the below commands on your terminal

`python -V`
> The expected output is `Python 3.9.1`. If you already had python installed the output will be the version of python installed.

## Linux
1. First open the terminal and run the below code to get all updates:<br>
`sudo apt-get update`

2. Next install the latest version of Python (3.9.1 as of now):<br>
`sudo apt-get install python3.9.1`

3. Confirm Python is installed by checking its version:<br>
`python3 --version`

## Windows

1.  Download the latest python from  - https://www.python.org/downloads/release/python-391/ 
2.  Choose and select “x86–64 executable installer” for Windows 10–64 bit computer
3.  Select location to save the executable file.
4.  Install Python 3.9.1 (64-bit) to your computer. When you run the executable file,you will see the screen below
![Installation Screen](https://github.com/laidbackpeter/ImageAndVisionSystems/blob/main/p1.PNG)
5.  Set “Python39” path and “Python39/Scripts” path to environment variable or you can choose add to path on the installation wizard
6.  Open command prompt and check the python version using
 `python --version`
![Check Version](https://github.com/laidbackpeter/ImageAndVisionSystems/blob/main/p--version.PNG)



# How to install a virtual environment
A virtual environment is a tool that helps to keep dependencies required by different projects separate by creating isolated python virtual environments for them. 

Virtual Environment should be used whenever you work on any Python based project. It is generally good to have one new virtual environment for every Python based project you work on. So the dependencies of every project are isolated from the system and each other.

There are many tools provide this virtualization e.g. pyenv, pipenv, virtualenv. Any tool will suffice but for this tutorial we will focus on pipenv.

## Mac
Open your terminal and run the commands below:
1. Ensure pip is the latest (For people who don't have the latest python)

`python -m pip install pip --upgrade`

2. Install pipenv

`pip install pipenv`

3. Verify pipenv is installed

`pipenv`

4. Create an env, make a directory where you want your env to be

`cd {location where you want to create your env}
mkdir image-and-vision-systems`

5. Cd into the directory and initialize an env

`cd image-and-vision-systems
pipenv install --python 3.9.1
` 
> This will create an virtual env with python 3.9.1 installed

6. Activate the env

`pipenv shell`


## Linux
1. First install pip:<br>
`apt install python3-pip`
2. Confirm pip is installed by checking its version:<br>
`pip3 --version`
3. Install pipenv (user installation to prevent breaking any system-wide packages):<br>
`pip3 install --user pipenv`
4. Install your packages:<br>
`pipenv install <enter-package-name-here>`

## Windows
1. Install using pip 
 `pip install virtualenv`
2. Upgrade pip using 
`python -m pip install -upgrade pip`
3. Create a virtual environment called venv 
`virtualenv venv`
4. Move to Scripts folder and activate venv virtual environment using 
`activate.bat`

# How to install OpenCV

## Mac
While inside the virtual env, on your terminal, run the commands below:

`pip install opencv-python`

## Linux
1. Install OpenCV:<br>
`sudo apt install python3-opencv`


## Windows
`pip install opencv-python`

# Confirming OpenCV is installed

## Mac
Run the commands below when inside the env

`pip freeze | grep open`
> opencv-python==4.5.1.48 should be in the output.

## Linux
Run the following code in the terminal: <br>
`python3 -c “import cv2; print(cv2.__version__)”`

## Windows
* Start python on CMD or open python IDLE.
* Import Open-CV library
`import cv2 `
* If the library gets imported then you've successfully installed Open-CV.
* To check the version you've installed:
`print (cv2.__version__ )`
![Check OpenCv version](https://github.com/laidbackpeter/ImageAndVisionSystems/blob/main/check_if_opnecv_installed.PNG)