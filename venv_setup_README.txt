LINUX ENVIRONMENT ONLY AT THIS TIME***

# intitialize virtual environment BEFORE running app

pip3 install virtualenv 
virtualenv my_env # create a virtual environment my_env
source my_env/bin/activate # activate my_env

## install transformers NLP toolkit

python3 -m pip install transformers==4.30.2 torch

### clone git repo

git clone https://github.com/ibm-developer-skills-network/LLM_application_chatbot
python3.11 -m pip install -r LLM_application_chatbot/requirements.txt

#### move app.py into path

mv app.py LLM_application_chatbot/
cd LLM_application_chatbot/
ls

#### change endpoint

'https://sinanz-5000.theianext-0-labs-prod-misc-tools-us-east-0.proxy.cognitiveclass.ai/chatbot'
