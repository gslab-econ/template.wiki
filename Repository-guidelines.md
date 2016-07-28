This page outlines how some of the GSLab directory principles should be 
implemented in the organisation's repositories. Repositories should have the following directories: 

Project directories to be committed to the GitHub repository:
-------------------------------------------------------------
- /source/: for code specific to a given subtopic or a task; 
- /output/: for log files and small outputs; and 
- /lib/: for general code libraries drawn upon by multiple scripts in /source/. 

Project directories not to be committed to the GitHub repository:
-----------------------------------------------------------------
- /data/: for data drawn upon by scripts in /source/; and 
- /results/: for the larger outputs of /source/ scripts.

The make.py script
------------------

Subdirectories of the /source/ directory should each have a make.py script that executes the subdirectory's code in a logical way. A make.py script should generally:

- Access the GSLab Python library,
- Load the required path files,
- Clear output destination directories,
- Define/begin a log, and
- Run the subdirectory's script(s).
- To facilitate the use of make.py scripts as described above, we include paths.txt files in /source/ subdirectories that define the name of the job, the job's /source/ subdirectory, the job's /output/ subdirectory, and--if the script produces large outputs--its /results/ subdirectory.