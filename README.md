# Carriage256

INSTRUCTIONS: 
-Run processing file first: carriage256_processing.Rmd
-Then run carriage256_analysis.Rmd

What we did…
Ensuring connection and GIT access*
Allocating roles:*
-Role 1: Cleansing and processing data 
-Role 2: Statistical analysis and data visualisation output 
-Role 3: Create plan, document, check reproducibility. 
Created GoogleDoc for common workspace until GitHub set up
Created repository: Name [Carriage256] [https://github.com/pkonn1/Carriage256.git]. 
Team name and URL shared on moodle 
Created Rmd files for data cleaning and analysis [names] 
Data set obtained / data collected [insert how] 
Data collection. (Assigned method: pen and paper)*
Data transferred to excel spreadsheet. Columns renamed 
-ALL RECORD DATA (PEN PAPER)
-data transferred into Excel. Columns named to be Rstudio compatible and easy to read. 
-dataset email *confidentially and securely*
-Data folder created within folder Carriage256

Data decision making: 
-age: covariate in regression (remove NA [2/36])
-gender: not included due to lots of no responses/ prefer not say (12/36 responses to gender [ one of these GD]
-current Health issues: combined MH and PH → binary 0[ no issues MH opr pH]. 1, YES TO AT LEAST 1 (indepent variable)
⇒ FOR CURRENT PHYSICAL HEALTH WILL COUNT YESOFTEN AAND YES SOMETIMES AS YES. 
-Belief: outcome variable  (dependent variable) 
-2 models: one to test for MH vs PH separately. 

ADD equation. 
Belief= B0

Glm (belief ~ current health issues + age) 
Glm (belief ~ mental health + physical health + age). 
Data cleaning - merging. → push cleansing/ processing script to GIT. 
Role 2: Run analysis script. → produce outputs. 


 filename:
 overview: statistical analysis and data visualisation output.
 

NB: ENSURE DATA NOT SHARED OR PUSHED TO GITHUB

Stepwise cleaning: 


Document 2: Process Document
Document 2: Process document
-Data processing: cleansing and processing the data 
Filename: carriage256_processing.Rmd
overview: load and clean data.

Looking at current data, smoking vs PH. Unsure if we heard variables correctly at beginning. Asked or clarification byt was advised couldnt be told about this. As a team decided to stick with PH. 

Looking at extra data sets (SE, P, A,, B)- all have Age, gender, phyiscal, mental, beleif, ID. Then we have region available for all. Smoker available in SE, P, A, B but not in ours. SES5 only in SE- unsure what this means (assumptons of Socioeconom status)- decided to remove. 
=however based on tht gener not well recorded- have decided to remove. 
-excluding ID as not relevant. 

Looking at data: 
-select common columns
-Typos (physical) 
-decided to rename our columns to match columns of P, A and B (E..G → MH) to make more consistent. 
-Dont touch downloaded data sets. 

Subsetting each data set so that it only includes relevant columns 

Convert to binary and create factors. 
Document 3: Analysis and output Document
Document 3: Analysis and output document 
-Statistical analysis outline
-Visualisation production
Filename: carriage256_analysis.Rmd
overview: load and clean data.


