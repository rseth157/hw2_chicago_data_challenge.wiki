Welcome to the hw2_chicago_data_challenge wiki!<br>
Project Name: Life expectancy and Health clinic in the area<br>
Language used: java<br>

Github repository URL: https://github.com/rseth157/hw2_chicago_data_challenge<br>

Folder Structure: hw2_chicago_data_challenge/tree/master/HW2/src<br>
"ChicagoData" folder has all the code files<br>
url:https:https://github.com/rseth157/hw2_chicago_data_challenge/tree/master/HW2/src/ChicagoData<br>

"test folder" has junit test classes and csv files used in tests<br>
url: https://github.com/rseth157/hw2_chicago_data_challenge/tree/master/HW2/src/test<br>

Two csv files namely:<br>
Public_Health_Services-_Chicago_Primary_Care_Community_Health_Centers.csv<br>
Public_Health_Statistics-_Life_Expectancy_By_Community_Area.csv<br>

README.md- describes Homework2 at a high level<br>

LifeExpectancy.java - bean class to store the LifeExpectancy data<br>
HealthClinic.java - bean class to store the Health clinic data<br>
FileCSVReader.java - Class include methods to parse CSV file<br>
MainClass.java - include methods to calculate pearson correlation coefficient and main method for console output <br>

Data sets involved:<br>
The data sets were taken from 'City of Chicago Data Portal at https://data.cityofchicago.org/'
Public Health Statistics - Primary health care clinics in Chicago area<br>
https://data.cityofchicago.org/Health-Human-Services/Public-Health-Services-Chicago-Primary-Care-Commun/cjg8-dbka <br>
Public Health Statistics - Life Expectancy in Chicago by community<br>
https://data.cityofchicago.org/Health-Human-Services/Public-Health-Statistics-Life-Expectancy-By-Commun/qjr3-bm53 <br>

Problem Statement:<br>
The pattern of clinic distribution: If the number of clinics are distributed evenly among the community<br>
Does number of clinics in the area affects the Life expectancy.<br>

Solution:<br>
1. Parse the Health clinic file and stored in a list of HealthClinic object.<br>
2. Parse the Life Expectancy file and stored in a list of LifeExpectancy object.<br>
3. count the number of clinics in the community from list of HealthClinics and stored it in list of LifeExpectancy.<br>
4. Calculate the relation between number of clinic and Life expectancy in various area for year 1990, 2000, 2010.<br>

Output:<br>
You can see three outputs, 1: the data of HealthClinic, 2: data of LifeExpectancy, 3: Pearson coefficient

Result for analysis:<br>
1 - The clinics are overly dispersed across the communities with variance mean ratio > 1
2 - The value of pearson correlation coefficient is negative for all 3 years, though the value is more near to 0 thus we can conclude either there is no relationship or as the number of clinic in the area increases the life expectancy decreases (which is weird).

There are 12 unit test cases for the above methods which runs in less than 30 ms.
public void printTest()<br>
public void getCorrelationTest()<br>
public void getCoefficientTest()<br>
public void readClinicCsvFileEmptyTest() <br>
public void readLifeCsvFileEmptyTest() <br>
public void readClinicCsvFileTest() <br> 
public void readLifeCsvFileTest()<br>
public void readClinicCsvFileDataTest() <br>
public void readLifeCsvFileDataTest()<br>
public void readLifeCsvFileClinicTest()<br>
public void lifeDataToStringTest()<br>
public void clinicDataToStringTest()<br>
public void getVMRTest()<br>
Test suit is also included