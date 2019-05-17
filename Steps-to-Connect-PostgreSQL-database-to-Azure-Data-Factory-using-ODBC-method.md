(Unable to view images? visit my blog for images - https://azuretechhelp.blogspot.com/2019/05/steps-to-connect-postgresql-to-azure.html)

**Steps  to connect to PostgreSQL database using Azure Data Factory as a Linked Service?**
I was banging my head to fix this issue and had no proper documentation that could help me. It was throwing the same SSL error again and again when I used source as PostgreSQL option on Data factory. Below is the error for your reference.
>> ERROR [28000] [DataDirect][ODBC PostgreSQL Wire Protocol driver]Cannot load trust store >>


However, I found an alternative solution to connect to PostgreSQL using Azure Data factory as Linked service using ODBC method. This is for both Source and Sink. You will need couple of other applications apart from Data factory to perform this activity.

Pre-requisites:
1.	ODBC Drivers for PostgreSQL on your machine (Machine could be the VM or on-prem server which is up and running all the time)
2.	Self-Hosted Runtime integrator ( Download it from Microsoft website using this link https://www.microsoft.com/en-us/download/details.aspx?id=39717 )
3.	Azure Data Factory 
4.	Whitelist your IPs of your VM location on PostgreSQL server
Step 1:
Download and Install ODBC drivers to your machine 
https://www.postgresql.org/ftp/odbc/versions/msi/
Scroll down for the latest versions


 ![](https://4.bp.blogspot.com/-j84Yqe-wZ1o/XN8nKjJyUTI/AAAAAAAA_aY/nWceCd4UUSIhCk2tfXQvP_1XxJsmFHXiACEwYBhgL/s640/1.png)




![](https://4.bp.blogspot.com/-ykZQHB2KWi0/XN8nKuFEVDI/AAAAAAAA_aY/h5nYJOrKt34e6bw98DBWoasOODb6jhIiQCEwYBhgL/s320/2.png)

Install drivers. It might ask for a restart to use the drivers.


 
Go to start menu and find ODBC drivers 
 
![](https://1.bp.blogspot.com/-oygeciGSma4/XN8nKs6yGvI/AAAAAAAA_aU/C-IYWiulUDAxdQE1YmmhbG7MJvZC7bm2gCEwYBhgL/s320/3.png)

Click on Add button and new window will ask for create a data source. Select any PostgreSQL and click finish.

![](https://2.bp.blogspot.com/-uvt3rZwE_Gk/XN8nTrEDGeI/AAAAAAAA_ac/gfGpbKSaQ0sxF0N5kfN3jm4nb4D4ngQPACEwYBhgL/s320/4.png)
 
It opens a new window to create a driver setup for PostgreSQL. Select the appropriate SSL certificate mode.

 ![](https://4.bp.blogspot.com/--o_ndKQiO7w/XN8nT7kMv9I/AAAAAAAA_ag/DbAO3wFw1nsYMHJooky3fa4CSVZ2hNSkgCEwYBhgL/s320/5.png)

**Save  the Data source  name from above. You  will be using in the Final Step as a DSN.**
 
![](https://1.bp.blogspot.com/-kTxxFi1DXU4/XN8nUDvSn4I/AAAAAAAA_ac/_D1iPrxAoosM0Ailbxc-by2i2dguZoBCACEwYBhgL/s320/6.png)

Step 2:
Install self-hosted Integration run-time. Follow the instructions from Microsoft website.
https://www.microsoft.com/en-us/download/details.aspx?id=39717
Once you open it you will see the below window to configure Azure Data Factory with runtime integrator

 ![](https://3.bp.blogspot.com/-q41HngDGTGM/XN8nUsM4EYI/AAAAAAAA_ag/dY3bmogrzZQh_4w9EpskaL6VRg-IeicEgCEwYBhgL/s640/7.png)

Step 3: Get the Azure Authentication Key from Data Factory
Go to connections Tab in the bottom of Author page and click Create New connections in Integration Runtimes tab as shown below
 
![](https://1.bp.blogspot.com/-XumuOFXAFhE/XN8nU0NESWI/AAAAAAAA_ag/FVdeJJ2JA1Qp7EVBc_GgrnvdDepGlfyMQCEwYBhgL/s640/8.png)


Then,Select Perform data movement option

 ![](https://4.bp.blogspot.com/-9BvxHMYjN7E/XN8nVfpVYwI/AAAAAAAA_ak/xX4Wms8n-PMxZ4eeuAhXYe-YWw5PhTK2wCEwYBhgL/s320/9.png)

Next, Select Self-Hosted 
 
![](https://3.bp.blogspot.com/-07SgAyCWEaY/XN8nQCTdEMI/AAAAAAAA_aU/g1fiHLTynlQ0JDtY45uKme6sEJgBQ5BmQCEwYBhgL/s320/10.png)

Now, Name it . Make sure you name it right because you cannot edit it later and it should be unique in each data factory
 
![](https://4.bp.blogspot.com/-bebD7RST2KE/XN8nQE4Zc7I/AAAAAAAA_ac/UBBbzNolO_QEefuK-TQnG0j4d6DIBM19wCEwYBhgL/s400/11.png)
Copy any of these Keys 
 
![](https://1.bp.blogspot.com/-iNiGlhai2qA/XN8nQAWSDxI/AAAAAAAA_aY/WwbxWniIA7o1h6OOOxe4amTdoD_-S7zPQCEwYBhgL/s400/12.png)

Paste them in the Register gateway window from **step-2**. You will see the successful connection window as below
 
![](https://3.bp.blogspot.com/-eWry_JXu13M/XN8nQ3-nGHI/AAAAAAAA_ac/WIHWXU-oNWontUJr-uXg1k7JHmOLjKAEwCEwYBhgL/s640/13.png)

You can gohead and test the connection using Diagnosis tab. Use the same details that you have used in step1 to create the ODBC drivers
![](https://4.bp.blogspot.com/-hf4gO8ULsTA/XN8nRf6UMgI/AAAAAAAA_aY/gl8rdTd_ev8mfndHi-uunKa7oVCYO-TzQCEwYBhgL/s640/14.png)
 
You are 70% done with the set-up now.


Step 4:
Its time to create the new Linked service. Go to Azure Data Factory >> Author >> Connections >> Create New connection on Linked services tab as below

![](https://3.bp.blogspot.com/-LCsLIhpJyPM/XN8nRn3VX0I/AAAAAAAA_ac/OzAEah-IxL4Q8_3o-8Ac0a8OITo5Rm8swCEwYBhgL/s640/15.png)
 
New side menu pops up to select the linked service. Search for ODBC. I know you want to search for PostgreSQL as I did but microsoft is some issue with it. If you have connected using postgresql then you are lucky. I was unable to do it even after 1000 trys.
 ![](https://4.bp.blogspot.com/-obfEPncVizs/XN8nSLzF_MI/AAAAAAAA_ak/U9Wgfdu6drgI7Pwk4duI4ffuCKjz1rc7QCEwYBhgL/s320/16.png)


![](https://4.bp.blogspot.com/-MTENZPup90Y/XN8nS3BvHaI/AAAAAAAA_ag/CsjPO89aLe4pYtIDtXVplAvMPkS7zhdLQCEwYBhgL/s320/17.png)



Final Step:
For ODBC connectors JSON format syntax you can refer to this link
 https://docs.microsoft.com/en-us/azure/data-factory/connector-odbc
Now, Enter the credentials that you have used in step1 to create the ODBC drivers.
 

![](https://2.bp.blogspot.com/-T5PqwsfREls/XN8nTbk1RPI/AAAAAAAA_ac/VpcMzuprqkwD9a-oaOCVzjzVLqMfHuB4wCEwYBhgL/s640/18.png)


Click test connection, You are all set.  Go and create your pipelines now 😊

  ![](https://2.bp.blogspot.com/-KKrtH5RZYzU/XN8nTVmZbZI/AAAAAAAA_ac/JAmE4dMBq_AMZ3zUGBu_Q36WdJvvhcD4QCEwYBhgL/s640/19.png)

I hope you find this helpful. Thanks. Please leave your comments below.
