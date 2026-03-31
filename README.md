How i created the venv, activated it, and froze it after installing the dependencies:
python -m venv venve
venv\Scripts\activate
pip freeze > requirements.txt


the project structure is like the following:
- \data : for data :)
- \notebooks for out code later
- \venv don't mind it, it just gets created when setting up the venv
- requirements.txt : has all the dependencies so you can download them as below


How Nermine and my Meryem should set it up:
create the project folder and go to it in the terminal (cd)
python -m venv venv
venv\Scripts\activate 
pip install -r requirements.txt (this would install all the packages and dependencies in their project environment)

now for downloading the data set from Kaggle and placing it in /data:
pip install kaggle
kaggle datasets download -d mateuszbuda/lgg-mri-segmentation -p data/
in the past command i was required to verify my identity which required me to create a kaggle account, generate a token
and then add a kaggle.json file in .kaggle folder in Users/<my-username> on my PC
