When running pyscan, we typically currently use python 3.12.8, python virtual environments, and jupyter notebooks in visual studio code. 

From an admin user’s account:
1.	Python environments on SON:
a)	Install python globally from the python website:
i.	https://www.python.org/downloads/
ii.	Currently using 3.12.8
iii.	https://www.python.org/downloads/release/python-3128/
iv.	Do a custom installation and ensure that python is installed for all users, remove restrictions for path length (as required), make this the python path. 
a)	Make a virtual environment to be used for all users:
i.	Open cmd.exe
ii.	Make folder c:\snl\users
iii.	From this folder use the command 
`python -m venv pyscan_env` where pyscan_env is the environment name
2.	VSCode installation/setup
a)	Install VSCode, ideally for all users: https://code.visualstudio.com/
b)	Install VSCode plugins:  python, jupyter, flake8 (turn off flint)
c)	Open the folder c:\snl\users in vscode
d)	Open a terminal in vscode
e)	Change the default profile to cmd.exe
f)	If pyscan_env is not activated, activate via the command
`pyscan_env\Scripts\activate`
g)	Go to settings, search for venv.  Add `c:\snl\pyscan_env` to the environment list
3.	Download and install pyscan package
From vscode cmd.exe
a)	Download pyscan from git hub with 
`git clone http://github.com/sandialabs/pyscan`
b)	Set proxies with
`set http_proxy={proxy address}`
`set https_proxy={proxy address}`
c)	Sometime it’s useful to use trusted hosts in pip with:
`pip config set global.trusted-host "pypi.org files.pythonhosted.org pypi.python.org" --trusted-host=pypi.python.org --trusted-host=pypi.org --trusted-host=files.pythonhosted.org`
d)	Install pyscan from the pyscan folder via
`cd ./pyscan`
`pip install -e .`
e)	Myseriously, sometimes I had to use a proxy directly in the pip install
`pip install --proxy={proxy_address} -e .`
Next steps:
Python and pyscan is installed for all users in the pyscan_env environment. 
This environment should be accessible to all users in vscode. 
Other users (other than the main, admin installing user) might have to implement step 2. g. to actually see the enivornment when using jupyter notebooks in vscode.
