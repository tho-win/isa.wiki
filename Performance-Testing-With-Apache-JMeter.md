# Setting up Apache JMeter 
Setting up JMeter is really easy. 

1. Just go to the [Apache JMeter](https://jmeter.apache.org/download_jmeter.cgi) website and download the most up to date binary. 
2. Extract your .zip or .tar into the location you want to go into
3. Go into the ~/Apache-JMeter/bin and open up the executable 

# Using Apache JMeter 
There is a couple important concepts for JMeter.

1. Thread Group
2. Samplers
3. Listeners 
4. Configuration 

## Thread Group

Thread group allows you to set the number of threads for each group. This allows you to send
1. A Certain Number of Threads 
2. A Request Period 
3. And a Loop Count
For the requests that you will be making.  

## Samplers 

Samplers let you make certain types of requests with the Thread Group that they are under. Examples of requests include FTP, JDBC (Samples the Database), HTTP, BSF, Access Log (Read Access Logs and create HTTP Requests), and SMTP (Used to send email messages) Requests. 

## Listeners 

Listeners allow you to view your data. You need Listeners to be able to see the results of your samplers test. The ways that you can see your data is in a graph, table, tree, or log. 

## Configuration 

The Configuration element sets up default variables to be used later. If you want to allow the script to login, you could create a login config file which allows you to sign in with the login config element. There are also other configurations like HTTP Requests and FTP Request Defaults. 

# How We Tested 

In order to test, we set up a users thread group and began playing around with HTTP Requests on our Home and Login Pages. We originally set the number of Threads to 10, the Ramp Up Period to 1 second, and the Number of Loops to 5. 

![Test Plan For Our JMeter Tests](https://github.com/eriktoor/images/blob/master/isa/testPlan.JPG)

After setting this up we observed the requests on the Table Listener and saw that our first requests were successful. 

![Preliminary Results](https://github.com/eriktoor/images/blob/master/isa/HTTPResultTable.JPG)

To get more insight we observed the graph function to understand the speed at which these requests were changing at over time and as we looped in more requests. 


