We primarily store code on the GitHub repo and data on Dropbox.

There is one important principle: all files on GitHub and Dropbox are either completed (clean, documented, and checked into the system ready for others to use them) or abandoned (all files deleted), but never left indefinitely in a half-finished state. For storing intermediate work and personal files, you could set up a separate (private) Dropbox folder called project-name-temp.

GitHub and Dropbox have different features, which determine which file types we store on them. GitHub cannot store large files, but it keeps complete version histories and makes it easy to roll back to previous versions. Dropbox can store large files but doesn't do a great job at version control. We store all code and final output files on GitHub, everything else goes on Dropbox.

### GitHub repository
The GitHub repo has two main folders: `code` and `output`
* `code/build` contains all data prep code.
* `code/analysis` contains all code to construct tables and figures.
* `code/paper` contains all LaTeX code for the paper, this is the same code as on Overleaf. Clean all ancillary files (e.g. `.aux` `.bbl`) before pushing to the remote. 
* `output/figures` contains figures for the paper, created by scripts in `code/analysis`.
* `output/tables` contains tables for the paper, created by scripts in `code/analysis`.

GitHub has pretty limited storage. If for some reason a code or output file is larger than about 10 MB, store it on Dropbox.

### Dropbox
Dropbox stores all data files and other project documents.
* `Dropbox/project-name/data/raw` stores all raw data files.
 - The raw data folder contains an Excel sheet `raw_data_notes.xlsx` that details the source, who downloaded it, when it was changed, and what the data are.
 - All raw data should be in their original form. All processing (e.g. unzipping, manipulating, importing into R) is done by programs.
* `Dropbox/project-name/data/intermediate/` stores all intermediate data files, i.e. processed files created by the code.
* `Dropbox/project-name/papers` stores all relevant literature, typically in pdf format. Please use the following format to name files: authors-year-journal_abbreviation.pdf. See the example file in the template.

### Exploratory work
Especially early in a project, there will be exploratory work that may or may not go into the paper. This work could live in Git branches or `temp/` subfolders. Please keep this clean: once we are fairly sure that an analysis is not in the paper, it should be removed from the master repo. We can always return to it if needed.

### Code structure
In general, the code in `git/project-name/code/build/` will operate on data from `Dropbox/project-name/data/raw/` and place it in `Dropbox/project-namedata/intermediate/`. Then code in `git/project-name/code/analysis/` will take data from `Dropbox/project-namedata/intermediate/` and construct tables and figures to be placed in `git/project-name/output/...`. 

We also want to be able to trace dependencies and keep the folders clean of unused files. To the extent that is reasonable we want to do the following:
* `git/project-name/code/build/`, `Dropbox/project-name/data/raw/`, `Dropbox/project-namedata/intermediate/` should have parallel structures. For example, these folders might all have a subfolder called `nightlights` for the NOAA nightlights data, so code from `git/project-name/code/build/nightlights` prepares data from `Dropbox/project-name/data/raw/nightlights` and puts prepared data in `Dropbox/project-namedata/intermediate/nightlights`. 
* Number code files in the sequence they should be run within each folder. For example, `git/project-name/code/build/nightlights` may have a file `1-pull-nightlights-api.r` and `2-process-nightlights.r`. This is because we will not be doing everything with one click until the project is sufficiently far along that we are generating final products and, until then, we want it to be clear the ordering of how files should be run.

### Folder naming style
All folder names should be in GitHub style: all lower case and dashes `-` (not underscores `_`) for spaces.

### Offline projects
Some projects must be entirely disconnected from web access, e.g. projects at CRADC. We use the following approach:

* Set up the same folder structure (including a GitHub folder for code and output) on the local computer. Then regularly keep the local computer in sync with the master repo using the following protocol:
1. Work on the secure computer.
2. Copy the GitHub folder on the secure computer to a zip drive (or external hard drive).
3. Copy the GitHub folder from the zip drive to an internet-connected computer.
4. Pull from the master on the internet-connected computer and resolve any conflicts.
5. Push from the internet-connected computer to the master.
6. Overwrite the GitHub folder on the zip drive with the GitHub folder from the internet-connected computer.
7. Overwrite the GitHub folder on the secure computer with the GitHub folder on the zip drive.
