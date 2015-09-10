#Welcome to the FlaskMp3Player wiki!

##Usage:
`python3 Main.py`  

**Or (if you want) specify host, port and the path of the mp3 files:**  
`python3 Main.py --host=localhost --port=8000 --path=.`  

**Where the values have to be:**  
_host_ - a String, default "localhost"  
_port_ - an Integer (0-64000), default 8000  
_path_ - a String representing the path, where the mp3 files are located (e.g. ~/Music), multiple paths can also  be separated by commas, defaults to "." (which is the local directory)  
It also walks over all subdirectories of path.
