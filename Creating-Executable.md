* An executable of RunClient.py can be created using pyinstaller (this has only been tested in a Windows environment).  

To create the executable you need RunClient.spec (see note below) and the folder bundle_data (which contains the image and font files needed to run the program). 

* To run pyinstaller:
…\source> pyinstaller --onefile RunClient.py
* Running pyinstaller will create an executable in the folder: "dist" 
* Copy "bundle_data" into "dist" and "dist" will then contain all needed for someone else to run this program.  


Note: After running pyinstaller lines 5 to 7 of the spec file which instruct the executable to look in bundle_data are removed from the spec file - so a copy of the original spec file is included (RunClient_withadded_filesinlines5to7.spec).

