PROJECT TITLE: EXOPLANET DISCOVERY METHODS AND OBSERVATIONAL BIASES.

            OVERVIEW:
The project investigates patterns in the NASA Exoplanet Archive catalogue, focusing on how exoplanet discovery methods are represented across different discovery facilities, orbital characteristics, planetary masses and host star properties.
The analysis explores how discovery methods have changed over time; whether discoveries are concentrated among a small number of facilities, and how the distributions of selected planetary and stellar characteristics differ across discovery methods.
The objective is to identify patterns within the catalogue while considering how observational methods, data availability and catalogue selection may influence the observed distributions.

            OBJECTIVES:
* Examine changes in the representation of exoplanet discovery methods over time.
* Identify the facilities contributing to the largest number of the catalogue discoveries.
* Investigate differences in orbital period distributions across discovery methods.
* Compare planetary mass distributions across discovery methods.
* Examine whether host star brightness and distance distributions vary across discovery methods.
* Identify potential observational and data-availability limitations affecting the interpretation of these patterns.

            DATASET:
The dataset was obtained from the NASA Exoplanet Archive.
The analysis uses a catalogue snapshot containing 4,575 planet records, with recorded discovery years ranging from 1989 to 2021.
# note that the NASA exoplanet archive is constantly updated. The results in this project corresponds to the downloaded dataset snapshot, not the current catalogue.

            DATA PREPARATION AND CLEANING:
The data was prepared for analysis using Python, Pandas and SQLite.
Preparations included:
*Loading the dataset into an SQLite database.
* Standardizing column names for consistency.
* Checking for duplicate planet records and duplicate planet names.
* Checking selected physical measurements for invalid zero or physical measurements.
* Reviewing categorical variables; discovery methods and facilities to make sure they don't hold invalid values such numbers and negatives.
Missing measurements were retained rather than automatically imputing them. Their availability was considered when interpreting comparisons involving planetary mass, orbital periods and host-star properties.

# Important data considerations:
 - missing measurements are not necessarily random and may reflect differences in observational methods or reporting practices.
 - Discovery year represents the recorded catalogue discovery year, which does not always correspond to the original observation date.
 - some variables describe the wider planetary system rather than an individual planet.
 - Multiple planet records may share the same host star.

             RESEARCH QUESTIONS AND ANALYTICAL APPROACH:
   
Research Question 1:





  
