# Photo_retouch_flask

Clone the repository:
git clone https://github.com/tezeract-ai/Photo_retouch_flask.git


Create a conda environment with python 3.6
##### conda create -n envname pyhton=3.6

Open the cloned folder

Install the requirements:
##### pip install -r requirements.txt

Running the script:
##### python run.py

After running the above command you will see the ip where the code is running

As in my case it is http://192.168.10.28:5000

Paste it to postman and add this '/api/apply_makeup' to the above ip

Select Body then formdata add the keys and files(images).

![image](https://user-images.githubusercontent.com/55943161/180720627-545d437f-9930-4161-9df9-865337c15b51.png)
