Below are links to software manuals that might be useful.

We use GitHub for coding task management and version control. 
In essence, you can think of GitHub as a data storage system like Dropbox, except that Dropbox automatically updates from the cloud, whereas (for good reasons) you have to tell GitHub to update from the cloud. To do this, 
1. Open GitHub desktop.
2. Click on the "Current repository" tab near the top left, and change to ProjectName.
3. Click on "Fetch origin" near the top middle to update your local files to the same state as the master
4. Make whatever changes you want in the files. 
5. Write a brief description of the changes you made in the Summary box near the bottom left of GitHub desktop.
6. Click "Commit to master" at the bottom left.
7. Click "Push origin" near the top middle to push your changes to the master repository, so that others in the group have them.

You can also do this using shell commands:
1. Open Git Shell, Git Bash, or similar shell command window.
2. Change directory to the repository, e.g. type `cd GitHub/ProjectName`
3. Type `git pull` to update your local files to the same state as the master
4. Make whatever changes you want in the files.
5. Type `git add .` to snapshot your changes.
6. Type `git commit -m "[descriptive message]"`, where "[descriptive message]" is a brief description of the changes you made.
7. Type `git push` to push your changes to the master repository, so that others in the group have them.

General resources:
- [AEM 7130 lecture notes on coding and Git](https://github.com/AEM7130/SPRING2019)
- [Grant McDermott's lecture notes on the shell, data science in R, and Git](https://github.com/uo-ec607/lectures)

Resources for learning Git and GitHub workflow:
- [GitHub cheat sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf)
- [10-minute GitHub guide](https://guides.github.com/activities/hello-world/)
- [GitHub learning resources](https://help.github.com/articles/git-and-github-learning-resources/)

_Python_ is a flexible object oriented programming language with many uses in the lab.

- [Software Carpentry](http://swcarpentry.github.io/python-novice-inflammation/)
- [Dive into Python](http://www.diveintopython.net/)
- [QuantEcon](https://quantecon.org/)

We use _R_ and _Stata_ to analyze data, and Julia for numerical or structural work.

- R 
    - [Software Carpentry: Analysis](http://swcarpentry.github.io/r-novice-gapminder/)
    - [Software Carpentry: Programming](http://swcarpentry.github.io/r-novice-inflammation/)
    - [R for Stata Users](https://edisciplinas.usp.br/pluginfile.php/176854/mod_resource/content/3/R%20for%20Stata%20users.pdf)
    - [Swirl](http://swirlstats.com/)
- Stata 
    - [UNC Population Center](http://www.cpc.unc.edu/research/tools/data_analysis/statatutorial)
    - [A Little Bit of Stata Programming Goes a Long Way](http://www.stata.com/meeting/11uk/baum.pdf)
    - An Introduction to Modern Econometrics Using Stata, hard copy
    
- Julia
    - [QuantEcon](https://quantecon.org/)