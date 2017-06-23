Please read each step carefully :).

1) Select hpsm web service Connector.
2) Configure Connector with wsdl path hpsm server port etc. (This part should be easy.)
3) Once you configure the connector. Select Scenario Menu option and uncheck Work Offline. This usually will be ticked as you don't get 
errors when you try to modify something.
4) Click Configure and Click on Test Connection.
10% work completed ;)
5) Now You have to create consumed document and a produced document.
Consumed Document
----------------
This is where you have to Select all the fields which you're trying to use in scenario and query field aswell. You might get confused with Query in Model and Query in Keys. Use query in keys. Here is the place where you define the query. Setup
a Query and Provide fields which you want to retrieve and then you're done with the Consumed Document.
Produced Document
----------------
This is the response which you get for the request you've sent via Consumed Document. This a tricky one, So be careful in setting it right. Select the fields within the response schema what all you're going to use. Here in the right you need to select *Produce this document on Consuming drop down*. In dropdown select the consumed connector. Click Enable auto consume.
6) Now you're almost done with the connector. 

Whe you click on producenow. You might get error, you will also see the response from hpsm webservice aswell. So your first part is done.
6) Select another connector where you need to send the data.
7) Map all the fields from response to the destination connector fields.
8) Run It. Data should flow. Hurray, You're done with your first simple scenario :+1: 

