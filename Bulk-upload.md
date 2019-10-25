# Bulk Upload View
***
<img width="1133" alt="Screenshot 2019-10-25 at 5 34 39 PM" src="https://user-images.githubusercontent.com/42637261/67569922-c91a5780-f74d-11e9-9f76-ec38cf95d8e9.png">

1.	Using Firefox or Chrome browser navigate to https://mockiatoUrl/
2.	Enter credentials to login to the application.
3.	Select the Bulk Upload button on the home page.
4.	Select the radio button that matches the service type you are going to upload.
5.	Select the group you wish to upload your file to from the Group dropdown menu.
6.	Enter the name you would like to use for this service in the Name field.  Actual name of the service being virtualized and version number are recommended.
7.	If you are creating a SOAP or REST service, enter the base path in the base path field.
8.	Click the Upload File button and select the appropriate file from your computer.
 	*  File must be a zip file containing a request and a response file for each test case.
 	* Request and response files can end in .txt, .json, or .xml file extensions but they must match.
 	* Request files MUST end using –req preceeding the file extension or Mockiato will ignore them.
 	* Response files MUST end using –rsp preceeding the file extension or Mockiato will ignore them.
 	* Request and response pairs MUST have the same name prior to the –req or –rsp designation to be associated with one another.
 	* If you are adding several test cases for a service you can use the same name and increment them numerically.

 	  	 	Ex.  soapServiceV3-01-req.xml<br>
      	 	soapServiceV3-01-rsp.xml<br>
      	 	soapServiceV3-02-req.xml<br>
      	 	soapServiceV3-02-rsp.xml<br>
 	
 	* Select the Publish button.
 	* You can locate your service by going to Browse->Services in the tool bar.

<br><br><br>
<u>[Back](https://github.com/Optum/mockiato/wiki/Live-Invocation)</u>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<u>[Next](https://github.com/Optum/mockiato/wiki/OPEN-API)</u>