# **Excel**
## About: 
MS Excel is a spreadsheet tool developed by Microsoft.  In the lab, it is typically used to record, organize, and code data and to perform basic analyses.  
## Where to find it/installation: 
Excel is installed on all computers in the RA office and in the 2nd floor running rooms.  It’s very unlikely you will ever need to install Excel, but if you do, you can get it the whole Microsoft package for free [here](https://software.wisc.edu/cgi-bin/ssl/csl.cgi) in the Campus Software Library (you need to log in with your WiscID.)  
## Use:  
Some basic Excel skills include creating/moving/deleting columns, entering data, sorting data in a column, and saving spreadsheets. If you are totally new to Excel and not familiar with these, check out the tutorials under the Resources header at the bottom of this entry.  
* **Create a table**:
You can create a table in Excel by highlighting the data you want to be in the table, then clicking “Format as Table” in the right/center of the upper bar under the Home tab.  (Or highlight, then “Insert” > “Table”).  Choose the style of table you’d like to use, then click Yes to confirm you’d like to use the highlighted data in the table.  The table format allows you to easily sort data—each column header should have a dropdown menu built into it, which allows you to sort/filter the contents of the column.   
* **Create a pivot table**: 
Highlight the data you want to appear in the pivot table, then click the Insert tab, then click the leftmost “PivotTable” button.  Select “New worksheet” if you want the PivotTable to appear on a new tab of your spreadsheet.  You will see a blank worksheet, and a bar on the right with a checklist of all your column headers.  Drag these into the boxes below to form your table.  Where you drop them depends on your specific objectives; the best way to figure this out is to just play around with it a little.  You can remove headers from the lower boxes by unchecking them in the checklist or by dragging and dropping them onto the checklist.
* **Create a chart or graph from a pivot table**: 
You can create a chart or a graph from a pivot table by clicking the “Insert” tab and then choosing “Chart” or “PivotChart”. 
* **Perform basic analyses**:  
You can perform some basic analyses (sum, mean, standard deviation, etc.) using the buttons under the “Formulas” tab, or by entering a function directly.  [Here](https://support.office.com/en-us/article/Excel-functions-alphabetical-b3944572-255d-4efb-bb96-c6d90033e188) is a list of functions provided by MS Office Support.  There are even functions for some statistical analyses such as Chi tests, F-tests, etc.  
## Resources: 
* MS Office Support provides some [tutorials](https://support.office.com/en-us/excel) on basic Excel functions, including PivotTables.
* At the DoIt Tech Store, you can [schedule a meeting](https://at.doit.wisc.edu/training/software-training-for-students/ask-a-trainer-topics/) with an Excel pro. 
* Maybe somewhat outdated (2010), but [this](https://www.youtube.com/watch?v=-SnBlC_1tSk) is a great YouTube video for the absolute beginner.  
  
  
# **E-Prime 2.0**  
## About:  
E-Prime is a platform used to create and run behavioral experiments.  Thanks to its “drag and drop” format and prespecified functions, it is an efficient/accessible alternative to writing code.
## Where to find it: 
E-Prime 2.0 is installed on the center PC (facing the windows) in the LCNL RA office.  It is also installed on all computers in the 2nd floor running rooms.  It can also be downloaded [here](http://www.pstnet.com/about.cfm?ID=173) as a trial version, which you can run up to 20 times without a serial number.  It may be helpful to have the trial version installed on a personal device, to be able to open and look at E-Prime data files without coming into the lab.    
## Installation/use:
When installing and running E-Prime, you must have the Product Key inserted in the USB drive of the computer you’re using.  LCNL has two of these—both are USB flash drives attached to floppy disks (one is purple, one is green.)  One of these is typically in the RA room, while the other is usually in one of the running rooms on 2nd floor.  If you don’t find one in either of these places, check in right-most metal cabinet in the RA office.  (There is also a yellow E-Prime Product Key which is not functional.)
When installing E-Prime for the first time, you will need a link to the download, and LCNL's Licensing information (User, Institution, and Serial Number).  
## Terminology:  
* .es2 File: This is an E-Studio file, i.e. where you create and edit your experiment.   
*  .ebs2 File: This is an E-Run file.  Clicking on a .ebs2 file will immediately launch your experiment; this is used for running participants. 
* .edat File: This is your data output file.  It records information such as participant number, trial number, date/time, and any other numerical data you've asked E-Prime to record. 
## Common issues:  
* **Clicking too fast**:  If you are running an experiment with no other bugs, and it suddenly crashes and displays a “Runtime error”, it is possible this occurred because you (or the participant) were advancing through the slides (e.g. clicking the mouse or hitting the space bar) too quickly.  There is no known solution to this error besides doing one’s best not to advance through the slides so rapidly.  
* **Files in wrong folder**:  If you have a List which references image files, the files either need to be in the same folder as the script you are running, or the folder they are in needs to be specified.  For instance, if your List contains a the filenames of images, the experiment will only run if the images are in the same folder as they script they are in.  If they are not in the same folder, you need to tell E-Prime which folder they’re in!  Go to List Properties > General, then add the folder name before the name of the attribute—for instance: Filename: images\Image.JPG.  
**HINT**: Make sure your files are named correctly/the correct file type (e.g. .JPG, .PNG) in the List!  Typos = errors. 
* **Microphone not plugged in**:  Since we are a lab which is generally interested in language, many of our experiments involve recording speech.  We use Blue Snowball microphones for this.  These can usually be found in one of the 2nd floor running rooms, in the right-most cabinet in the RA office, or plugged into one of the RA office computers.  If you run an E-Prime experiment with has a “Voice Input” function on any of the slides, you will encounter an error if you don’t have a microphone plugged into a USB port on the computer you’re using.  You don’t need the microphone to create the script, just to run it.  
* **Microphone/Mouse/Keyboard not added as input device**: It’s also important to make sure any devices participants will be using during the experiment are added as “Input devices” in your E-Prime experiment.  To add an input device, double click on the purple Experiment icon at the top of the Structure box.  Then, click the tab called ‘Devices’.  If the mouse/keyboard/microphone is not listed as a device and you plan to use it, click ‘Add’ at the bottom left of the screen, then select the device. If you do not do this, you will either receive an error, or these devices will be non-functional during the experiment.  
**HINT**: If participants are going to be using the touch screen monitor, the touch screen doesn’t get its own ‘Device input’ listing; it is considered the ‘Mouse’.  
* **Touch screen monitor**:  If E-Prime is moving particularly slowly or freezing on a particular slide, check to see if you’re running it on the touch screen monitor (bigger than the other monitors; currently installed in the station across from the door in room 273).  If so, make sure the touch screen is not activated (unless your experiment requires it).  There are a few cables connecting the monitor to the computer tower/outlet—you want all of these plugged in EXCEPT the black USB cable.  Having the touch screen plugged in tends to make E-Prime laggy and problematic.  
* **Dropbox**: Another thing that makes E-Prime (and everything else) slow and problematic is having Dropbox running on the computer you’re using.  When you turn the computer on, check to see if there is a little Dropbox icon on the bottom right of the screen (next to the date and time).  If there is, right click on it and choose Exit Dropbox.  
* **No product key**: It is possible to use E-Studio and E-Run without the USB Product Key dongle.  However, if the dongle is not plugged in, E-Prime displays a warning message for 10 very slow seconds before opening.  Furthermore, without the dongle plugged in, you are only able to save your edits a limited number of times (it is not clear how many times, or if this is just an empty threat.)  To save yourself time and frustration, it’s best to always have the Product Key plugged in when you run E-Prime.  
## Resources:
* Tutorials:  This tutorial (add link) leads you through the basics of creating an experiment in E-Studio.  
[Here](https://www.psy.uq.edu.au/formsandpolicies/download.html?file=1295) is another tutorial from the University of Queensland that may be helpful.
YouTube is often a great resource.  The [PST Channel](https://www.youtube.com/channel/UCQRRaQXRRNOKjQqy3vKDUOA) contains some useful demonstrations. 
* Forums: Strategic Googling is often the best way to solve an E-Prime problem.  There are countless forum entries where people post about and find solutions for their issues.  For instance, if you wanted to have your E-Prime script record reaction times for each trial, you could google “eprime 2.0 record RT” and find solutions (or at least good jumping-off points).  [This blog](http://www.e-primer.com/) created by Leiden University is also helpful!
* E-Prime Knowledge Base: [This website](https://www.pstnet.com/support/kb.asp) is produced by the creators of E-Prime, and thus has valuable information about the purposes of various tools/functions within E-Prime, the possible meanings of errors, and some basic trouble-shooting advice. 
* Slack Debug channel: The #debug channel in the LCNL Slack is a useful resource for solving problems someone in the lab may have encountered in the past!  The most efficient way to use this is to search for a keyword (e.g. “EPrime” or “runtime error”); this will take you to any posts in the #debug channel containing the search word.  
**HINT:** You should also post in the #debug channel with a detailed explanation of your issue—lab members are eager to help and have unique insights!  Plus, this means the problem and solution will be posted on the channel for future lab members to reference if they encounter the same issue.  
  
  
# **E-Prime 3.0**  
## About:  
E-Prime 3.0 is the newest iteration of E-Prime.  As of Spring 2017, the LCNL does not have a licensed version of EP3.  One can download a trial version [here](http://www.psychmate.com/net/pstnet/demos/eprime/RequestDemo.aspx), which can only be used in Evaluation mode (i.e., you cannot create or run custom experiment scripts with this trial version.)
  
  
  
# **_R_**  
## About:  
_R_ is a free programming software/language mainly used for performing statistical analyses on data sets.  
## Where to find it/installation: 
You can download _R_ [here](https://cran.r-project.org/mirrors.html).  It asks you to choose the location geographically nearest to you, though I don't think it's super crucial to be accurate in this regard (e.g. I chose Iowa State University, but I'm pretty sure there are closer locations listed.)  You also want to download the free desktop version of [R Studio](https://www.rstudio.com/products/rstudio/download/).  You should not need an activation or installation key for either of these downloads.  As of Spring 2017 _R_ is not installed on the RA office or running room computers.  
## Use:  
It is easiest to use R-Studio to run _R_. Here is an example of what R-Studio looks like: 
![](http://i.imgur.com/eRrRCW7.png)  
In the top left box, you can open or write code; however, this box does not alter the data set.  In the Console box, you can run lines of code which perform analyses on the data set.  The boxes on the right display information about your data, terms you’ve assigned values to, packages available to you, and plots/graphs/charts you create. 
Here are a few basic functions:
* **Install libraries**: The first time you run _R_, you will want to install any libraries you will be using.  
    install.packages("lmerTest")  
    install.packages("lme4")  
    install.packages("psych")  
    install.packages("ggplot2")  
    install.packages("lmSupport")  
    install.packages("rmarkdown")  
You only need to do this once, ever (unless you need to troubleshoot individual packages).
* **Activate libraries**: At the beginning of each session, you need to activate the libraries you will be using.  
    library(lme4)  
    library(psych)  
    library(lmerTest)  
    library(ggplot2)  
    library(lmSupport)  
* **Read in data set**:  You need to tell _R_ what data set (i.e. .CSV file) you will be analyzing.  Reading this into R will look roughly similar to this:  
exp.path <- "C:\\Users\\USERNAME\\FOLDER\\CSV-NAME.csv"  
exp <- read.csv(file = exp.path, header = T)  
This tells the program where your data set is, what it’s called, and that it has columns that have names.  
* **Annotations**: Any text which follows a # in _R_ is considered annotation—i.e., notes to yourself within a script that don’t “do anything”.  This is helpful for remembering what specific commands do, or asking questions someone else may later help with.  
For example, exp <- read.csv(file = exp.path, header = T) could come with an annotation which says
#this reads in the data file.  Annotated text appears green in R Studio.  
## Common issues: 
* **File type**: Your data set needs to be in CSV (comma separated values) format.  You can convert from an .xls file to a .csv using the Excel Save As function.  
* **Syntax**: _R_ syntax may be a bit strange if you're used to other coding languages.  [Here](http://www.computerworld.com/article/2497319/business-intelligence-beginner-s-guide-to-r-syntax-quirks-you-ll-want-to-know.html) is an article going over some of these nuances.  
## Resources: 
* Cheat sheets: There are many cheat sheets [here](https://www.rstudio.com/resources/cheatsheets/).  This [reference card](https://cran.r-project.org/doc/contrib/Short-refcard.pdf) is also helpful (though not very glamorous.)  
* YouTube tutorials:
[How to R](https://www.youtube.com/channel/UCAeWj0GhZ94wuvOIYu1XVrg)  
A [playlist](https://www.youtube.com/playlist?list=PL9HYL-VRX0oSFL5cDLSwDa8jKAa9RG8UR) of R-Studio tutorials
* Slack debug
* We are thinking of creating an LCNL _R_ tutorial! Stay posted.  
  
  
# **Praat**  
## About:  
Praat is a free software developed by the University of Amsterdam used to display, analyze, and edit audio files.  We have used it in the lab to measure voice onset times, but it has many other uses.  You can also write scripts within Praat to avoid manually analyzing files.  
## Where to find it/installation:   
Praat is installed on one of the RA office computers (the right-most one furthest from the doorway?).  Otherwise, it is free to download [here](http://www.fon.hum.uva.nl/praat/download_win.html). You do not need any activation key or license.
## Use: 
Here is an example of what Praat looks like with an audio file open: 
![](http://i.imgur.com/ZU8C1Ga.png)  
A few basic functions:  
* **Open/view audio files**: When Praat is open, click the dropdown tab named ‘Open’ in the leftmost ‘Praat Objects’ box. Click either ‘Read from file’ or ‘Open long sound file’ (if the file is longer than a few minutes). Select your file.  The name of the file will appear in the Praat Objects list—you can add multiple files to this list so you don’t have to go back and open each one individually.  Then, highlight the file in the list you wish to work with and click ‘View and Edit’.  
* **Listen to all or part of a file**: The grey bars at the bottom of the box (see image above) tell you how long a sound or section is and allows you to play it.  The lowest bar, ‘Total duration’, is the length of the entire audio file in seconds; if you click this once, Praat will play the entire audio file.  If you highlight a section of the audio by dragging a box with your mouse, or click somewhere in the file, new grey bars and times will appear, aligning with the sections you’ve created.  Clicking one of these once will play the audio from only that section.  For instance, if you clicked once on the grey box called ‘1.343628’, it would play the audio from 0 to the red line at 1.343628 seconds. If you clicked the right grey bar, it would play from 1.34628s to the end of the file. 
* **Zoom in**: You can also zoom in on sounds to do more fine-grain analyses.  To do this, you can either click the small box on the bottom left corner called ‘in’, then scroll to find the portion you’re looking for, OR highlight a segment of the file with your mouse and click the small box in the bottom left called ‘sel’ to zoom in on the highlighted portion.  If you were to select and zoom in on the beginning of the utterance in the image above, it would look like this:  
![](http://i.imgur.com/ZAYkKFk.png)  
To zoom back out, click the small button that says ‘out’.  
* **Crop**: To crop an audio file, highlight the section _you want to get rid of_.  Then, click the drop down tab, ‘Select’ at the top of the screen.  Choose ‘Move start of selection to nearest zero crossing’.  Then click ‘Select’ again- this time, click ‘Move end of selection to nearest zero crossing.’  Then, click ‘Edit’, then ‘Cut’.  The sound file should be reduced to only the selected portion.  Highlight the entire audio, click ‘File’, then ‘Extract selected sound (preserve times)’.  This adds this new segment to the Object List.  Then, in the list, highlight the new file, and click ‘Save’ on the top of the window, then ‘Save as .WAV file’ (usually, unless you want another file format.)  You have to make sure to manually type “filename.WAV”; otherwise, it won’t save as a .WAV file.  This creates a new file in the folder containing the parent file it was cropped from.  If you name it with the same file name as the parent file, it will overwrite that file.  
## Resources  
* Praat tutorials 
Very brief [overview](http://www.fon.hum.uva.nl/praat/manual/Intro.html) of a lot of basic Praat functions.
More in-depth [tutorial](http://savethevowels.org/praat/UsingPraatforLinguisticResearchLatest.pdf)
There are a lot of YouTube tutorials about Praat.  I found [this one](https://www.youtube.com/watch?v=GZMeCEzq2jc) helpful for learning how to determine VOT.  
* Praat scripts: [List](https://sites.google.com/site/praatscripts/) of Praat scripts gathered by Google.
* Debug channel: Always an option.  


# **MATLAB**  
## About  
MATLAB is a programming language/environment typically used for numerical computing.   
## Where to find it/installation/use:
If you are a student or faculty member, you can download MATLAB for free, [here](https://software.wisc.edu/cgi-bin/ssl/csl.cgi).  You will need an installation key and an activation key, both of which can be found on this site.  
**HINT**: Mind that you choose the correct keys for the year and version of MATLAB you choose to download!  
## Resources: 
* At the DoIt Tech Store, you can [schedule a meeting](https://at.doit.wisc.edu/training/software-training-for-students/ask-a-trainer-topics/) with a MATLAB pro. 
* The MATLAB [YouTube channel](https://www.youtube.com/user/MATLAB) has some training videos (if you scroll down far enough, there is a specific playlist for tutorials.)  
  
  
# **Chronset**  
## About 
Chronset is a program which detects voice onset times for short audio files, created by researchers at the Basque Center on Cognition, Brain, and Language. 
## Where to find it/installation:  
There is an online [platform](www.bcbl.eu/databases/chronset).  If preferred, you can download the source code from the same page, which needs to be run through MATLAB.
## Use   
To use the online program, put up to 500 .WAV files in a ZIP folder with no subdirectory structure (i.e. no folders within the folder).  Then, upload this folder to the Chronset site and enter your email address.  You will eventually receive a .txt file attached to an email containing the names of your files and their VOTs (this may take up to an entire day depending on how many files you uploaded and how many are ahead of yours in the queue).  
## Common issues: 
**Upload specifications**: .ZIP folder; no subdirectory structure; up to 500 short audio files (around 2-3 seconds); must be a .WAV file; folder must be less than 500MB in size.  
**MATLAB riddle**: As of Summer 2017, we are currently working on making the offline source code for Chronset functional.  Stay posted for updates.  
## Resources 
The creators of Chronset can be reached via email at chronset@bcbl.eu.  

## Additional resources for coding
[coding best practices](http://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.1001745)
