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

NOTE: The NASA exoplanet archive is constantly updated. The results in this project corresponds to the downloaded dataset snapshot, not the current catalogue.

            DATA PREPARATION AND CLEANING:
The data was prepared for analysis using Python, Pandas and SQLite.
Preparations included:
*Loading the dataset into an SQLite database.
* Standardizing column names for consistency.
* Checking for duplicate planet records and duplicate planet names.
* Checking selected physical measurements for invalid zero or physical measurements.
* Reviewing categorical variables; discovery methods and facilities to make sure they don't hold invalid values such numbers and negatives.
Missing measurements were retained rather than automatically imputing them. Their availability was considered when interpreting comparisons involving planetary mass, orbital periods and host-star properties.

Important data considerations:
 - missing measurements are not necessarily random and may reflect differences in observational methods or reporting practices.
 - Discovery year represents the recorded catalogue discovery year, which does not always correspond to the original observation date.
 - some variables describe the wider planetary system rather than an individual planet.
 - Multiple planet records may share the same host star.

             RESEARCH QUESTIONS AND ANALYTICAL APPROACH:
   
   
Research Question 1: How has the distribution of exoplanet discovery methods changed over time?

Approach:

Annual discovery method counts and percentages were calculated and compared over time. Annual percentages were used to account for differences in the total number of catalogue records across years. Broader time periods were also examined to summarize changes in method representation.

Key Findings:

* Radial Velocity dominated the recorded discoveries during the earlier years of the dataset.
* Transit discoveries began appearing in the catalogue in 2002 and became increasingly prominent during the following years.
* 2010 was the first recorded year in which Transit overtook Radial Velocity in annual representation.
* Transit accounted for approximately 83.34% of records during 2010 - 2019.
* The relative representation of Radial Velocity declined although it remained an important discovery method.

These patterns describe the distribution of the records in the analyzed catalogue and should not be interpreted as a complete measure of worldwide discovery activity.

![Discovery methods over time](images/annual_representation.png)


Research Question 2: Which discovery facilities contributed the most to the exoplanet catalogue?

Approach:

Facility-level discovery counts and percentages were calculated. Cumulative contributions were also examined using a pareto-style analysis. The composition of discovery methods within leading facilities was also compared using percentage distributions.

Key Findings:

* Kepler contributed 2,402 records, representing approximately 52.50% of the dataset.
* Kepler and K2 (it's extended mission) together accounted for 62.93% of all records.
* The top 5 facilities contributed to approximately 76.59% of all records; and the top 10 accounted for approximately 87.41% of the total records.
* Discovery method composition varied across facilities. For instance Kepler and K2 were overwhelmingly associated with Transit, while W. M. Keck Observatory was records were mostly associated with Radial Velocity.

The findings indicate a concentration of catalogue records among a relatively small number of facilities.

![discovery facility contribution](images/facility_contibution.png)


![discovery method composition](images/method_composition.png)


Research Question 3: Do Orbital Period distributions differ across discovery methods?

Approach:

Orbital Period distributions were compared using medians, interquartile ranges (IQRs) and boxplots . Logarithmic scaling was used to make differences across wide range of orbital periods easier to examine.

Key Findings:

* Transit records had a median orbital period of approximately 8.60 days.
* Radial Velocity records had a median orbital period of approximately 326.03 days.
* Radial Velocity also exhibited a wider central 50% spread than Transit.
* Microlensing and Imaging had considerably smaller samples with available orbital-periods measurements, requiring caution when interpreting their distributions.

The differences suggest that the orbital period distributions represented in the catalogue vary across discovery methods.
These patterns may reflect differences in detection sensitivity and observational constraints.

![orbital periods distributions](images/orbital_period_distributions.png)


Research Question 4: How do planetary mass distributions vary across discovery methods?

Approach:

Planetary masses were converted from Earth masses to Jupiter masses using approximately 317.8 Earth masses per Jupiter Mass. This is because a lot of the masses were too big as compared to the mass of the Earth therefore converting them to Jupiter masses made them easier to work with.
Medians and mass-range percentages were compared across discovery methods. 
Mass availability was also examined to establish how much of each method's records could be included in the analysis.

Key Findings:

* Transit had a median measured planetary mass of approximately 0.455 Jupiter masses.
* Radial Velocity had a median measured mass of approximately 1.08 Jupiter masses.
* Approximately 70.43% of Transit records with available mass measurements were below 1 Jupiter mass.
* Only about 25% of Transit records had available mass measurements, compared with 100% of the Radial velocity method
  having mass measurements.

These percentages describe records with available mass measurements, not the complete population of planets discovered through each methods. Differences in measurement availability may influence the observed distributions.

![planet mass-range distribution](images/mass-range_distribution.png)


Research Question 5: Is host star brightness or distance associated with discovery methods?

Approach:

Host star apparent magnitudes and distances were compared across discovery methods using medians, interquartile ranges and distributions plots.
Distance was measured in parsecs. Apparent magnitude was interpreted with lower values indicating brighter apparent sources.

Key Findings:

* Radial Velocity had a median host star distance of approximately 42.50 parsecs.
* Transit had a median distance of approximately 573.61 parsecs.
* Microlensing had the greatest median distance among methods with available distance measurements, at approximately 5,870 parsecs.
* Radial Velocity had a lower median apparent magnitude of approximately 7.77, while Transit had a median of approximately 13.96.

The catalogue therefore represents Radial Velocity discoveries as generally closer and brighter, while Transit discoveries are represented at greater distances and fainter apparent magnitudes.
These patterns however, should not be treated as definitive limits on the capabilities of individual discovery methods. Apparent brightness also depends on intrinsic stellar luminosity and distance.

![host star brightness distribution](images/brightness_distribution.png)

![distance from the sun distribution](images/distance_distribution.png)


            TOOLS AND METHODS:

* Python - Data Analysis and processing
* Pandas - Data manipulation and Statistical summaries
* SQLite - Structured querying and aggregation
* SQL - filtering, grouping, counting and summarizing records
* Matplotlib - Data visualization
* Seaborn - statistical visualizations
* Jupyter Notebook - Analysis workflow and documentation

Analytical techniques included:
* Descriptive statistics
* Frequency distributions and percentage comparisons
* Grouped aggregations
* Cumulative percentage analysis
* Medians and interquartile ranges
* Boxplots, heatmaps and line charts
* Logarithmic scaling for highly skewed distributions

              LIMITATIONS OF THE ANALYSIS:
  
Several limitations should be considered when interpreting the findings:

* Catalogue representation - the analysis examines records in a particular NASA Exoplanet Archive snapshot, not every exoplanet discovery made worldwide.
* Discovery year interpretation - recorded discovery years may reflect confirmation or publication rather than the original observation made.
* Missing measurements - variables such as mass and orbital periods have different levels of availability across discovery methods. Missingness may introduce selection bias.
* Unequal sample sizes - some discovery methods have substantially fewer records than others, making their statistical summaries less stable.
* Observation selection effects - Detection methods have different observational sensitivities and constraints. The catalogue alone cannot establish the intrinsic detection capabilities of each method.
* Repeated host stars - multiple planets may belong to the same host system. Analyses based on planet records should not automatically be interpreted as analysis of unique stars.
* Apparent magnitude - apparent brightness depends on both stellar luminosity and distance, so it cannot independently establish intrinsic stellar brightness.
* Facility attribution - some discoveries are attributed to combined categories such as multiple observatories , rather than a single facility.

              CONCLUSION:
This analysis identifies differences in how exoplanet discoveries are represented across discovery methods, facilities, orbital periods, planetary masses and host star properties.
The result highlights the increasing representation of Transit discoveries over time, the concentration of catalogue records among a small number of facilities and differences in the observed distributions of planetary and stellar characteristics. 
However these findings should be interpreted in the context of catalogue coverage, measurement availability and observational selection effects.
The project demonstrates  how SQL-based data extraction and python based statistical analysis can be combined to investigate patterns and limitations in an astronomical dataset.








  
