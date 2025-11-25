# Assignment 2

## Executive Summary (10%)

This comparison evaluates the tree major cloud service providers: Microsoft Azure, Amazon Web Services (AWS) and Google Cloud. These three providers give very similar services under different names with very minor changes in capabilities. In this comparison, we will take a look at different options for API gateways and what their pricing options look like, we will look at native GraphQL support and how / if they support adding third party GraphQL instances to the API, we will also look at WebSocket support for real-time communications and how well they work at large scales. We will also look at data streaming capabilities, we will look at stream ingestion, processing and analytics. 

Throughout this research I have found that Azure's services have better documentation, I found it easier to understand the features and limitations of their products when compared to Amazon's and Google's offerings. I also found that Google's offerings seemed less complete, there are aspects of the services that are severely limited, they require the developers to create and manage more parts of the software themselves. In the research, I found that AWS's documentation was a little bit more limited in terms of granularity, however their services seem very powerful and easy to use, just a bit harder to learn.

## Introduction (10%)

The purpose of this comparison is to compare the different real time capabilities of the tree biggest cloud service providers: Microsoft Azure, Amazon Web Services and Google cloud. The scope of the comparison is limited to RESTAPI Gateways and their pricing models, GraphQL support and third party implementation support, WebSocket support and scaling capabilities, data stream processing and ingestion and lastly the real-time data analytics platforms. 

AWS released their first cloud compute services in 2006, they were one of the first companies to offer these services, it only makes sense that they are one of the leaders in the industry (About AWS). Microsoft's Azure was first made available to the public in 2010, it was developed as a response the AWS's compute services, Microsoft is one of the biggest tech companies on the planet, they were able to leverage their extensive talent pool and brand recognition to create one of the most popular cloud platforms (History of Microsoft Azure 2022). Google released their competitor in 2011, it was also a response to Amazon's AWS, since then Google's cloud platform has become the third biggest platform, they were able to make it one of the biggest but it is still living out of the limelight when it comes to the scale of the other platforms.

## Service Comparison (60%)

Compare the three CSPs across these categories:

### RESTful API Services (15%)

    API Gateway services and management tools
    Pricing models

#### Azure

In terms of API management tools, Azure has the Azure API management tool. its a tool that can manage and consolidate different API endpoints into 1 access point. It has capabilities for verify user identity using certificates or access keys, it can secure the system by enforcing rate limits for DDoS protection, it can also even cache responses for better latency on repeat requests. (API Management: Microsoft Azure)

In terms of pricing for this tool, you need to pay for any time that the service is running, you also need to pay a little extra when you breach a certain threshold of requests. There are also different pricing tiers based on business needs. (API management pricing)

#### AWS

Amazon offers AWS API gateway to host and manage API endpoints. Its a tool that can support REST APIs and WebSocket communications. This tool allows you to set rules for throttling, allows the service to cache requests for lower latency on repeat requests. You can also limit access to the API using AWS's access control tools like IAM identity or with access tokens. (API management - amazon API gateway - AWS) (Amazon API gateway features | API management | Amazon Web Services)

In terms of pricing for this tool, you need to pay for when the API is in use with no minimum fees. The are paid and free tiers for this service, the free tier is available for 6 months and allows you 1 million requests and 750'000 communication minutes. (Amazon API gateway pricing)

#### Google Cloud

Google cloud has a few options for API gateway management, Apigee and API gateway, these two tools work similarly but are optimized for different purposes. (Choosing between Apigee, API gateway, and cloud endpoints | google cloud blog)

Apigee is able to work on-premises, on google cloud or even in multi cloud environments. This tool also has security capabilities like bot detection. This tool also enables developers to add third party APIs to their API, meaning there is no need to rebuild or rehost every API, they can just reuse the old deployment or even leverage APIs managed by other people. (Choosing between Apigee, API gateway, and cloud endpoints | google cloud blog)

For pricing, Apigee will charge based on different pricing tiers, each tier will allow for a higher number of requests, environments and API proxies. (Apigee pricing | google cloud)

API Gateway, works very similarly, the main difference is that it does not support adding third party APIs, multi cloud environments or on-premises connections. This tool is made to work with cloud native components hosted in Google Cloud. In terms of security, this tool allows user authentication and access key validation. (Choosing between Apigee, API gateway, and cloud endpoints | google cloud blog)

The pricing for API Gateway has no pricing tiers, you are charged based on the number of incoming requests with two million free requests per month, you are also charged based on the amount of data that leaved Google Cloud, the more data that exists Google Cloud the cheaper the data transfers get. (Pricing &nbsp;|&nbsp; API gateway &nbsp;|&nbsp; google cloud)

### GraphQL Services (15%)

    Native GraphQL support
    Third-party integration options

#### Azure

In Microsoft's Azure cloud platform, there are a few ways of implementing an API using GraphQL. The API management tool allows you to implement a GraphQL straight from the Azure portal. This allows the client to only fetch the data that they require, lowing the load on the server and client side by reducing the amount of over fetching required for each page. When you implement your graphQL API in Azure's API management tool, you can manage and edit the entire thing from a single place, secure and monitor the API with modern cloud tools and share it with the public. (Support for graphql apis - azure API management)

There are 2 ways of implementing a GraphQL API using Azure's API management tool. First you can build your own implementation, this lets you have full control of the API's development. The other option is to implement a pass through, this means that you can "point" to a GraphQL implementation that is hosted somewhere on a different endpoint. This last option means that you do not need to rebuild or rehost your API on Azure, if it already exists you can keep using it. (Support for graphql apis - azure API management)


#### AWS

AppSync is one of AWS's serverless options, it is designed for real time applications and GraphQL API implementations. Unlike most serverless platforms on the market, AppSync allows for caching, this means that we can greatly lower the latency for repeated requests and get a better real time implementation. AppSync also allows developers to use cloud based security and monitoring tools to minimize any issues with your systems. The downside of AppSync is that unlike Azure, there is no direct way to implement a pass through to a different GraphQL server, however you can simply use AppSync to call this external or 3rd party API and return the results to the client. The no pass through means that there may be a little bit more latency when doing complex requests.  (Serverless Graphql Apis - AWS appsync - AWS)

#### Google Cloud

Google Cloud has a few API management tools, but Apigee allows you to directly implement GraphQL. From this API tool, you can implement policies that will verify the integrity of the payloads with the GraphQL schema to ensure that every request conforms to the schema that you implemented. Google does say that doing so will increase latency and cost extra due to the added compute load, this is only recommended if you need it, theres no need to verify each request just for fun. Apigee has no direct pass through for 3rd party graphQL implementations the same way that Azure does, if you want to use another GraphQL API, you will need to fetch that data from your own GraphQL API, adding a little bit of latency to the application. (Using graphql &nbsp;|&nbsp; Apigee &nbsp;|&nbsp; google cloud documentation)

### WebSocket Services (10%)

    Real-time communication services
    Scalability features

#### Azure

Azure's App Service allows you to host any application that is accessed through the web, this means that if you wanted to, you could implemented a WebSocket application through these means. However, there are many issues with this implementation, you will need to setup and manage the WebSocket server yourself. Not only that, the service will be hard to scale, each app service runs on a specific SKU that will limit the amount of compute power the app can have. When you run out of compute power, you can scale the application horizontally but at that point you will need to make sure that each instance shares their data with one another. This approach is doable but requires a lot of work, there are better options out there.

Azure's PubSub service allows for WebSocket communications right out of the box, no complex data management implementation needed. This service works with the PubSub model, where clients can subscribe to a specific topic and publish messages to that topic. This allows you to easily manage what client gets what message.(Azure web pubsub) The pricing for this service increases based tiers that allow for more connections and messages, making scaling the application very easy and optimized for costs. Each "unit" or paid instance of this service has a maximum of 1000 active connections, but adding more instances is very easy, the data is shared automatically so there is no extra management needed. The separation of "units" is only done for pricing reasons, its not a hard limit that you need to work around. (Pricing - azure web pubsub: Microsoft Azure) 

#### AWS

In AWS, theres also a few different ways of running a websocket server, some ways are easier than others. 

Implementing WebSockets from the API Gateway WebSocket API allows for a more granular and custom implementation. The gateway will handle the live communications, but you need to manage the underlying logic to link individual sockets to individual users. When a user connects to our Gateway, we can trigger a Lambda function (a serverless compute service) to add the socket and link it to a user ID and add that to a database. When a user wants to send a message, another function will run to look in the database to find the WebSocket ID that matches the recipient. This implementation requires a lot of development, you essentially need to develop your own PubSub system yourself. (Awad, Implementing websockets on AWS | Medium 2025)

Earlier I mentioned that AppSync supports GraphQL out of the box, another cool feature of this service is that it allows for WebSocket communication. So, mixing GraphQL PubSub with the WebSocket communications, we can setup a very easy to manage and develop system for any real-time application. Unlike the gateway approach, we do not need to manage any of the underlying server logic. AppSync also does not have a maximum of active connections, the service will simply scale to meet the demands. This makes Appsync a very good option for developing real-time applications. (AWS AppSync pricing | managed graphql apis | amazon web services)

#### Google Cloud

Google Cloud's Cloud Run service also allows for WebSocket implementations out of the box. However this service has some limitations, it does not support any connection management system like PubSub, you need to develop that system yourself or implement a third party system like GraphQL. Also, Cloud Run has a strict limit of 1000 active connections at a time, this means that if you want each instance to have the same data, you will need to develop another system to share this data between instances. As an example, if you run a chatroom and multiple users are in the same chat but are connected to a different instance of Cloud Run, every message sent will only be sent to users connected to the same instance, the conversation will look different for each user unless we develop another system to fix this issues. (Using websockets &nbsp;|&nbsp; cloud run &nbsp;|&nbsp; google cloud documentation)

### Data Streaming Services (10%)

    Stream processing platforms
    Data ingestion capabilities

#### Azure

Azure has quite a few ways to ingest and process stream data, every option is designed and optimized for different purposes. 

Firstly, they offer IoT hub, a data ingest platform designed for receiving data from IoT devices. The service can authenticate each device so that we are sure there is no data pollution from attackers or non-authorized devices. It supports Bi-directional messaging, this means that not only do we receive data from the devices, but we can also send data back. We can use this to rotate access keys and tokens, change configurations on the device or even send firmware updates to the devices. IoT hub is a very powerful tool designed for ingesting stream data from IoT devices. (What is Azure Iot Hub? - azure iot hub) (Choose a stream processing technology - azure architecture center)

Azure also offers Event Hub, it can handle millions of events per second, making it the perfect tool for handling massive rivers of data with low latency for real time applications. This service can integrate seamlessly into other Azure services, you can do basic processing in Event Hub then send the data to other components like Azure Stream Analytics or just a simple blob storage or DB. Azure Event Hub is perfect for any application that receives massive amounts of data that needs to be processed with very low latency.(Vladutu, Azure event grid vs Azure Service bus vs event hubs — when to use each? | by Cosmin Vladutu | Medium 2025)

Azure Event Grid is a similar but slightly different product. It works as an event routing system, meaning that it will analyzes the data, determine where it needs to go and then route it to a different service. It works in the PubSub model, meaning that different clients can subscribe to topics and receive the live data from the service. This service does not have the same low latency and high throughput capabilities as Event Hub, instead it will route incoming data to other services and client devices. This tool is not as powerful but it has a different use case when compared to Event Hub. (Use cases for using Azure event grid - azure event grid) (Vladutu, Azure event grid vs Azure Service bus vs event hubs — when to use each? | by Cosmin Vladutu | Medium 2025)

#### AWS

Amazon offers AWS Kinesis as a platform for ingesting and processing data in real time. It is a serverless platform meaning that it has no server that runs all the time and needs to be managed, the compute only runs when there is data that needs to be processed or ingested. This service can handle from thousands of sources including: application logs, user action data, IoT device data, other AWS components and many more. Kinesis is also able to process data at incredible speeds, Amazon says that it can send data to other AWS components within 70 milliseconds after being ingested. Kinesis is a very powerful tool, it is perfect for any application that ingests data from many different sources and needs that data to be processed in real time. (Managed Streaming Data Service - amazon kinesis data streams features - amazon web services) (Data Stream Processing - Amazon kinesis - AWS)


#### Google Cloud

Google cloud offers a few services for ingesting and processing incoming stream data. 

Firstly, Google offers PubSub, it can be used as an internal messaging service for handling communications between components but it also can handle external communications and process incoming data as streams. PubSub can be used as the entry point for data streams, it cannot do everything by itself, it needs help from other components like DataFlow for any real processing. PubSub can be connected to many different sources like user interactions and IoT devices and route the data to other components depending on what needs to happen to the data. Google says that the latency for this component is typically around 100 milliseconds, making it a bit slower than offerings by other service providers. (What is pub/sub? &nbsp;|&nbsp; google cloud documentation)

Google also offers Dataflow, a fully managed streaming platform. This service is designed for real time, it can ingest data into AI and machine learning to make sure that the models have the most up to date information. It can also allow systems to ingest any data into an ETL (Extract, Transform, Load) pipeline to process data into the proper format and store it into whatever component you desire. It has diagnostic tools that can automatically identify bottlenecks in the data pipeline, allowing developers to easily optimize the system. Dataflow is the very powerful tool for handling big data streams in Google Cloud. (Dataflow: Streaming analytics)

### Stream Analytics (10%)

    Real-time analytics platforms

#### Azure

Azure offers a different components that allow for real-time stream analytics.

The main component is Azure Stream Analytics, its a serverless pipeline that will scale up or down to meet the exact needs of the data stream, Microsoft says that it can "analyze millions of events at subsecond latencies" (Azure stream analytics). Stream Analytics allows developers to create data pipelines with low code or no code approaches, you can setup the data processing using a web interface or get more extensive control over the data using code similar to SQL. Azure even enables developers to extend the capabilities of Stream Analytics using .NET languages or JavaScript, it allows you to perform more complex operations and even implement AI machine learning into the pipeline. Azure Stream Analytics is an extremely powerful tool for analyzing data in real time. (Develop .NET standard functions for Azure Stream Analytics Jobs (preview) - azure stream analytics) 

Analyzing data is one thing, but how do you present it in a readable format for non-technical users? Azure has a tool deigned just for this purpose, its called PowerBI. This tool allows developers to create visual graphs based on queried data from different sources, it can even automatically fetch new data for a real time data analysis experience. PowerBI can work with just about any data source that range from traditional databases to excel spreadsheets, [the full list](https://learn.microsoft.com/en-us/power-query/connectors/) is very extensive (List of all power query connectors - power query). PowerBI can be embedded into web applications, work in a dedicated mobile or desktop app or it can also be accessed through a web portal. Each of these access points are secure, you need to login with microsoft credentials to make sure that you have access rights to view the data. (What is Power Bi? overview of components and benefits - power bi)

#### AWS

Amazon's RedShift works hand in hand with AWS Kinesis, a tool previously mentioned. Kinesis will ingest data from many different source and send it to RedShift, where the low latency analysis happens. Like other tools designed for this purpose, it allows developers to query the incoming data using SQL to gain analytical insights. Redshift also supports Materialized Views, a way for view generated from SQL queries to automatically update when the underlying data changes, this is more optimized than rerunning the query again to get newer insight. Redshift also supports caching, if you run repeated queries and the system noticed that the data has not changed, it will return the cached result instead of running the query again. Redshift is a highly optimized data analysis platform, it is ideal for real time insight on data analysis. (Cloud Data Warehouse - Amazon Redshift - AWS)

Redshift is almost a complete solution for data analysis, the only part that is missing is data visualization. AWS offers a suite of tools to accomplish this called QuickSuite. It can do much more than just visualize data, it can do data analysis and workflow automation also, but it does those things in a different way. QuickSuite is an AI powered tool, it allows users to query data across the entire AWS environment, automate work and create visualizations using plain language. This is a very powerful tool for non-technical users. (Amazon quick sight - ai-powered bi- AWS) (Agentic AI-Powered Digital Workspace – amazon quick suite – AWS)

#### Google Cloud

Google's solution to data analytics is BigQuery, it allows developers to run queries on data written in SQL just like the other offerings by other providers. BigQuery integrates very well with AI and machine learning, it also enables geospatial analysis with Google's map platform. Bigquery works with continuous queries, meaning that the SQL queries are always running, this works in a similar way to RedShift's Materialized Views, the results of the query are changed without needing to constantly run the query on the entire dataset. Google's BigQuery is a highly optimized data analytics service that is well integrated with AI. (BigQuery overview &nbsp;|&nbsp; google cloud documentation) (Introduction to continuous queries &nbsp;|&nbsp; BigQuery &nbsp;|&nbsp; google cloud documentation)

In order to visualize any data collected and analyzed on google cloud, we need to use a tool called Looker Studio. This tool can be accessed through a web interface and it allows users to create visual dashboards using drag and drop controls. Looker Studio can connect to many data sources in google, there are many prebuilt connectors that allow ease of development, but also, there are community connectors built and shared by developers that allow users to connect to any data source over the internet. Looker Studio can be embedded into any web page, this makes it easy to share insight with internal workers and external users / investors. (Looker studio: Business insights visualizations | google cloud) (Looker studio: Business insights visualizations | google cloud)

## Use Case Analysis (15%)

    Present two real-world scenarios for real-time applications 
    Recommend the most suitable CSP for each with justification
    Consider: cost, performance, ease of integration, ecosystem

### Real Time Chat Application

Let's consider a web application that enables users to login and join chat groups with friends in real time. What cloud service provider would be best to use to develop such an application? This fictional application has the following requirements:

- The application must allow users to login, the session must be linked to the users account
- The application must allow users to send messages in chats
- The application must show messages sent to users in real time (or ASAP)

We can already eliminate google cloud since the websocket implementations that it offers do not come with a system to manage the linking of open sockets to users in chats, we want to avoid needing to develop this system ourselves. Google cloud also has scaling issues with its websocket implementation, if you have more than 1000 connected users, you need to build another system to handle the data replication. 

Let's consider Pricing:
- Lets assume that we have 1'000 users each sending 50 messages per day
- This means 50000 messages sent to the system and 50000+ messages coming out of the system per day (this is higher because they can send chats to multiple users)
- Per month, this means 1'500'000 messages incoming to the server and even more being sent out
    - lets say we have a total of 4 million messages per month when counting messages coming in and out
- Technically this also means we have 30'000 users per month, but we are more interested in the active number of connections at a time, not the total connections 

Azure:
Azure pricing for Web PubSub comes in units, each unit costs $2.238 (for the standard version) and allows for 1k connections at a time and 1 million free messages per month, any message after that costs $1.390 per million messages. This means we must buy 1 unit for $2.238 and also buy 3 million messages for $4.17. Our total for the Azure PubSub service will come to $6.408, or $6.41 per month.

AWS:
AWS pricing for AppSync is done by calculating inbound queries, outbound messages, # of active users and user active time. I inputted our assumed user scale to the pricing calculator and got the following: 
- 21,500,000 GraphQL mutations x 0.000004 USD per operations = 6.00 USD for inbound messages
- 22,500,000 outbound messages x 0.000002 USD per updates = 5.00 USD for outbound messages
- 21,000 clients x 120 minutes x 0.00000008 USD per connection-minutes = 0.01 USD for Connectivity Charges
- 26.00 USD inbound messages + 5.00 USD outbound messages + 0.01 USD connectivity charges = 11.01 USD
- 2Total AppSync GraphQL Real-Time Subscriptions cost (monthly): 11.01 USD

This means that Azure will be cheaper to run.

Let's consider the latency of the application:
Every service used is designed for real time applications, they are made to provide ultra low latency. The differences are going to be very minimal and difficult to measure without doing manual benchmarking.


Let's consider the ease of integration (linking sessions to the account DB):
Every cloud service provider will allow easy access to their other components, the ease of integration is good for every CSP except google cloud because it requires us to build parts of the system ourselves.


In all, I believe that Azure would be the best option to develop this type of application.

### Live Stock Market Tracker

Let's consider a system that allows users to view the current stock prices updated in real time

- The application needs fast constant data ingest
- The application needs basic data processing
- The application must allow users to view changes in stocks in real time using WebSockets

- Let's consider cost:
    - Stock market Ingest
        - Azure PubSub
            - Need to purchase units in bulks of 1000 sockets without any granular scaling for lower costs
        - AWS Kinesis
            - Serverless, only pay for when the server runs
            - this means we don't pay when the stock market is closed
        - Google Dataflow
            - can scale to meet the exact compute needs to minimize costs
    - Live updates
        - Azure PubSub
            - Need to purchase units in bulks of 1000 sockets without any granular scaling for lower costs
        - AWS AppSync
            - can scale to meet the exact amount of connections needed
        - Google Cloud Run
            - Need to purchase units in bulks of 1000 sockets without any granular scaling for lower costs

- Let's consider performance:
    - Stock market Ingest
        - Azure PubSub
            - Average speeds not published, its still designed for real time
        - AWS Kinesis
            - Can send data to other components in around 70 milliseconds
        - Google Dataflow
            - Can send data to other components in around 100 milliseconds
    - Live updates
        - Azure PubSub
            - WebSocket communication
        - AWS AppSync
            - GraphQL pubsub over Websockets
        - Google Cloud Run
            - Websocket communication 

- Let's consider ease of integration:
    - Stock market Ingest
        - Azure PubSub
            - Can reuse the same component for getting the stock data and sending it to connected clients
        - AWS Kinesis
            - Works well with other AWS tools
        - Google Dataflow
            - Works well with other google components
    - Live updates
        - Azure PubSub
            - Can reuse the same component for getting the stock data and sending it to connected clients
            - Can easily connect to other Azure components
        - AWS AppSync
            - Uses GraphQL PubSub model for ease of development
            - Works well with other AWS tools
        - Google Cloud Run
            - Works well with other google components
            - not pubsub, needs a management system to be developed

For this application, the development would be hardest on Google Cloud due to needing to develop a system for users to be linked to the stocks they are viewing. This means the choice becomes between Amazon and Microsoft, Amazon allows for a more granular scaling on the data ingest meaning that the costs will be slightly more optimized, however Microsoft would allow us to reuse the same component for ingesting the stock data and sending the stock data to clients. Ultimately I believe that AWS would be the better option, the serverless ingest of stock data is a big deal, it lets us greatly reduce the costs of running the system.

## Conclusion (5%)

In conclusion, the tree biggest cloud service providers offer very similar offerings with slight differences. Truthfully, Google cloud is still lagging behind the competition, their systems are missing core components, they are relying on developers to fill the gaps themselves. I would only use Google Cloud if I was trying develop a system that integrates into the Google ecosystem (Google maps, Youtube, GMail, etc...). The competition between Microsoft and Amazon is close, their offerings are robust and complete, at the end of the day it comes down to preference and individual use cases and business needs. Companies and organizations that want to leverage specific ecosystems should obviously choose the corresponding cloud service provider. But otherwise, an evaluation of services and needs is required to find the best option, there is no CSP that beats the other ones 100% of the time. Personally, if I had to chose a CSP while ignoring business needs, I would choose Azure because I like their documentation a little more.

### References


About AWS. (n.d.-a). https://aws.amazon.com/about-aws/ 

Agentic AI-Powered Digital Workspace – amazon quick suite – AWS. (n.d.-b). https://aws.amazon.com/quicksuite/ 

Amazon API gateway features | API management | Amazon Web Services. (n.d.-c). https://aws.amazon.com/api-gateway/features/ 

Amazon API gateway pricing. (n.d.-d). https://aws.amazon.com/api-gateway/pricing/ 

Amazon quick sight - ai-powered bi- AWS. (n.d.-e). https://aws.amazon.com/quicksuite/quicksight/ 

API management - amazon API gateway - AWS. (n.d.-f). https://aws.amazon.com/api-gateway/ 

API management pricing. Microsoft Azure. (n.d.-a). https://azure.microsoft.com/en-us/pricing/details/api-management/ 

API Management: Microsoft Azure. API Management | Microsoft Azure. (n.d.). https://azure.microsoft.com/en-us/products/api-management 

Awad, J. W. (2025, May 13). Implementing websockets on AWS | Medium. https://medium.com/@joudwawad/implementing-websockets-on-aws-4f1194e019e5 

AWS AppSync pricing | managed graphql apis | amazon web services. (n.d.-g). https://aws.amazon.com/appsync/pricing/ 

Azure stream analytics. Microsoft Azure. (n.d.-b). https://azure.microsoft.com/en-us/products/stream-analytics#resources 

Azure web pubsub. Microsoft Azure. (n.d.-c). https://azure.microsoft.com/en-us/products/web-pubsub 

Choose a stream processing technology - azure architecture center. Choose a Stream Processing Technology - Azure Architecture Center | Microsoft Learn. (n.d.). https://learn.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/stream-processing 

Cloud Data Warehouse - Amazon Redshift - AWS. (n.d.-h). https://aws.amazon.com/redshift/features/?nc=sn&amp;loc=2&amp;dn=1 

Data Stream Processing - Amazon kinesis - AWS. (n.d.-i). https://aws.amazon.com/kinesis/ 

Develop .NET standard functions for Azure Stream Analytics Jobs (preview) - azure stream analytics. Develop .NET Standard functions for Azure Stream Analytics jobs (Preview) - Azure Stream Analytics | Microsoft Learn. (n.d.). https://learn.microsoft.com/en-us/azure/stream-analytics/stream-analytics-edge-csharp-udf-methods 

Google. (n.d.-a). Apigee pricing | google cloud. Google. https://cloud.google.com/apigee/pricing?hl=en 

Google. (n.d.-b). BigQuery overview  |  google cloud documentation. Google. https://docs.cloud.google.com/bigquery/docs/introduction 

Google. (n.d.-c). Choosing between Apigee, API gateway, and cloud endpoints | google cloud blog. Google. https://cloud.google.com/blog/products/application-modernization/choosing-between-apigee-api-gateway-and-cloud-endpoints 

Google. (n.d.-d). Dataflow: Streaming analytics. Google. https://cloud.google.com/products/dataflow?hl=en#real-time-etl-and-data-integration 

Google. (n.d.-e). Introduction to continuous queries  |  BigQuery  |  google cloud documentation. Google. https://docs.cloud.google.com/bigquery/docs/continuous-queries-introduction 

Google. (n.d.-f). Looker studio: Business insights visualizations | google cloud. Google. https://cloud.google.com/looker-studio?hl=en 

Google. (n.d.-g). Looker studio: Business insights visualizations | google cloud. Google. https://cloud.google.com/looker-studio?hl=en 

Google. (n.d.-h). Pricing  |  API gateway  |  google cloud. Google. https://cloud.google.com/api-gateway/pricing 

Google. (n.d.-i). Using graphql  |  Apigee  |  google cloud documentation. Google. https://docs.cloud.google.com/apigee/docs/api-platform/develop/graphql 

Google. (n.d.-j). Using websockets  |  cloud run  |  google cloud documentation. Google. https://docs.cloud.google.com/run/docs/triggering/websockets 

Google. (n.d.-k). What is pub/sub?  |  google cloud documentation. Google. https://docs.cloud.google.com/pubsub/docs/overview 

The history of Google Cloud Platform. Pluralsight. (n.d.). https://www.pluralsight.com/resources/blog/cloud/history-google-cloud-platform 

History of Microsoft Azure. TECHCOMMUNITY.MICROSOFT.COM. (2022, August 24). https://techcommunity.microsoft.com/blog/educatordeveloperblog/the-history-of-microsoft-azure/3574204 

List of all power query connectors - power query. List of all Power Query connectors - Power Query | Microsoft Learn. (n.d.). https://learn.microsoft.com/en-us/power-query/connectors/ 

Managed Streaming Data Service - amazon kinesis data streams features - amazon web services. (n.d.-j). https://aws.amazon.com/kinesis/data-streams/features/ 

Pricing - azure web pubsub: Microsoft Azure. Pricing - Azure Web PubSub | Microsoft Azure. (n.d.). https://azure.microsoft.com/en-us/pricing/details/web-pubsub/ 

Serverless Graphql Apis - AWS appsync - AWS. (n.d.-k). https://aws.amazon.com/appsync/ 

Support for graphql apis - azure API management. Support for GraphQL APIs - Azure API Management | Microsoft Learn. (n.d.). https://learn.microsoft.com/en-us/azure/api-management/graphql-apis-overview 

Use cases for using Azure event grid - azure event grid. Use cases for using Azure Event Grid - Azure Event Grid | Microsoft Learn. (n.d.). https://learn.microsoft.com/en-us/azure/event-grid/use-cases 

Vladutu, C. (2025, May 5). Azure event grid vs Azure Service bus vs event hubs — when to use each? | by Cosmin Vladutu | Medium. https://cosmin-vladutu.medium.com/azure-event-grid-vs-azure-service-bus-vs-event-hubs-when-to-use-each-12900bb32ce8 

What is Azure Iot Hub? - azure iot hub. Azure IoT Hub | Microsoft Learn. (n.d.). https://learn.microsoft.com/en-us/azure/iot-hub/iot-concepts-and-iot-hub 

What is Power Bi? overview of components and benefits - power bi. ? Overview of Components and Benefits - Power BI | Microsoft Learn. (n.d.). https://learn.microsoft.com/en-us/power-bi/fundamentals/power-bi-overview 