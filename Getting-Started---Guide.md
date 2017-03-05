### Steps

To quickly start using QDOS framework or to see it working, follow the below steps :

1. Create your account with QDOS Console.
2. Add Site - after login in QDOS Console.
3. Add Version of Test Catalog and Test Suites in it.
4. Install latest JAVA 1.8 in your local machine.
5. Get QDOS.jar file.
6. Execute Version of Test Catalog via QDOS.jar
7. Verify Test Execution Report in QDOS Console.

Done. 


### 1. Create your account with QDOS Console

Create an account on [QDOS Console](http://qdos.systematictesting.com/#/) via registering yourself on website.

1. Open the URL : http://qdos.systematictesting.com/#/
2. Click "Register" Button
3. Fill out all the mandatory params.
4. Click "Register" Button again.
5. Check for account confirmation email in your email box and click confirm the account.
6. Once confirmed, you can login with registered credentials in QDOS Console.

### 2. Add Site - after login in QDOS Console.

In order to perform automation testing, you must create a "Site" in QDOS Console, which will contain all of your "Test Catalogs" tracked in version format.
So, to create a "Site" in QDOS Console, follow below steps:

1. Login to [QDOS Console](http://qdos.systematictesting.com/#/) with your registered console.
2. Click on the "Sites" Menu item from Side Bar.
3. Click "Add Site" button from Site - Top menu bar.
4. Fill out mandatory parameters as shown below:

    * Site Name : This field should contain your site name which will be referred in future to run test automation against this site name. Example : www.sharadtech.com
    * Description : Small Description of website like "Production Site" or "Staging Site" etc.
    * Share Status : 

        * Public : If public option is selected, then your created site and its test suites will be visible to everyone who are registered to QDOS Console (irrespective to your company). So, please be careful before making your site public. **It is recommended to NOT TO USE THIS STATUS**.
        * Company : If company option is selected, then your created site and its test suites will only be visible to you and the members who share the same company name as of yours in your account creation process.
        * Private : If private option is selected, then your created site and its test suites will only be visible to you.
5. Submit the form to create a site.

### 3. Add Version of Test Catalog and Test Suites in it.

Version of Test Catalog in a site is represented with a character prefix "C" followed by a number like C1, C2 etc. A version of "Test Catalog" can contain multiple number of test suites which intern can have multiple number of test cases which will be executed by the QDOS Framework.

Below are the steps to "Add Version" of "Test Catalog" in a Site:

1. Click "Sites" menu item in Side Bar.
2. If your site status is set to "Company" or "Public" then your created site should be visible to you. If your site status is set to "Private" then your created site will be visible if you select - "My Sites" menu option from Site - Top Menu Bar.
3. Once your Site is visible to you, click the button "Add Version" to add Test Catalog inside your created site.
4. Now, click "Upload Suites from Local Drive" to upload a Test Suite in your Test Catalog from your local machine. Test Suites uploaded from here must be in an Excel Sheet format. For example : "Sample Test Suite" Excel Sheet can be downloaded by clicking the link "Sample TestSuite" from Top Menu Bar of QDOS Console.
5. Upload the "SampleTestSuite.xlsx" file and click "Upload" button.
6. Once uploaded successfully without any errors, then close the light box.
7. You will notice now, that your uploaded Test Suite is visible and you will receive option to "Commit" the "Test Catalog" Version.
8. If you finished uploading your "Test Suites" then click the "Commit Version" button and it will commit your test catalog version and will update the version number in your site like "C1".
9. In order to verify, that you have successfully created "Test Catalog" in your site, click the "Site" menu item from Side Bar menu and you will notice that your site will have version allocated to it like "C1". By clicking on version you can see the details of Test Catalog and its test suites including all of the test cases inside it.

### 4. Install latest JAVA 1.8 in your local machine.

To install Java 8 runtime environment or Java 8 SDK in your local system, follow the standard steps listed on Oracle Website.

### 5. Get QDOS.jar file.

There are two ways to get the QDOS.jar file which will ultimately execute test cases defined in the "Test Catalog" Version of Site.

1. Download the QDOS.jar file from the QDOS Console from Top Menu Bar which has menu item "Download QDOS".
2. Checkout the source code from this github repository and follow below steps:

    * Install Java 8 SDK in your local system.
    * Install Maven 3.x in your local system.
    * Checkout codebase from [Github Repository](https://github.com/SystematicTesting/QDOS)
    * Open terminal or command prompt.
    * Go to project directory which contains pom.xml file and fire command "mvn clean install".
    * Once build is success, simply go to the target directory of QDOS client like "/st-qdos-client/target", you will notice jar file with dependencies has been created for you. For example : st-qdos-client-<version>-jar-with-dependencies.jar
    * Run command "java -jar st-qdos-client-<version>-jar-with-dependencies.jar" in your terminal or command prompt, QDOS will start working.

### 6. Execute Version of Test Catalog via QDOS.jar

To see test automation in action like executing test cases from "Test Catalog" version of a "Site" follow below mentioned steps:

    a. Open terminal or command prompt on your local system.
    b. Go to folder where QDOS.jar file has been stored.
    c. Run QDOS.jar file with command "java -jar QDOS.jar". **Please remember - filename of jar file and its local path must not contain any special characters including space**.
    d. After running QDOS.jar file on terminal, system will open a window which will ask for a form to be filled.
    e. Fill the form fields as described below : 

        i. **Email** : Email address used to register your account on [QDOS Console](http://qdos.systematictesting.com/#/).
        ii. **API Key** : API Key of the account can be fetched from QDOS Console. Simple login in QDOS Console and go to your account "Settings" menu, you will notice a sub-menu item called as "API Key". Copy the API Key from there and paste it in QDOS.jar form.
        iii. 

### 7. Verify Test Execution Report in QDOS Console.

Some Steps.

