Disclaimer: Please support Bandcamp artists; as they make their hard work available for reasonable price! This program will only download 128k MP3's (good enough for a "preview"); purchase the artists work for 320k and FLAC's!

Note:If you have Python 3 installed, you may run into problems with the libraries. For beginners, I would recommend uninstalling Python 3 and 2 and re-installing if you are running into problems with packages not being found. If you need both, be prepared to Google around. This may be helpful: https://stackoverflow.com/questions/10763440/how-to-install-python3-version-of-package-via-pip

Step 1: Install Python2.7 (to a path like C:\Python27\)
https://www.python.org/download/releases/2.7.8/

2 options to setup system path: 
(Easy) Open administrator command prompt, and run 
```
cd C:\Python27\
python C:\Python27\Tools\Scripts\win_add2path.py
```
(2nd More reliable/manual option)-From http://www.aaronstannard.com/post/2012/08/17/How-to-Setup-a-Proper-Python-Environment-on-Windows.aspx

Add the Python 2.7 Directory to your System Path Environment Variable. 
In order to access Python via any command line prompt (and not just the Python-specific one), you’ll need to add the newly-installed Python 2.7 directory to your “Path” system environment variable. This makes it easier to access Python and run scripts in whatever shell you’re using to using (Command Prompt, PowerShell, and my personal favorite: Git Bash.)
So, go to Control Panel –> System Properties –> Environment Variables and select the PATH variable from the list below:


![image](https://cloud.githubusercontent.com/assets/5839163/4178608/55c35414-369e-11e4-8bd4-b569eae74ff7.png)


Click Edit

![image](https://cloud.githubusercontent.com/assets/5839163/4178610/61914634-369e-11e4-834c-1387e28214ba.png)

And append the Python path to the end of the string – the default path will be something like C:\Python27.
Also make sure you include the C:\Python27\Scripts in the Path too even if it doesn't exist yet – this is where your package management tools, unit testing tools, and other command line-accessible Python programs will live.
With that in place, you can now start the Python interpreter on any command prompt by invoking the python command.

Hopefully one of those methods worked for you.


Edit: Some of the PIP installation section may not be necessary with new versions of python, you may find that the "pip" commands work anyway without explicitly "setting it up". Try going to step 3.
Step 2: Install pip, follow the link's instructions. 
from https://pip.pypa.io/en/latest/installing.html
A basic summary, though: 
Download  get-pip.py https://bootstrap.pypa.io/get-pip.py  to your  Python folder on the C: drive
Run the Administrative Command Prompt (right click on command prompt and say "run as administrator". Navigate to your python folder, and run python get-pip.py
```
cd C:\Python27\
python get-pip.py
```

Step 3: If your global variable was set correctly, you should be able to run 
```
pip install mutagen BeautifulSoup4 requests slimit docopt wgetter slugify lxml
```
to install the dependencies for this script. If lxml reports errors, try installing Microsoft Visual C++ Compiler for Python 2.7

Alternatively, download a precompiled lxml from here http://www.lfd.uci.edu/~gohlke/pythonlibs/#lxml
Then install it with
```
pip install lxml-3.6.4-cp27-cp27m-win_amd64.whl
```

Step 4: Now, download the repository to your C: drive (or any other location, just be comfortable with getting there using cd in command prompt)

I recommend my fork of the bandcamp downloader to fix artist/album metadata reading in Windows 8 and Windows Media Player (until the fork gets merged back)  https://github.com/Bendito999/bandcamp-dl/archive/master.zip
However, here is the main repository file for when the patches get merged (if you want to use it instead): https://github.com/iheanyi/bandcamp-dl/archive/master.zip

Extract out the bandcamp-dl folder to your C:\ using Windows Explorer (or extract the entire archive to a "bandcamp" folder somewhere else, such as in your "Music" directory, especially if C: is giving permission issues)

Step 5: Then, navigate to your bandcamp-dl folder using Command Prompt

It should contain, with a number of other files, "bandcamp-dl.py"

An example of download using default settings,
```
python bandcamp-dl.py https://sdoggingsworth.bandcamp.com/album/snacks-hugs-and-rock-n-roll
```
Please support this artist, though, he is very deserving!

However, when I download, I don't like having the track number in the title (as it is already in the metadata). To change the naming structure, I use the --template command
```
python bandcamp-dl.py --template=%{artist}/%{album}/%{title} https://yourenigma.bandcamp.com/album/hippology
```

