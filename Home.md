Welcome to the hw2_chicago_data_challenge wiki!
Project Name: Life expectancy and Health clinic in the area
Language used: java

Github repository URL: https://github.com/rseth157/hw2_chicago_data_challenge

Folder Structure: hw2_chicago_data_challenge/tree/master/HW2/src
"ChicagoData" folder has all the code files
url:https:https://github.com/rseth157/hw2_chicago_data_challenge/tree/master/HW2/src/ChicagoData

"test folder" has junit test classes and csv files used in tests
url: https://github.com/rseth157/hw2_chicago_data_challenge/tree/master/HW2/src/test

Two csv files namely:
Public_Health_Services-_Chicago_Primary_Care_Community_Health_Centers.csv
Public_Health_Statistics-_Life_Expectancy_By_Community_Area.csv

README.md- describes Homework2 at a high level

LifeExpectancy.java - bean class to store the LifeExpectancy data
HealthClinic.java - bean class to store the Health clinic data
FileCSVReader.java - Class include methods to parse CSV file
MainClass.java - include methods to calculate pearson correlation coefficient and main method for console output

Data sets involved:
The data sets were taken from 'City of Chicago Data Portal at https://data.cityofchicago.org/'
Public Health Statistics - Primary health care clinics in Chicago area
https://data.cityofchicago.org/Health-Human-Services/Public-Health-Services-Chicago-Primary-Care-Commun/cjg8-dbka
Public Health Statistics - Life Expectancy in Chicago by community
https://data.cityofchicago.org/Health-Human-Services/Public-Health-Statistics-Life-Expectancy-By-Commun/qjr3-bm53

Problem Statement:
Does number of clinics in the area affects the Life expectancy.

Solution- 
1. Parse the Health clinic file and stored in a list of HealthClinic object.
2. Parse the Life Expectancy file and stored in a list of LifeExpectancy object
3. count the number of clinics in the community from list of HealthClinics and stored it in list of LifeExpectancy
4. Calculate the relation between number of clinic and Life expectancy in various area for year 1990, 2000, 2010

Output:
You can see three outputs, 1: the data of HealthClinic, 2: data of LifeExpectancy, 3: Pearson coefficient

Result for analysis:
The value of pearson correlation coefficient is negative for all 3 years, though the value is more near to 0 thus we can conclude either there is no relationship or as the number of clinic in the area increases the life expectancy decreases (which is weird).

There are 12 unit test cases for the above methods which runs in less than 30 ms.
public void printTest()<br>
public void getCorrelationTest()<br>
public void getCoefficientTest() 
public void readClinicCsvFileEmptyTest()
public void readLifeCsvFileEmptyTest() 
public void readClinicCsvFileTest()
public void readLifeCsvFileTest()
public void readClinicCsvFileDataTest()
public void readLifeCsvFileDataTest()
public void readLifeCsvFileClinicTest()
public void lifeDataToStringTest()
public void clinicDataToStringTest()
Test suit is also included