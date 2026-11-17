**Function:**

The program takes XRD data and produces chosen graph types, a combined peak table, and a calculation I often use for an Anton Paar XRDynamic 500.



**Goal**
This program was written to automate the process of compiling peak data into a single table, generate graphs, and remove the need for repeat calculations.



**Initial Setup:**

\-A directory that contains the project files should be created with an applicable name as graph titles will pull from this name.

\-Files used for graphing will be in this level of the directory as .csv in the default csv export format output of the Anton Paar XRDview software. File names will be used for labeling in all graph legends.

\-For peak tables a sub directory titled "peak data" will be required which contain each diffractograms peak data in the default excel export format that of the Anton Paar XRDanalysis software. The file names will be the label for their respective data in the combined data table.

\-The alpha-beta calculation will be carried out by analyzing the generated combined peak table and using a standard method. After which a calculation table excel file will  be saved to the "peak data" directory.



**Running the program:**

\-This program can be run anywhere as part of the user input will be to provide the file path to the directory of interest.

\-Starting the program will open a terminal which after \~30s will display the main menu of the program prompting you to \[1] Run program or \[2] close the program.

\-Upon running the program the user will give the file path to the relevant data outlined in the previous section.

\-The next inputs will prompt the user with options for available outputs.

\-After all options are selected the program will execute saving any selected graphs to the directory provided and if selected the peak data and alpha beta calculations to the "peak data" sub folder.

The program will then return to the main menu for repeat uses.





**Things to remember:**

**-------------------**

\-Having any of the needed files open will cause the program to crash. Closing the file and rerunning the program will fix that issue.

\-Additional runs will overwrite the previous graphs generated given that they share the same name. Graph types each have their own name and the labeled graphs have that as part of their name to generate different ones and compare them without overwriting.

