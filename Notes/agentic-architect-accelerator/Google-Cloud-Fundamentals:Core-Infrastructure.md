# Google Cloud Fundamentals: Core Infrastructure
- Google Cloud offerings can be broadly categorised as 
    - compute 
    - storage
    - big data
    - machine learning
    - application services for web, mobile, analytics, and back-end solutions.

## Introducing Google Cloud
### Cloud Computing Overview 
- Cloud computing is a way of using information technology (IT) that has these five equally important traits.
- First, customers get computing resources that are on-demand and self-service. Through a web interface, users get the processing power, storage, and network they require without the need for human intervention.
- Second, customers get access to those resources over the internet, from anywhere they have a connection.
- Third, the cloud provider has a big pool of those resources and allocates them to users out of that pool. That allows the provider to buy in bulk and pass the savings on to the customers. Customers don't have to know or care about the exact physical location of those resources.
- Fourth, the resources are elastic–which means they’re flexible, so customers can be. If customers need more resources they can get more, and quickly. If they need less, they can scale back.
- Finally, customers pay only for what they use, or reserve as they go. If they stop using resources, they stop paying.
- The trend towards cloud computing started with a first wave known as colocation. Colocation gave users the financial efficiency of renting physical space, instead of investing in data center real estate.
- Virtualized data centers of today, which are the second wave, share similarities with the private data centers and colocation facilities of decades past.
- The components of virtualized data centers match the physical building blocks of hosted computing—servers, CPUs, disks, load balancers, and so on—but now they’re virtual devices. With virtualization, enterprises still maintain the infrastructure; but it also remains a user-controlled and user-configured environment.
- Several years ago, Google realized that its business couldn’t move fast enough within the confines of the virtualization model. So Google switched to a container-based architecture— a fully automated, elastic third-wave cloud that consists of a combination of automated services and scalable data. Services automatically provision and configure the infrastructure used to run applications.
- Today, Google Cloud makes this third-wave cloud available to Google customers.
- Google believes that, in the future, every company, regardless of size or industry, will differentiate itself from its competitors through technology. Increasingly, that technology will be in the form of software. Great software is based on high-quality data.
- This means that every company is, or will eventually become, a data company.

### IaaS and PaaS 
- The move to virtualized data centers introduced customers to two new types of offerings: infrastructure as a service, commonly referred to as IaaS, and platform as a service, or PaaS.
- IaaS offerings provide raw compute, storage, and network capabilities, organized virtually into resources that are similar to physical data centers.
- Compute Engine is an example of a Google Cloud IaaS service.
- PaaS offerings, in contrast, bind code to libraries that provide access to the infrastructure application needs.
- This allows more resources to be focused on application logic.
- App Engine is an example of a Google Cloud PaaS service.
- In the IaaS model, customers pay for the resources they allocate ahead of time; in the PaaS model, customers pay for the resources they actually use.
- As cloud computing has evolved, the momentum has shifted toward managed infrastructure and managed services.
- Leveraging managed resources and services allows companies to concentrate more on their business goals and spend less time and money on creating and maintaining their technical infrastructure.
- It allows companies to deliver products and services to their customers more quickly and reliably.
- Serverless is yet another step in the evolution of cloud computing.
- It allows developers to concentrate on their code, rather than on server configuration, by eliminating the need for any infrastructure management.
- Serverless technologies offered by Google include Cloud Run, which allows customers to deploy their containerized microservices based application in a fully-managed environment.
- And Cloud Run functions, which manages event-driven code as a pay-as-you-go service.
- While it’s outside the scope of this course, you might have heard about software as a service, SaaS, and wondered what it is and how it fits into the Cloud ecosphere.
- SaaS provides the entire application stack, delivering an entire cloud-based application that customers can access and use.
- Software as a Service applications are not installed on your local computer.
- Instead, they run in the cloud as a service and are consumed directly over the internet by end users.
- Popular Google applications such as Gmail, Docs, and Drive, that are a part of Google Workspace, are all examples of SaaS.

### Google Cloud network
- Google Cloud runs on Google’s own global network. It’s the largest network of its kind, and Google has invested billions of dollars over many years to build it.
- This network is designed to give customers the highest possible throughput and lowest possible latencies for their applications by leveraging more than 100 content caching nodes worldwide.
- These are locations where high demand content is cached for quicker access, allowing applications to respond to user requests from the location that will provide the quickest response time.
- Google Cloud’s locations underpin all of the important work we do for our customers.
- From redundant cloud regions to high- bandwidth connectivity via subsea cables, every aspect of our infrastructure is designed to deliver your services to your users, no matter where they are around the world.
- Google Cloud’s infrastructure is based in seven major geographic locations: North America, South America, Europe, Africa, the Middle East, Asia, and Australia.
- Having multiple service locations is important because choosing where to locate applications affects qualities like availability, durability, and latency, the latter of which measures the time a packet of information takes to travel from its source to its destination.
- Each of these locations is divided into several different regions and zones. Regions represent independent geographic areas and are composed of zones. For example, London, or europe-west2, is a region that currently comprises three different zones.
- A zone is an area where Google Cloud resources are deployed. For example, if you launch a virtual machine using Compute Engine it will run in the zone that you specify to ensure resource redundancy.
- You can run also resources in different regions.
- This is useful for bringing applications closer to users around the world, and also for protection in case there are issues with an entire region, such as a natural disaster.
- Some of Google Cloud’s services support placing resources in what we call a multi-region. For example, Spanner multi-region configurations allow you to replicate the database's data not just in multiple zones, but in multiple zones across multiple regions, as defined by the instance configuration.
- These additional replicas enable you to read data with low latency from multiple locations close to or within the regions in the configuration, like The Netherlands, and Belgium.
- The number of zones and regions Google Cloud supports is increasing all the time.

## Resources and Access in the Cloud
### Google Cloud Resource hierarchy
- Google Cloud’s resource hierarchy contains four levels, and starting from the bottom up they are: resources, projects, folders, and an organization node. It’s important to understand this resource hierarchy because it directly relates to how policies are managed and applied when you use Google Cloud.
    - At the first level are resources. These represent virtual machines, Cloud Storage buckets, tables in BigQuery, or anything else in Google Cloud.
    - Resources are organized into projects, which sit on the second level.
    - Projects can be organized into folders, or even subfolders. These sit at the third level.
    - And then at the top level is an organization node, which encompasses all the projects, folders, and resources in your organization.
![Screenshot](../assets/cloud-hierarchy.jpg)
#### Policies 
- Policies can be defined at the project, folder, and organization node levels. Some Google Cloud services allow policies to be applied to individual resources, too.
- Policies are also inherited downward. This means that if you apply a policy to a folder, it will also apply to all of the projects within that folder.
#### Projects 
- Projects are the basis for enabling and using Google Cloud services, like managing APIs, enabling billing, adding and removing collaborators, and enabling other Google services.
- Each project is a separate entity under the organization node, and each resource belongs to exactly one project.
- Projects can have different owners and users because they’re billed and managed separately.
- Each Google Cloud project has three identifying attributes: a project ID, a project name, and a project number.
- The project ID is a globally unique identifier assigned by Google that can’t be changed after creation (immutable).
- Project IDs are used in different contexts to inform Google Cloud of the exact project to work with.
- Project names, however, are user-created.
- They don’t have to be unique and they can be changed at any time (mutable).
- Google Cloud also assigns each project a unique project number.
- They’re mainly used internally by Google Cloud to keep track of resources.
### Cloud Resource Manager
- Google Cloud’s Resource Manager tool is designed to programmatically help you manage projects.
- It’s an API that can gather a list of all the projects associated with an account, create new projects, update existing projects, and delete projects.
- It can even recover projects that were previously deleted,and can be accessed through the RPC API and the REST API.
### Folders 
- Folders let you assign policies to resources at a level of granularity you choose.
- The resources in a folder inherit policies and permissions assigned to that folder.
- A folder can contain projects, other folders, or a combination of both.
- You can use folders to group projects under an organization in a hierarchy.
- For example, your organization might contain multiple departments, each with its own set Google Cloud resources.
- Folders allow you to group these resources on a per-department basis.
- Folders also give teams the ability to delegate administrative rights so that they can work independently.
- As previously mentioned, the resources in a folder inherit policies and permissions from that folder.
- For example, if you have two different projects that are administered by the same team, you can put policies into a common folder so they have the same permissions.
- Doing it the other way--putting duplicate copies of those policies on both projects–could be tedious and error-prone, if you needed to change permissions on both resources, you would now have to do that in two places instead of just one.
- To use folders, you must have an organization node, which is the very topmost resource in the Google Cloud hierarchy.
- Everything else attached to that account goes under this node, which includes folders, projects, and other resources.
### Organization Node 
- There are some special roles associated with this top-level organization node.
- For example, you can designate an organization policy administrator so that only people with privilege can change policies.
- You can also assign a project creator role, which is a great way to control who can create projects and, therefore, who can spend money.
- How a new organization node is created depends on whether your company is also a Google Workspace customer.
- If you have a Workspace domain, Google Cloud projects will automatically belong to your organization node.
- Otherwise, you can use Cloud Identity, Google’s identity, access, application, and endpoint management platform, to generate one.
- Once created, a new organization node will let anyone in the domain create projects and billing accounts, just as they could before.
- Both folders and projects are considered to be “children” of the organization node.
## IAM 
- With IAM, administrators can apply policies that define who can do what and on which resources.
- The “who” part of an IAM policy can be a Google account, a Google group, a service account, or a Cloud Identity domain.
- A “who” is also called a “principal.”
- Each principal has its own identifier, usually an email address.
- The “can do what” part of an IAM policy is defined by a role.
- An IAM role is a collection of permissions.
- When you grant a role to a principal, you grant all the permissions that the role contains.
- For example, to manage virtual machine instances in a project, you must be able to create, delete, start, stop and change virtual machines.
- So these permissions are grouped into a role to make them easier to understand and easier to manage.
- When a principal is given a role on a specific element of the resource hierarchy, the resulting policy applies to both the chosen element and all the elements below it in the hierarchy.
- You can define deny rules that prevent certain principals from using certain permissions, regardless of the roles they're granted.
- This is because IAM always checks relevant deny policies before checking relevant allow policies.
- Deny policies, like allow policies, are inherited through the resource hierarchy.
### Roles 
- There are three kinds of roles in IAM: basic, predefined, and custom.
#### Basic Roles 
- Basic roles are quite broad in scope.
- When applied to a Google Cloud project, they affect all resources in that project.
- Basic roles include owner, editor, viewer, and billing administrator.
- Let’s look at these basic roles in a bit more detail.
- Project viewers can access resources but can’t make changes.
- Project editors can access and make changes to a resource.
- And project owners can also access and make changes to a resource.
- In addition, project owners can manage the associated roles and permissions and set up billing.
- Often companies want someone to control the billing for a project but not be able to change the resources in the project.
- This is possible through a billing administrator role.
- A word of caution: If several people are working together on a project that contains sensitive data, basic roles are probably too broad.
#### Predefined Roles 
- Fortunately, IAM provides other ways to assign permissions that are more specifically tailored to meet the needs of typical job roles.
- This brings us to the second type of role, predefined roles.
- Specific Google Cloud services offer sets of predefined roles, and they even define where those roles can be applied.
- Let’s look at Compute Engine, for example, a Google Cloud product that offers virtual machines as a service.
- With Compute Engine, you can apply specific predefined roles—such as “instanceAdmin”—to Compute Engine resources in a given project, a given folder, or an entire organization.
- This then allows whoever has these roles to perform a specific set of predefined actions.
#### Custom Roles 
- But what if you need to assign a role that has even more specific permissions? That’s when you’d use a custom role.
- Many companies use a “least-privilege” model in which each person in your organization is given the minimal amount of privilege needed to do their job.
- So, for example, maybe you want to define an “instanceOperator” role to allow some users to stop and start Compute Engine virtual machines, but not reconfigure them.
- Custom roles will allow you to define those exact permissions.
- Before you start creating custom roles, please note two important details.
- First, you’ll need to manage the permissions that define the custom role you’ve created.
- Because of this, some organizations decide they’d rather use the predefined roles.
- And second, custom roles can only be applied to either the project level or organization level.
- They can’t be applied to the folder level.
### Service Account 
- Service accounts allow you to assign specific permissions to a virtual machine, so it can interact with other cloud services without human intervention.
- Let’s say you have an application running in a virtual machine that needs to store data in Cloud Storage, but you don’t want anyone on the internet to have access to that data - just that particular virtual machine.
- You can create a service account to authenticate that VM to Cloud Storage.
- Service accounts are named with an email address, but instead of passwords they use cryptographic keys to access resources.
- So, if a service account has been granted Compute Engine’s Instance Admin role, this would allow an application running in a VM with that service account to create, modify, and delete other VMs.
### Cloud Identity 
-  With a tool called Cloud Identity, organizations can define policies and manage their users and groups using the Google Admin Console.
- Admins can log in and manage Google Cloud resources using the same usernames and passwords they already use in existing Active Directory or LDAP systems.
- Using Cloud Identity also means that when someone leaves an organization, an administrator can use the Google Admin Console to disable their account and remove them from groups.
### Interacting with Google Cloud
- There are four ways to access and interact with Google Cloud.
    - Google Cloud console - GUI, that helps you deploy, scale, and diagnose production issues in a simple web-based interface.
    - Google Cloud SDK and Cloud Shell - It includes the Google Cloud CLI, which provides the main command-line interface for Google Cloud products and services, as well as dedicated tools like bq, a command-line tool for BigQuery.
    - APIs - Google provides Cloud Client libraries and Google API Client libraries in many popular languages to take a lot of the drudgery out of the task of calling Google Cloud from your code. Languages currently represented in these libraries are Java, Python, PHP, C#, Go, Node.js, Ruby, and C++.
    - Google Cloud app - can be used to start, stop, and use SSH to connect to Compute Engine instances and see logs from each instance.

## Virtual Private Cloud Networking 
- A virtual private cloud, or VPC, is a secure, individual, private cloud-computing model hosted within a public cloud – like Google Cloud!
- On a VPC, customers can run code, store data, host websites, and do anything else they could do in an ordinary private cloud, but this private cloud is hosted remotely by a public cloud provider.
- This means that VPCs combine the scalability and convenience of public cloud computing with the data isolation of private cloud computing.
- VPC networks connect Google Cloud resources to each other and to the internet.
- This includes segmenting networks, using firewall rules to restrict access to instances, and creating static routes to forward traffic to specific destinations.
### Compute Engine
- With Compute Engine, users can create and run virtual machines on Google infrastructure.
- There are no upfront investments, and thousands of virtual CPUs can run on a system that’s designed to be fast and to offer consistent performance.
- Each virtual machine contains the power and functionality of a full-fledged operating system.
- This means a virtual machine can be configured much like a physical server: by specifying the amount of CPU power and memory needed, the amount and type of storage needed, and the operating system.
- A virtual machine instance can be created via the Google Cloud console, which is a web-based tool to manage Google Cloud projects and resources, the Google Cloud CLI, or the Compute Engine API.
### Scaling VM's
- With Compute Engine, you can choose the most appropriate machine properties for your instances, like the number of virtual CPUs and the amount of memory, by using a set of predefined machine types, or by creating custom machine types.
- Compute Engine has a feature called Autoscaling, where VMs can be added to or subtracted from an application based on load metrics.
- The other part of making that work is balancing the incoming traffic among the VMs.
- Google’s Virtual Private Cloud (VPC) supports several different kinds of load balancing
### Cloud Load balancing  
- The job of a load balancer is to distribute user traffic across multiple instances of an application.
- By spreading the load, load balancing reduces the risk that applications experience performance issues.
- Cloud Load Balancing is a fully distributed, software-defined, managed service for all your traffic.
- And because the load balancers don’t run in VMs that you have to manage, you don’t have to worry about scaling or managing them.
- You can put Cloud Load Balancing in front of all of your traffic: HTTP or HTTPS, other TCP and SSL traffic, and UDP traffic too.
- Cloud Load Balancing provides cross-region load balancing, including automatic multi-region failover, which gently moves traffic in fractions if backends become unhealthy.
- Cloud Load Balancing reacts quickly to changes in users, traffic, network, backend health, and other related conditions.
### Cloud DNS and Cloud CDN
#### DNS
- DNS is what translates internet hostnames to addresses, and as you might imagine, Google has a highly developed DNS infrastructure.
- It’s a managed DNS service that runs on the same infrastructure as Google.
- It has low latency and high availability, and it’s a cost-effective way to make your applications and services available to your users.
- The DNS information you publish is served from redundant locations around the world.
- Cloud DNS is also programmable.
- You can publish and manage millions of DNS zones and records using the Cloud console, the command-line interface, or the API.
#### CDN 
- Google also has a global system of edge caches.
- Edge caching refers to the use of caching servers to store content closer to end users.
- You can use this system to accelerate content delivery in your application by using Cloud CDN - Content Delivery Network.
- This means your customers will experience lower network latency, the origins of your content will experience reduced load, and you can even save money.
- After an Application Load Balancer is set up, Cloud CDN can be enabled with a single checkbox.

## Storage in Cloud
- Google Cloud’s five core storage products: 
    - Cloud Storage 
    - Cloud SQL 
    - Spanner
    - Firestore 
    - Bigtable
### Cloud Storage
- Object storage is a computer data storage architecture that manages data as “objects” and not as a file and folder hierarchy (file storage), or as chunks of a disk (block storage).
- These objects are stored in a packaged format which contains the binary form of the actual data itself, as well as relevant associated meta-data (such as date created, author, resource type, and permissions), and a globally unique identifier.
- These unique keys are in the form of URLs, which means object storage interacts well with web technologies.
- Data commonly stored as objects include video, pictures, and audio recordings.
- Cloud Storage is Google’s object storage product.
- A few examples include serving website content, storing data for archival and disaster recovery, and distributing large data objects to end users via Direct Download.
- Cloud Storage’s primary use is whenever binary large-object storage (also known as a “BLOB”) is needed for online content such as videos and photos, for backup and archived data and for storage of intermediate results in processing workflows.
- Cloud Storage files are organized into buckets.
- A bucket needs a globally unique name and a specific geographic location for where it should be stored, and an ideal location for a bucket is where latency is minimized.
- The storage objects offered by Cloud Storage are immutable, which means that you do not edit them, but instead a new version is created with every change made.
- If you choose to use versioning, Cloud Storage will keep a detailed history of modifications -- that is, overwrites or deletes -- of all objects contained in that bucket.
- Because storing and retrieving large amounts of object data can quickly become expensive, Cloud Storage also offers lifecycle management policies.
- For example, you could tell Cloud Storage to delete objects older than 365 days; or to delete objects created before January 1, 2013; or to keep only the 3 most recent versions of each object in a bucket that has versioning enabled.

#### Cloud Storage : Storage classes and Data Transfer 
- There are four primary storage classes in Cloud Storage.
    - The first is Standard Storage. Standard Storage is considered best for frequently accessed, or “hot,” data. It’s also great for data that’s stored for only brief periods of time.
    - The second storage class is Nearline Storage. This is best for storing infrequently accessed data, like reading or modifying data on average once a month or less. Examples might include data backups, long-tail multimedia content, or data archiving.
    - The third storage class is Coldline Storage. This is also a low-cost option for storing infrequently accessed data. However, as compared to Nearline Storage, Coldline Storage is meant for reading or modifying data, at most, once every 90 days.
    - The fourth storage class is Archive Storage. This is the lowest-cost option, used ideally for data archiving, online backup, and disaster recovery. It’s the best choice for data that you plan to access less than once a year, because it has higher costs for data access and operations and a 365-day minimum storage duration.
- Although each of these four classes has differences, it’s worth noting there are several characteristics that apply across all of these storage classes. These include: Unlimited storage with no minimum object size requirement, worldwide accessibility and locations, low latency and high durability, a uniform experience, which extends to security, tools, and APIs, and geo-redundancy if data is stored in a multi-region or dual-region.
- Cloud Storage also provides a feature called Autoclass, which automatically transitions objects to appropriate storage classes based on each object's access pattern. The feature moves data that is not accessed to colder storage classes to reduce storage cost and moves data that is accessed to Standard storage to optimize future accesses. Autoclass simplifies and automates cost saving for your Cloud Storage data.
- Storage Transfer Service enables you to import large amounts of online data into Cloud Storage quickly and cost-effectively. The Storage Transfer Service lets you schedule and manage batch transfers to Cloud Storage from another cloud provider, from a different Cloud Storage region, or from an HTTP(S) endpoint.
- Cloud Storage’s tight integration with other Google Cloud products and services means that there are many additional ways to move data into the service. For example, you can import and export tables to and from both BigQuery and Cloud SQL.
- You can also store App Engine logs, Firestore backups, and objects used by App Engine applications, like images.
- Cloud Storage can also store instance startup scripts, Compute Engine images, and objects used by Compute Engine applications.

### Cloud SQL 
- Cloud SQL offers fully managed relational databases, including Cloud SQL for MySQL, Cloud SQL for PostgreSQL, and Cloud SQL for SQL Server as a service.
- It’s designed to hand off mundane, but necessary and often time-consuming, tasks to Google— like applying patches and updates, managing backups, and configuring replications—so your focus can be on building great applications.
- It can scale up to 128 processor cores, 864 GB of RAM, and 64 TB of storage.
- It supports automatic replication scenarios, such as from a Cloud SQL primary instance, an external primary instance, and external MySQL instances.
- Cloud SQL supports managed backups, so backed-up data is securely stored and accessible if a restore is required.
- The cost of an instance covers seven backups.
- Cloud SQL encrypts customer data when on Google’s internal networks and when stored in database tables, temporary files, and backups.
- And it includes a network firewall, which controls network access to each database instance.
- A benefit of Cloud SQL instances is that they are accessible by other Google Cloud services, and even external services.
- Cloud SQL can be used with App Engine using standard drivers like Connector/J for Java or MySQLdb for Python.
### Spanner
- Spanner is a fully managed relational database service that scales horizontally, is strongly consistent, and speaks SQL.
- Battle tested by Google’s own mission- critical applications and services, Spanner is the service that powers Google’s $400 billion business.
- Spanner is especially suited for applications that require a SQL relational database management system with joins and secondary indexes, built-in high availability, external consistency, and high numbers of input and output operations per second.
- We’re talking tens of thousands of reads and writes per second or more.
### Firestore 
- Firestore is a flexible, horizontally scalable, NoSQL cloud database for mobile, web, and server development.
- With Firestore, data is stored in documents and then organized into collections.
- Documents can contain complex nested objects in addition to subcollections.
- Each document contains a set of key-value pairs.
- For example, a document to represent a user has the keys for the firstname and lastname with the associated values.
- Firestore’s NoSQL queries can then be used to retrieve individual, specific documents or to retrieve all the documents in a collection that match your query parameters.
- Queries can include multiple, chained filters and combine filtering and sorting options.
- They're also indexed by default, so query performance is proportional to the size of the result set, not the dataset.
- Firestore uses data synchronization to update data on any connected device.
- However, it's also designed to make simple, one-time fetch queries efficiently.
- It caches data that an app is actively using, so the app can write, read, listen to, and query data even if the device is offline. When the device comes back online, Firestore synchronizes any local changes back to Firestore.
- Firestore leverages Google Cloud’s powerful infrastructure: automatic multi-region data replication, strong consistency guarantees, atomic batch operations, and real transaction support.
### Bigtable
- Bigtable is Google's NoSQL big data database service.
- It's the same database that powers many core Google services, including Search, Analytics, Maps, and Gmail.
- Bigtable is designed to handle massive workloads at consistent low latency and high throughput, so it's a great choice for both operational and analytical applications, including Internet of Things, user analytics, and financial data analysis.
- When deciding which storage option is best, customers often choose Bigtable if: They’re working with more than 1TB of semi-structured or structured data. Data is fast with high throughput, or it’s rapidly changing. They’re working with NoSQL data.
- Typically this is used to serve data to applications, dashboards, and data services.
- Data can also be streamed in through a variety of popular stream processing frameworks like Dataflow Streaming, Spark Streaming, and Storm.
- And if streaming is not an option, data can also be read from and written to Bigtable through batch processes like Hadoop MapReduce, Dataflow, or Spark.
- Often, summarized or newly calculated data is written back to Bigtable or to a downstream database.
![Screenshot](../assets/storage-options.jpg)

