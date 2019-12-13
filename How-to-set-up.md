First u need to clone the repository:
* git clone https://github.com/doctorblinch/ipz_chat.git
Then create a virtual environment (optional, but recommended)
* python -m venv venv
Activate environment
* . venv/bin/activate
Install required libs
* pip install -r requirements.txt
Run project
* python start.py

Or using docker:

docker build -t ipz_chat .

docker run ipz_chat
 
