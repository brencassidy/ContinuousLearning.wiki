### Microsoft Azure Overview
* What is a cloud?  
         - IaaS using their Infrastructure, using their VMs and applying your own patches and OS but using their hardware.
         - PaaS using their Platform where you do not need to manage the OS patches manually but you are using their platform to quickly deploy your own applications.

* Why use cloud computing?
          - Reducing the time and cost to build the infrastructure to provision your application
          - Increased flexibility in scale and deployment.
          - Lower overall cost up front
          - With some pre-existing software to leverage new solutions can become available to you.

### Microsoft Azure - Compute
* Resources you need to run your code: CPU, Memory, Disk Space are resources you can utilize.

* Options: IaaS provides Containers and VMs and the PaaS offering gives Web Apps and Cloud Services.
1. Virtual Machines: Operating system of choice (Linux, Windows), prebuilt images, varying sizes for different loads (High CPU, Low CPU, High Storage).  Customer gets to apply patching and OS upgrades.
2. Containers: They are more lightweight, do not contain most extra OS components like registries, file systems.  They allow you to chain many different containers onto one another. I.E Linux container base, Ruby code deployed on top, and application on another higher container. This has Docker client support on Windows.
3. Cloud Services: Define Web/Worker Roles and package all the application code.  Customers can define number of instances of this that are deployed.  This is managed through Azure Service Fabric.
4. Web Apps: For your Web Application code deployed it is hosted through IIS. Web Apps provide source control so customers can use Git, VS Online, etc. Auto deploy the Test or Prod on merges.

* Azure App Services: Web Apps, API Apps, Mobile Apps, Logic Apps

### Microsoft Azure - Data Storage
* Data: Data is expanding rapidly, there are many ways to capture, various types and use.  Storage needs to be done at a global scale now.
* Types of Data Store: Relational [SQL DB], Key/Value [store objects not strings], Blob [files, images], Documents [NoSQL - JSON], Graph [Nodes - People in a network related to eachother, locations], Column.
* Microsoft Azure Paas Data Storage Available: AzureSQL, MySQL, Storage Tables, Redis, Storage Blobs, File Services, documentdb, RavenHQ, Mongo
* Microsoft Azure IaaS Data Storage Available: Relational [SQL Server, Oracle DB, Postgre], Key/Value [Redis, Riak, Memcached], Graph [Neo4j, Dex, OrientDB], Document [MongoB, CouchDB], Column [Cassandra, HBase].
* Data Lakes: Massively scalable storage, store data in their native formats, and provide extremely high throughput.

### Microsoft Azure - Messaging
* Messaging may relate to: Inter-system (back-end to front-end, user notifications, IoT)
* Azure Service bus provides many of these services: Relay, Brokered Messaging, Notification Hubs, Event Hubs
* Service Bus Relay - To help connect two services that may be hidden behind firewalls, rather then set up a VPN they can share a node over a complicated real time network.
* Service Bus Queues - Since not all systems might not be real time we may want to use the Queue. Applications can post messages into the queue and when customer nodes connect to the queue the message is then relayed down to them.
* Service Bus Topics - A queue but where multiple subscriptions can connect to the queue and listen to filtered data where they may hear the same message or individual messages.
* Notification Hubs - Allows for highly scaleable push notifications.  The client application registers on a notification hub and the subscribers then again subscribe.  The hub deals with how to push to whichever device you would like (iOS, Android, Windows).
* Event Hub - The hub receives large amounts of messages from devices and will slowly allow you to pull the data from the event hub. This helps you to ingest a large amount of data from messaging and begin data processing on it.

### Microsoft Azure - Data Processing
* What is data processing?  
    Analytics processing to find patterns
    Descision making based off the data
    Prediction, whether to act in the future based off a trend
    Moving and transforming, simply to allow for easier processing.
* Azure SQL Data Warehouse: Leveraging Azure Storage and Compute to unify with a SQL Server. Contains scaling needed in the cloud.
* HDInsight: Hadoop services running in Azure that integrates with Excel, and coordinate on-premise clusters.
* Azure Data Lake Analytics: Take information from ADL to be processed via USQL which can be created through Visual Studio.
* Azure Stream Analytics: Real-time data analytics for data coming from messaging notifications and IoT applications.

### Microsoft Azure - Networking 
* Networking the Azure Resources together: Assume you want to connect your VMs inside a DC, or connect to your local on prem DC.  
* Virtual Network: You manage it all, the subnets, IP routing.  Allows you to control the AD or DNS you want to connect your machines.
* Hybrid Network Solutions: Site to site or Point to site VPN. Or Express Route connection.

### Microsoft Azure - Services
### Microsoft Azure - Active Directory
### Microsoft Azure - Management