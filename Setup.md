You will need the following software or website login credentials.

### Software
#### GitHub
We use GitHub for task management and version control. Send your GitHub username to Ivan so you can be added to the group.
If you have not used GitHub before, [join GitHub](https://github.com/join) and also either [install GitHub desktop](https://desktop.github.com/) if you prefer to use GUIs or [install Git](https://git-scm.com/downloads) if you are comfortable with command line interfaces.

#### Overleaf
We use [Overleaf](https://overleaf.com) as our cloud-based latex editor. It can sync with our output files (tables, figures) on GitHub.

#### R
Data analysis will be done in R or Stata.
[Download R](https://cran.rstudio.com/).  
You should also install [R Studio](https://www.rstudio.com/products/rstudio/download/) to edit R code.

#### Stata
Data analysis will be done in R or Stata.
[Buy Stata](http://www.stata.com/order/).  

#### Python
Some API scripts may require Python.
[Install Python 3](https://www.python.org/downloads/).

#### Julia
Numerical projects should be done in Julia.
[Install Julia](https://www.julialang.org).

#### Dropbox

### Setting up the GitHub repository and Dropbox folders
We store files on both a GitHub repo and Dropbox folder, depending on the file type. For each new project, we thus need one GitHub repo and one Dropbox folder, each with the same project name (e.g. "birds" or "ocean-pollution"). If the project does not yet exist, one person on the team needs to set these up and invite the other team members. 

#### Initial setup
The one team member who is setting up the folders should:
* Go to the [GitHub folder template](https://github.com/cornell-seere/repo-template) and follow instructions in the readme to set up a new repo called project-name. Then invite the rest of the team on GitHub.
* Download the [Dropbox folder template](https://github.com/cornell-seere/dropbox-template) and follow instructions in the readme to set up a new repo called project-name. Then invite the rest of the team on Dropbox.

#### Cloning GitHub repo to each team member's computer
After the master GitHub repo has been set up, each team member needs to clone the repo to their own computer. (This is analogous to adding a shared dropbox folder.) 
One way to do this is to open GitHub desktop and go to File->Clone repository. Then put in the username/repository `irudik/project-name` and click `Clone`. For Local path, Windows users should use their Documents folder. Do not clone into a folder synced to Dropbox, as git and Dropbox do not get along.