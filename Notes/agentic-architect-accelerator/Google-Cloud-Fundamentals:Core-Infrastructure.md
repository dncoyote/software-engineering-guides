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
