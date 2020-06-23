Installing Cygwin, GCC
Windows – Installation
1) Visit http://www.cygwin.com/. 
2) Look for the section "Installing Cygwin" and select the appropriate version (32 bit or 64 bit) for your PC. 
3) Download the setup file chosen. Based on the OS version we will get a file named setup-x86_64.exe (64-bit installation).
4) Execute setup-x86_64.exe (64-bit installation) or setup-x86.exe (32-bit installation) and click on “Next >”. We will see the welcome screen.
5) Select the option to setup from the internet and click next.
6) Choose a path to download.
7) Select the option “Use System Proxy Setting” and click on Next.
8) Choose the download site.
9) Cygwin will start the installation process.
10) When we get the next window, if we click on “All”, we will see all the existing packages. Do not choose anything; simply click Next leaving everything as default. This will install the default tools and libraries.
11) Click on “Next >”
12) Once the installation finishes, select the option “Create icon on Desktop” to easily access the Cygwin terminal. Click on “Finish”
13) The installation finishes
 
Downloading QUIZGAME.
1) Install Git (User can use Git bash or any other software of choice to clone the project).
2) Create a new folder for the project. Right-Click inside the folder and open git bash here. Right-Click +” Git Bash Here”.
3) Type the following command in the git terminal:
Git clone  https://github.com/parth4719/Group_J_QUIZGAME
OR
Go to the link https://github.com/parth4719/Group_J_QUIZGAME  and click on Clone or Download and download the zip folder of the software.

Running Quizgame software:

1) Compiling the project.
a) Open the downloaded folder, open  ..\ Group_J_QUIZGAME.
b) search for main.exe file 
c) or else you can open from src folder, open main.c in any ide and compile code. 
 

2) After you open main.exe, you will see welcome to quiz game screen.

The welcome screen has the following options. 
1.	To “start” the quiz, press “s”.
2.	To view the “highest score” press “v”.
3.	To “reset score” press “r”.
4.	For “help” press “h”.
5.	To “quit” press “q”.

If you press the wrong key then it will tell you that you entered the wrong value and please re-enter the correct option.
 
Now, let’s start quiz by pressing S. It will start the quiz with first question and 30-second timer. The user has to give an answer to each question in 30 seconds. if user failed to give an answer in the given time, it will move to the next question. This will continue until the 10th question. After completing the quiz, it will give the user score value and recorded highest score value.  
 
If you want to check the highest score recorded in the system. Press “v” and it will show you the highest socre value. And it will ask you to press any key to return to the main menu. 

If you want to reset the highest score, press “R”. It will be reinitialized the highest score to ‘zero’. And it will ask you to press any key to return to the main menu
 
If you need help with quiz rules, press “H”. it will reach you to QUIZGAME rules. And it will ask you to press any key to return to the main menu.
 
If you want to quit the Quiz game. Press “Q”. It will close the main.exe file. 
