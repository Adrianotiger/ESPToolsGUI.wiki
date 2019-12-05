If you want build the exe by yourself, you need Python 3.7 and CX_Freeze 6.

 - Download Python from the windows store (https://www.microsoft.com/en-us/p/python-37/9nj46sx7x90p)  
 - Open you Powershell or CMD and download CX_Freeze: `pip install cx_Freeze`
 - Go to the exes directory and execute the build: `python .\setup_esp.py build`
 - Now, you should have a subdirectoy with all files: all exes, python37.dll and a lib folder.