1. Download and install Python, latest 3.x version. Installation folder: C:\Python310

https://www.python.org/downloads/

2. Run cmd. Press Windows Start and type in 'cmd'. When it shows up - open it. Windows console should show up.

3. Type in line by line. Press Enter after each line. Don't close the console.

C:\Python310\Scripts\pip install requests
C:\Python310\Scripts\pip install tqdm

4. Download a script in C:\Temp folder. If this folder doesn't exist - create it.
https://raw.githubusercontent.com/nextgis/resource2archive/master/getfullresource.py

5. Return to console. Type in:

cd c:\temp

6. Type in:

python getfullresource.py --url demo --login guest --password guest --layer_id 4248 --zip c:/temp/output.zip

change demo, guest, guest, 4248 values to your values.