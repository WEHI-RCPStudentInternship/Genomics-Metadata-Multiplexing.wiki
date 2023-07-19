the 4th week

* Accessing Sample Data 
Supposed to open it using FlowJo, which we had no access to. Directly opened it with fcsparser. Guess this is even better?

* Merging Documents
1. Currently being done manually -> aim to develop a streamlined process that automatically merges homogeneous .fcs files 
   Question: Are these .fcs files output to the same computer? Are we supposed to develop a function (can be a library) that searches for homo 
   docs and combine them, or a function that requires manually input of homo docs' names. 

2. Are we supposed to merge the whole files or merge the sections of files? Or only merging the summary tables? 



* Documents produced by the FACs Lab
1 with cell names and counts, the other one with the summary table

* Current design
1. Input the directories of files that need to be merged into a list
2. Input this list into a function written by us, which goes through the list and opens each file, extracts the component that needs to be processed
3. While opening each .fcs file, the function also merges it with the previous merged data table
4. Output the complete merged file into the .xlsx form


18th July 2023 Meeting Agenda
1. Addressing the questions listed above
2. Going through the current design to spot if there is any flaw within the design
2. Discussing possible next-steps

