# Account Creation

Create an account on [QDOS Console](http://qdos.systematictesting.com/#/) via registering yourself on website.

1. Open the URL : http://qdos.systematictesting.com/#/
2. Click "Register" Button
3. Fill out all the mandatory params.
4. Click "Register" Button again.
5. Check for account confirmation email in your email box and click confirm the account.
6. Once confirmed, you can login with registered credentials in QDOS Console.

# Create a Site

In order to perform automation testing, you must create a "Site" in QDOS Console, which will contain all of your test suites tracked in version format.
So, to create a "Site" in QDOS Console, follow below steps:

1. Login to [QDOS Console](http://qdos.systematictesting.com/#/) with your registered console.
2. Click on the "Sites" Menu item from Side Bar.
3. Click "Add Site" button from Site Top menu bar.
4. Fill out mandatory parameters as shown below:

    * Site Name : This field should contain your site name which will be referred in future to run test automation against this site name.
    * Description : Small Description of website like "Production Site" or "Staging Site" etc.
    * Share Status : 

        * Public : If public option is selected, then your created site and its test suites will be visible to all members who are registered to QDOS Console. So, please be careful before making your site public.
        * Company : If company option is selected, then your created site and its test suites will only be visible to you and the members who share the same company name as of yours in your account creation process.
        * Private : If private option is selected, then your created site and its test suites will only be visible to you.
5. Submit the form to create a site.

# Add Version of "Test Catalog"

Version of Test Catalog in a site is represented with a character prefix "C" followed by a number. A version of "Test Catalog" can contain multiple number of test suites which intern can have multiple number of test cases which will be executed by the framework.
Below are the steps to "Add Version" of Test Catalog in a Site:

1. Click "Sites" menu item in Side Bar.
2. If your site status is set to "Company" or "Public" then your created site should be visible to you. If your site status is set to "Private" then your created site will be visible if you select - "My Sites" menu option from Site Top Menu Bar.
3. Once your site is visible to you, click the button "Add Version" to add Test Catalog inside your created site.
4. Now, click "Upload Suites from Local Drive" to upload a Test Suite in your Test Catalog. Test Suites which can be uploaded from here are an Excel Sheet and Sample Test Suite Excel Sheet can be downloaded by clicking the link "Sample TestSuite" from Top Menu Bar of QDOS Console.
5. Upload the "SampleTestSuite.xlsx" file and click "Upload" button.
6. Once uploaded successfully without any errors, then close the light box.
7. You will notice now, that your uploaded Test Suite is visible and you will receive option to "Commit" the Test Catalog Version.
8. If you finished uploading your Test Suites then click the "Commit Version" button and it will commit your test catalog version and will update the version number in Database.
9. In order to verify, that you have successfully created Test Catalog in your site, click the "Site" menu item from Side Bar menu and you will notice that your site will have version allocated to it. By clicking on version you can see the details of Test Catalog and its test suites including all of the test cases inside it.

