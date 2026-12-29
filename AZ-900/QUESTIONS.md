# Microsoft Certified: Azure Fundamentals (AZ-900)

## Question #1

In a software as a service (SaaS) solution, which task remains the responsibility of the customer?

- **A.** Patching the operating system
- **B.** Managing user accounts
- **C.** Scaling the application servers
- **D.** Installing application updates

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

In SaaS, the provider runs almost everything, including the infrastructure, the platform, and the application, but the customer always keeps its own data and user accounts. Managing user accounts, which means creating users, changing their access, and removing it when they leave, stays with the customer in every cloud service model, SaaS included.

Patching the operating system is a provider task in SaaS, because Microsoft manages the operating systems, runtimes, and middleware in PaaS and SaaS. Scaling the application servers is part of running the infrastructure and keeping the service available, which the SaaS provider handles. Installing application updates is also the provider's job: the SaaS provider maintains the application itself, and the customer only configures it.

[Shared responsibility in the cloud - Microsoft Azure](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)
</details>

## Question #2

A retailer rebuilds its inventory server as an Azure virtual machine. Which two duties move from the retailer to Microsoft? Each correct answer presents a complete solution.

- **A.** Patching the virtual machine's operating system
- **B.** Maintaining the physical network switches
- **C.** Managing the user accounts
- **D.** Supplying power and cooling
- **E.** Configuring the firewall rules

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

An Azure virtual machine is infrastructure as a service (IaaS), and Microsoft always owns the physical layer: the datacenter, the physical network and the physical hosts. Maintaining the physical network switches, routers and cables, and supplying power and cooling to the datacenter, become Microsoft's duties instead of the retailer's.

Patching the virtual machine's operating system stays with the retailer, because in IaaS the customer remains responsible for the operating systems of its virtual machines. Managing the user accounts stays too: creating, managing and removing user access is a duty the customer keeps in every service model. Configuring the firewall rules is also the retailer's job, since in IaaS the customer configures all network security, including firewalls.

[Describe the shared responsibility model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/4-describe-shared-responsibility-model)
</details>

## Question #3

A public cloud serves many customers at once. Who builds, controls, and maintains it?

- **A.** The general public
- **B.** The customers jointly
- **C.** The service provider
- **D.** Each customer's IT team

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A third-party cloud provider such as Microsoft builds, controls, and maintains a public cloud. The provider runs the hardware in its datacenters, and each customer rents a share of it and pays only for what it uses.

The general public does not own a public cloud: public means that anyone who wants to buy cloud services can use it, not that it is publicly owned or free to use. The customers jointly do not own it either, because they rent compute and storage instead of buying hardware. Each customer's IT team owning and maintaining the hardware is typical of a private cloud, where resources are dedicated to one organization.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #4

A startup runs its new app in the public cloud. Which two traits does it gain? Each correct answer presents a complete solution.

- **A.** Full control of the host hardware
- **B.** Paying only for resources used
- **C.** Hardware that the startup buys and maintains
- **D.** Resources provisioned on demand

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

In the public cloud you pay only for what you use, so paying only for resources used replaces up-front hardware purchases. Resources provisioned on demand are the other trait: applications can be quickly provisioned and deprovisioned, so the startup adds or removes capacity itself instead of waiting for new hardware.

Full control of the host hardware is typical of a private cloud; with a public cloud you don't have complete control over resources and security, because a third-party provider builds and maintains the hardware. Hardware that the startup buys and maintains is also typical of a private cloud: a private cloud needs hardware purchased for startup and maintenance, while a public cloud needs no capital expenditure to scale up.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #5

An order-processing app runs on two Azure virtual machines in one region. Either VM can run the app alone, and traffic automatically reaches a healthy one. The app must keep running if one datacenter in the region goes offline. What should you do?

- **A.** Place them in one resource group
- **B.** Spread them across availability zones
- **C.** Resize them to a larger virtual machine size
- **D.** Deploy them to a single zone

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Availability zones are separate groups of datacenters in a region, each with independent power, cooling, and networking. Spreading the virtual machines across availability zones means that if the datacenter of one zone goes offline, the virtual machine in another zone keeps the app running, because either machine can serve it alone. This is high availability through redundancy, which means a second copy of the machine runs in another zone.

Placing them in one resource group only groups them for management and says nothing about where they run. Resizing them to a larger virtual machine size is vertical scaling, which adds CPU or memory but leaves both machines exposed to the same failure. Deploying them to a single zone is a zonal deployment, which does not protect against an outage of that zone.

[What Are Azure Availability Zones?](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview)
</details>

## Question #6

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. The uptime guarantee in an Azure SLA can differ from one Azure service to another.
2. An Azure SLA guarantees that your users never experience downtime.
3. High availability focuses on keeping resources available even when disruptions occur.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"The uptime guarantee in an Azure SLA can differ from one Azure service to another." is true: Azure gives uptime guarantees that depend on the service, and these guarantees are part of the service-level agreements (SLAs), so no single figure covers every service. "High availability focuses on keeping resources available even when disruptions occur." is true: high availability focuses on ensuring maximum availability, regardless of disruptions or events that may occur.

"An Azure SLA guarantees that your users never experience downtime." is false: an SLA is a contractual commitment with defined consequences when a target is missed, and it does not guarantee that your users avoid downtime or that every failure is prevented.

[Describe the benefits of high availability and scalability in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/2-high-availability-scalability-cloud)
</details>

## Question #7

Which Microsoft cloud offering is an example of infrastructure as a service (IaaS)?

- **A.** Microsoft Dynamics 365
- **B.** Azure Functions
- **C.** Azure Virtual Machines
- **D.** Microsoft 365

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure Virtual Machines is infrastructure as a service: Microsoft runs the physical hardware, and you manage the virtual machines, their operating systems, and the applications on them. IaaS gives the most control and leaves the most responsibility with the customer.

Microsoft Dynamics 365 is software as a service (SaaS), a ready-made business application that you use instead of build. Azure Functions is platform as a service (PaaS), where you deploy code without managing virtual machines or operating systems. Microsoft 365 is also SaaS: Microsoft runs the whole application, and you configure and use it.

[Shared responsibility in the cloud - Microsoft Azure](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)
</details>

## Question #8

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Azure App Service is a platform as a service (PaaS) offering.
2. With Azure App Service, you handle the licensing of the operating systems that run your app.
3. With Azure App Service, you remain responsible for your application code and data.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Azure App Service is a platform as a service (PaaS) offering." is true: with App Service you deploy applications without managing virtual machines or operating systems. "With Azure App Service, you remain responsible for your application code and data." is true: in PaaS you still focus on your application code, data, and access controls.

"With Azure App Service, you handle the licensing of the operating systems that run your app." is false: in PaaS the cloud provider maintains the operating systems, so you do not have to worry about the licensing or patching for them.

[Describe Platform as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/3-describe-platform-service)
</details>

## Question #9

You need to run your app close to users in Asia, Europe, and South America without building any datacenters. Which cloud benefit makes this possible?

- **A.** Global reach
- **B.** Consumption-based pricing
- **C.** Shared responsibility
- **D.** Vertical scaling

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Global reach lets you place services closer to users in several parts of the world without building multiple physical datacenters. Azure has datacenters around the world, grouped into regions, so you can deploy the app in regions near your users in Asia, Europe, and South America and cut the distance their requests travel.

"Consumption-based pricing" means you pay for the resources you use and nothing more; it changes how you pay, not where the app runs. "Shared responsibility" describes how duties such as security and maintenance are split between you and the cloud provider, which does not place the app near users. "Vertical scaling" adds CPUs or RAM to an existing virtual machine, so it gives one server more power in the same location.

[What is cloud computing](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/3-what-cloud-compute)
</details>

## Question #10

You are choosing a cloud model for your organization. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A hybrid cloud combines public and private cloud resources in one connected computing environment.
2. An environment that uses two public cloud providers and no private resources is a hybrid cloud.
3. In a hybrid cloud, the cloud provider decides which applications run in the public cloud.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"A hybrid cloud combines public and private cloud resources in one connected computing environment.": Yes. Microsoft defines a hybrid cloud as a computing environment that uses both public and private clouds in an inter-connected environment, so a private environment is one of its two parts.

"An environment that uses two public cloud providers and no private resources is a hybrid cloud.": No. Using two or more public cloud providers is a multicloud scenario; with no private cloud in the mix, it is not hybrid. "In a hybrid cloud, the cloud provider decides which applications run in the public cloud.": No. In a hybrid cloud you determine where to run your applications, choosing which services to keep in the public cloud and which to deploy to your private cloud infrastructure.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #11

Your finance team plans to stop the yearly hardware refresh and pay for Azure services as teams use them. How does this change your IT spending?

- **A.** From capital to operational expenditure
- **B.** From operational to capital expenditure
- **C.** It remains capital expenditure
- **D.** It becomes one up-front payment

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Buying hardware is capital expenditure (CapEx): up-front spending on physical infrastructure such as servers, network hardware, and datacenter space. Pay-as-you-go cloud services are paid for as you consume them, so cloud computing is classified as operational expenditure (OpEx), ongoing spending on services over time. Ending the hardware refresh shifts your spending from capital to operational expenditure.

"From operational to capital expenditure" reverses the real change: the up-front hardware purchases are what stop. "It remains capital expenditure" is wrong because the company no longer buys the hardware that made up its CapEx. "It becomes one up-front payment" describes CapEx; the consumption-based model has no upfront costs for hardware, and you pay for services as you use them.

[Describe the consumption-based model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/6-describe-consumption-based-model)
</details>

## Question #12

Your company is comparing a new on-premises datacenter with a move to Azure. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Buying servers, network hardware, and datacenter space for a new facility is a capital expenditure.
2. If you underestimate capacity for a new datacenter, you can add capacity immediately without ordering any hardware.
3. With a traditional datacenter, you estimate your future resource needs before you buy the hardware.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Buying servers, network hardware, and datacenter space for a new facility is a capital expenditure.": Yes. Capital expenditure (CapEx) is up-front spending on physical infrastructure like servers, network hardware, and datacenter space, which is what building a datacenter needs. "With a traditional datacenter, you estimate your future resource needs before you buy the hardware.": Yes. You plan capacity in advance and buy the hardware up front, before you know the real demand.

"If you underestimate capacity for a new datacenter, you can add capacity immediately without ordering any hardware.": No. Underestimating means your applications suffer degraded performance, and fixing it means ordering, installing, and provisioning additional hardware, power, and cooling. Overestimating has the opposite problem, because you overspend on infrastructure that sits idle.

[Describe the consumption-based model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/6-describe-consumption-based-model)
</details>

## Question #13

An app runs independent instances in three availability zones in one Azure region, and one of those zones loses power. What normally happens to the instances in the other two zones?

- **A.** They continue working
- **B.** They stop until the failed zone returns
- **C.** They fail over to the paired region automatically
- **D.** They switch to read-only mode

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An availability zone is set up to be an isolation boundary: each zone has its own datacenters with independent power, cooling, and networking, so if one zone goes down, the others continue working. The instances in the other two zones therefore keep running.

"They stop until the failed zone returns" is wrong because the zones do not depend on each other for power, cooling, or networking. "They fail over to the paired region automatically" is wrong because the other zones keep working, and a region pair is not an automatic failover: pairing alone gives no automatic availability, recovery, or failover, so you plan those yourself. "They switch to read-only mode" is wrong because Azure does not change a running instance to read-only when a neighboring zone fails.

[Describe Azure physical infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/5-describe-azure-physical-infrastructure)
</details>

## Question #14

You configure horizontal scaling for a web app that runs on Azure virtual machines in one datacenter. Which outcome does this provide?

- **A.** Uptime through a datacenter outage
- **B.** Lower latency for distant users
- **C.** The ability to add or remove VM instances
- **D.** A guaranteed uptime percentage

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Scalability is the ability to adjust resources to meet demand, and horizontal scaling does it by adding or subtracting the number of resources. When demand jumps, you can scale out with more virtual machines; when demand drops, you can scale in. The outcome is the ability to add or remove virtual machines as demand changes, so the app can handle peaks and you stop paying for resources you no longer need.

"Uptime through a datacenter outage" needs resources in separate datacenters, such as availability zones; extra virtual machines in the same datacenter go down with it. "Lower latency for distant users" comes from global reach, placing services in regions closer to users, and scaling in one datacenter does not move the app. "A guaranteed uptime percentage" is set by the service-level agreement (SLA) of an Azure service, not by how you scale your app.

[Describe the benefits of high availability and scalability in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/2-high-availability-scalability-cloud)
</details>

## Question #15

Before you choose Azure services for a payroll app, you need to know how much uptime Microsoft commits to for each service. Where should you look?

- **A.** The Azure pricing calculator
- **B.** Azure Service Health
- **C.** Each service's SLA
- **D.** The Service Trust Portal

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Each service's SLA is where Microsoft states its uptime commitment. Azure gives uptime guarantees that depend on the service, and those guarantees are part of the service-level agreements (SLAs), so you read the SLA of each candidate service to see the uptime Microsoft commits to for that service.

"The Azure pricing calculator" gives an estimated cost for provisioning resources in Azure; it shows prices, not uptime commitments. "Azure Service Health" shows outages, planned maintenance, and health advisories for the services and regions you already use, which is current health rather than a guarantee. "The Service Trust Portal" gives access to content about Microsoft security, privacy, and compliance practices, not to uptime figures.

[Describe the benefits of high availability and scalability in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/2-high-availability-scalability-cloud)
</details>

## Question #16

Your company requires platform as a service (PaaS) offerings for a new web API and its relational database. Which two services should you use? Each correct answer presents part of the solution.

- **A.** Azure Virtual Machines
- **B.** Azure App Service
- **C.** SQL Server on a virtual machine
- **D.** Azure SQL Database

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Azure App Service runs web applications, mobile back ends, and RESTful APIs without you managing the underlying infrastructure, so it can host the web API as PaaS. Azure SQL Database is a fully managed PaaS database engine: Microsoft handles all patching and updating of the SQL and operating system code, so it can hold the relational database.

"Azure Virtual Machines" run virtualized servers as infrastructure as a service (IaaS), and you still manage patching, updates, and configuration inside the VM. "SQL Server on a virtual machine" is also IaaS: when you install a SQL database on a virtual machine, you are responsible for the database patches and updates yourself.

[Describe Platform as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/3-describe-platform-service)
</details>

## Question #17

Select the answer that correctly completes the sentence. You move a customer orders database from a virtual machine to Azure SQL Database, and your team remains responsible for ____.

- **A.** patching the database engine
- **B.** updating the operating system
- **C.** controlling access to the data
- **D.** replacing failed server disks

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure SQL Database is platform as a service (PaaS). In PaaS you focus on your application code, data, and access controls, so after the move your team still decides who can reach the orders data and controls access to it.

"patching the database engine" moves to Microsoft, because Azure SQL Database handles upgrading, patching, backups, and monitoring without user involvement. "updating the operating system" moves too: Microsoft handles the patching and updating of the SQL and operating system code. "replacing failed server disks" is physical hardware work, and in PaaS the cloud provider maintains the physical infrastructure.

[Describe Platform as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/3-describe-platform-service)
</details>

## Question #18

Your nonprofit is moving its event sign-up website to Azure. The plan allows platform as a service (PaaS) and no infrastructure as a service (IaaS). Which deployment fits?

- **A.** App Service with Azure Dedicated Host
- **B.** Azure Dedicated Host with managed disks
- **C.** App Service with a storage account
- **D.** Virtual Machine Scale Sets with a storage account

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

App Service with a storage account fits the plan. Azure App Service runs web applications without you managing the underlying infrastructure, and Azure Storage is managed: Azure handles hardware maintenance, updates, and critical issues for you. Both are platform services, so the sign-up site and its files need no IaaS.

"App Service with Azure Dedicated Host" breaks the plan, because a dedicated host is a physical server that hosts virtual machines, and virtual machines are IaaS. "Azure Dedicated Host with managed disks" is also ruled out, because the dedicated host alone is a physical server for virtual machines, and managed disks are block-level storage volumes for Azure VMs. "Virtual Machine Scale Sets with a storage account" keeps the storage managed, but a scale set is a group of load balanced virtual machines, where you still manage patching and configuration inside each VM.

[Describe Platform as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/3-describe-platform-service)
</details>

## Question #19

Your data team wants to build its own sales forecasting app on analytics tools that the provider maintains, with no operating systems to patch. Which cloud service type fits?

- **A.** Infrastructure as a service (IaaS)
- **B.** Software as a service (SaaS)
- **C.** Platform as a service (PaaS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

PaaS fits: tools provided as a service with PaaS let teams analyze and mine their data, find insights and patterns, and predict outcomes, and PaaS gives developers a framework to build their own cloud applications on. The provider maintains the operating systems, middleware, development tools, and analytics services, so the team builds its forecasting app without patching operating systems.

"Infrastructure as a service (IaaS)" leaves operating system installation, configuration, and maintenance with you, which is the patching the team wants to avoid. "Software as a service (SaaS)" means renting or using a fully developed application, such as email or finance software, so the team would use a finished product built by the provider rather than build and run its own forecasting app.

[Describe Platform as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/3-describe-platform-service)
</details>

## Question #20

Your company already runs virtual machines and databases in the cloud. It now wants cloud offerings that go beyond common IT infrastructure. Which two offerings fit this goal? Each correct answer presents a complete solution.

- **A.** Internet of Things (IoT)
- **B.** Virtual networking
- **C.** Machine learning (ML)
- **D.** Data storage

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Microsoft Learn describes cloud computing as the delivery of common IT infrastructure, such as virtual machines, storage, databases, and networking, and adds that cloud services also expand traditional IT offerings to include Internet of Things (IoT), machine learning (ML), and artificial intelligence (AI). Internet of Things (IoT) and Machine learning (ML) are therefore the two offerings that take the company past the infrastructure it already uses.

Virtual networking is part of the common IT infrastructure that cloud computing delivers, listed by Learn next to virtual machines and databases, so it doesn't go beyond infrastructure. Data storage belongs to the same group: Learn names storage as common IT infrastructure, not as one of the expanded offerings.

[What is cloud computing](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/3-what-cloud-compute)
</details>

## Question #21

Your team moves a reporting database from SQL Server on an Azure VM to a managed cloud SQL database. Which task does your team stop doing?

- **A.** Loading new report data
- **B.** Applying database patches and updates
- **C.** Granting access to the right users
- **D.** Approving devices that can connect

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

With a managed cloud SQL database, the cloud provider is responsible for maintaining the actual database. While SQL Server ran on the team's own virtual machine, the team was responsible for database patches and updates, so applying database patches and updates is the task that moves to the provider.

Loading new report data stays with the team, because even with a managed database the customer is still responsible for the data that gets ingested into it. Granting access to the right users stays too: the consumer is responsible for access security and gives access only to those who need it. Approving devices that can connect also stays, since the customer is always responsible for the devices that are allowed to connect to its cloud.

[Describe the shared responsibility model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/4-describe-shared-responsibility-model)
</details>

## Question #22

Your company runs a private cloud in its own datacenter and is evaluating a hybrid cloud. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. In a hybrid cloud, public cloud resources can handle a temporary surge in private cloud demand.
2. A hybrid cloud offers less flexibility than a public cloud or a private cloud alone.
3. With a hybrid cloud, you decide which applications run in your private or public cloud.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"In a hybrid cloud, public cloud resources can handle a temporary surge in private cloud demand." is Yes: a hybrid cloud can let a private cloud surge for increased, temporary demand by deploying public cloud resources. "With a hybrid cloud, you decide which applications run in your private or public cloud." is Yes: in a hybrid cloud you determine where to run your applications, choosing which services stay in the public cloud and which go to the private cloud infrastructure.

"A hybrid cloud offers less flexibility than a public cloud or a private cloud alone." is No: Microsoft's comparison of the cloud models says the hybrid cloud provides the most flexibility, because it uses both public and private clouds in one inter-connected environment.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #23

Your company sizes its on-premises datacenter a year in advance. What happens if the company overestimates the capacity it needs?

- **A.** It must order extra hardware and cooling
- **B.** Its applications suffer degraded performance
- **C.** It overspends on hardware that sits idle

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

With a traditional datacenter, you estimate future resource needs in advance, and if you overestimate, you overspend on infrastructure that sits idle. That is why "It overspends on hardware that sits idle" is the result here. In the cloud you can avoid the problem by adjusting resources to match actual demand, scaling down or removing what is unused, and paying only for what you use.

"Its applications suffer degraded performance" is what happens when the company underestimates capacity and demand outgrows the hardware it bought. "It must order extra hardware and cooling" is also tied to an underestimate: Learn says fixing that problem means ordering, installing, and provisioning additional hardware, power, and cooling.

[Describe the consumption-based model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/6-describe-consumption-based-model)
</details>

## Question #24

Your team plans to run a nightly cleanup job with Azure Functions. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A function needs a virtual machine that you keep running so it can respond to events.
2. With the Azure Functions Consumption plan, you pay for compute only while your functions run.
3. Paying for serverless compute as you use it makes the cost an operational expense.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-A

"With the Azure Functions Consumption plan, you pay for compute only while your functions run." is Yes: Azure Functions runs your code when it's triggered and deallocates resources when the function finishes, and on the Consumption plan you pay for compute resources only when your functions are running. "Paying for serverless compute as you use it makes the cost an operational expense." is Yes: because you pay for cloud services as you consume them, the cost is classified as an operational expense (OpEx), which is the consumption-based model.

"A function needs a virtual machine that you keep running so it can respond to events." is No: Azure Functions is a serverless compute option that doesn't require maintaining virtual machines, and an event wakes the function, so no resources have to stay provisioned between events.

[Describe Azure functions](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/6-functions/)
</details>

## Question #25

A parking app sends payment notifications in unpredictable bursts, and you plan to process them with Azure Functions on a serverless hosting plan. Which two statements describe how Functions handles this workload? Each correct answer presents part of the solution.

- **A.** Instances can be added as events increase
- **B.** You patch the VM that runs the code
- **C.** A new message can start the code
- **D.** You set a fixed number of instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Azure Functions runs code in response to events such as an HTTP request, a timer, or a message from another Azure service, so a new message can start the code. On a serverless hosting plan such as the Consumption plan, Functions scales automatically based on demand and can add and remove instances as events come in, so instances can be added as events increase during a burst.

"You patch the VM that runs the code" is wrong because Azure Functions is a serverless compute option that doesn't require maintaining virtual machines or containers. "You set a fixed number of instances" is wrong because on a serverless hosting plan the platform manages the instance count for you as the event load changes, which is why Functions suits variable demand.

[Describe Azure functions](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/6-functions/)
</details>

## Question #26

An earthquake takes an entire Azure region offline, but your company's app keeps running from another region. Which cloud benefit does this situation show?

- **A.** Performance predictability
- **B.** Reliability
- **C.** Scalability
- **D.** Governance

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Reliability means that a system can recover from failures and keep working. The cloud's decentralized design lets you deploy resources in regions around the world, so even if one region has a catastrophic event, other regions are still up and running, which is what keeps the app available here.

Performance predictability is about predicting the resources needed to give customers a good experience, with tools such as autoscaling and load balancing, so it doesn't describe surviving the loss of a region. Scalability is the ability to adjust resources to meet demand, such as adding resources during peak traffic. Governance uses tools such as templates and auditing to keep deployed resources within technical standards and regulatory requirements.

[Describe the benefits of reliability and predictability in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/3-reliability-predictability-cloud)
</details>

## Question #27

Your company moves its workloads to infrastructure as a service (IaaS). Match each task to the party responsible for it. Each value may be used once, more than once, or not at all.

1. Physical security of the datacenter
2. The datacenter's connection to the internet
3. Installing and patching the guest operating systems of your VMs
4. Configuring the network settings of your VMs

- **A.** The cloud provider
- **B.** Your company
- **C.** Shared equally by both

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B, 4-B

The cloud provider handles "Physical security of the datacenter" and "The datacenter's connection to the internet": in IaaS the provider is responsible for maintaining the hardware, network connectivity to the internet, and physical security. Your company handles "Installing and patching the guest operating systems of your VMs" and "Configuring the network settings of your VMs", because in IaaS you're responsible for everything else, including operating system installation, configuration, and maintenance, and network configuration.

The common mistake is to give all networking to the provider: the provider supplies the datacenter's internet connection, but configuring the network for your workloads is your job. Shared equally by both fits none of these tasks: in IaaS each one sits with a single party, and IaaS places the most responsibility on the customer.

[Describe Infrastructure as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/2-describe-infrastructure-service)
</details>

## Question #28

Select the answer that correctly completes the sentence.
A hospital that moves its on-premises servers to cloud resources set up like its current datacenter, with minimal redesign, is using ____.

- **A.** platform as a service (PaaS)
- **B.** infrastructure as a service (IaaS)
- **C.** software as a service (SaaS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Microsoft lists lift-and-shift migration among the common scenarios for IaaS: you set up cloud resources similar to your on-premises datacenter and then move your workloads to the IaaS infrastructure. IaaS keeps the operating system, network configuration, and storage configuration in the hospital's hands, so its servers can move with minimal redesign.

Platform as a service (PaaS) doesn't fit, because the provider maintains the operating systems and middleware and you focus on your application code, so the hospital couldn't rebuild its servers as they are. Software as a service (SaaS) means renting a fully developed application, so there is nothing of the hospital's own servers to move into it.

[Describe Infrastructure as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/2-describe-infrastructure-service)
</details>

## Question #29

Your company runs workloads on IaaS, PaaS, and SaaS services in Azure. Which two items does Microsoft manage in all three service types? Each correct answer presents a complete solution.

- **A.** Host server hardware
- **B.** Guest operating system updates on your virtual machines
- **C.** Employees' laptops and phones
- **D.** Datacenter network hardware
- **E.** Network security rules

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Under the shared responsibility model, the cloud provider is always responsible for the physical datacenter, the physical network, and the physical hosts, whichever service type you use. Host server hardware is the physical hosts and datacenter network hardware is the physical network, so Microsoft manages both in IaaS, PaaS, and SaaS alike.

Guest operating system updates on your virtual machines depend on the service type: in IaaS you remain responsible for your virtual machines' operating systems, while in PaaS the provider maintains them. Employees' laptops and phones are devices allowed to connect to your cloud; Microsoft does not manage them in IaaS or PaaS, and in SaaS it can only offer some device management capabilities while you stay responsible for endpoint protection and compliance. Network security rules are network controls, another item whose owner depends on the service model; in IaaS you configure them yourself.

[Describe the shared responsibility model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/4-describe-shared-responsibility-model)
</details>

## Question #30

Your company must handle physical security, power, server hardware, and operating system patching itself. Which environment matches this division of responsibility?

- **A.** Infrastructure as a service (IaaS)
- **B.** Platform as a service (PaaS)
- **C.** On-premises datacenter
- **D.** Software as a service (SaaS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

With an on-premises datacenter, you're responsible for everything: your team maintains the physical space and its security, maintains or replaces the servers, and keeps all systems patched. Of the four choices, it is the one where your company also handles physical security, power, and server hardware; moving to the cloud shifts part of this to the provider.

Infrastructure as a service (IaaS) hands physical security, power, cooling, and network connectivity to the cloud provider, although you still maintain the operating systems of your virtual machines. Platform as a service (PaaS) goes further, because the provider also maintains the operating systems, so you don't patch them. Software as a service (SaaS) places most of the responsibility with the provider.

[Describe the shared responsibility model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/4-describe-shared-responsibility-model)
</details>

## Question #31

Your company is comparing cloud deployment models before a migration. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. In a public cloud, a third-party provider builds, controls, and maintains the underlying infrastructure.
2. A public cloud is reserved exclusively for a single organization.
3. With a public cloud, you can scale up without a capital expenditure on new hardware.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"In a public cloud, a third-party provider builds, controls, and maintains the underlying infrastructure." Yes: Microsoft describes a public cloud as one that a third-party cloud provider builds, controls, and maintains. "With a public cloud, you can scale up without a capital expenditure on new hardware." Yes: a public cloud has no capital expenditures to scale up, and you pay only for what you use.

"A public cloud is reserved exclusively for a single organization." No: anyone who wants to purchase cloud services can access and use public cloud resources. That general public availability is the key difference from a private cloud, which is a cloud environment used by a single entity.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #32

Your university's enrollment site is busy one week each term and quiet otherwise. Which approach avoids paying for idle capacity while still meeting peak demand?

- **A.** Running peak capacity all year
- **B.** Buying extra servers in advance
- **C.** Scaling out for the peak, then back in
- **D.** Moving the site to a private cloud

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Cloud computing follows a consumption-based model: you pay for the resources you use and release them when you're done. Scaling out for the peak, then back in means you add capacity during peak demand and remove it when traffic subsides, so you pay for the extra capacity during the busy week alone.

Running peak capacity all year means paying for idle capacity for most of the term, which the cloud model lets you avoid. Buying extra servers in advance is up-front capital expenditure, and outside the busy week that hardware sits idle. Moving the site to a private cloud gives more control but comes with greater cost and fewer of the benefits of a public cloud, such as paying only for what you use.

[Describe the consumption-based model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/6-describe-consumption-based-model)
</details>

## Question #33

Your online store must keep response times steady when visitor numbers rise and fall without warning. Which two cloud capabilities help with this? Each correct answer presents part of the solution.

- **A.** Deployment templates
- **B.** Autoscaling
- **C.** Azure pricing calculator
- **D.** Load balancing

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Keeping response times steady as demand changes is performance predictability, and autoscaling and load balancing are cloud concepts that support it. Autoscaling deploys additional resources when demand suddenly grows and scales back when it drops. Load balancing redirects part of the traffic from an overloaded area to less stressed areas.

Deployment templates help make sure that deployed resources meet your technical standards and regulatory requirements, which is a governance benefit, not a response to changing traffic. The Azure pricing calculator gives an estimate of potential cloud spend, so it supports cost predictability rather than performance.

[Describe the benefits of reliability and predictability in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/3-reliability-predictability-cloud)
</details>

## Question #34

You are listing security benefits of moving your public website to the cloud. Which attack are cloud providers typically well equipped to handle?

- **A.** Compromised user accounts
- **B.** Malware on employee laptops
- **C.** Phishing of staff passwords
- **D.** Distributed denial of service (DDoS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Cloud providers are typically well suited to handle distributed denial of service (DDoS) attacks, which makes your network more robust and secure. A DDoS attack tries to exhaust an application's resources so legitimate users can't reach it, and a public website is a typical target because it's reachable from the internet.

Compromised user accounts stay your concern in the cloud, because you're always responsible for the accounts and identities in your environment. Malware on employee laptops is also yours, since the devices allowed to connect to your cloud stay with you. Phishing of staff passwords targets your people and their sign-ins, which fall under the accounts and identities you manage, so moving the website doesn't hand it to the provider.

[Describe the benefits of security and governance in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/4-security-governance-cloud)
</details>

## Question #35

Select the answer that correctly completes the sentence. Your developers want built-in software components with support for scaling and high availability, so the best service type for their new loyalty app is ____.

- **A.** infrastructure as a service (IaaS)
- **B.** platform as a service (PaaS)
- **C.** software as a service (SaaS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Platform as a service (PaaS) provides a development framework that developers build on to create or customize cloud-based applications. They use built-in software components, and the platform supports cloud features such as scalability and high availability, which reduces the amount of code they must write.

Infrastructure as a service (IaaS) rents the hardware and leaves the operating systems, patching, and configuration to you, so the team would have to build and run the platform itself. Software as a service (SaaS) rents a fully developed application; it is the least flexible model, so it suits using a finished app rather than building a new one.

[Describe Platform as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/3-describe-platform-service)
</details>

## Question #36

Match each need to the cloud service type that fits it best. Each value may be used once, more than once, or not at all.

1. Give the finance team a ready-made app for submitting and approving expense claims
2. Move existing servers to the cloud and keep full control of their operating systems
3. Give staff hosted email and messaging without running any servers
4. Deploy your own app code without licensing or patching the operating system

- **A.** Infrastructure as a service (IaaS)
- **B.** Platform as a service (PaaS)
- **C.** Software as a service (SaaS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-C, 2-A, 3-C, 4-B

Software as a service (SaaS) fits "Give the finance team a ready-made app for submitting and approving expense claims" and "Give staff hosted email and messaging without running any servers": finance and expense tracking and email and messaging are common SaaS scenarios, where you rent a fully developed application. Infrastructure as a service (IaaS) fits "Move existing servers to the cloud and keep full control of their operating systems", a lift-and-shift migration with the most control. Platform as a service (PaaS) fits "Deploy your own app code without licensing or patching the operating system", because the provider maintains the operating systems.

The common mistake is to pick PaaS for the email need because you don't manage the servers either way. PaaS is a platform to build on; when the need is a finished application, SaaS is the fit.

[Describe Software as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/4-describe-software-service)
</details>

## Question #37

Select the answer that correctly completes the sentence. Because cloud computing delivers services over the internet, a company can expand its IT footprint rapidly without ____.

- **A.** paying for the capacity it uses
- **B.** building a new datacenter
- **C.** managing its data and accounts

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Cloud computing is the delivery of computing services, such as virtual machines, storage, databases, and networking, over the internet, so it isn't constrained by physical infrastructure the way a traditional datacenter is. If you need to increase your IT infrastructure rapidly, you don't have to wait to build a new datacenter, so building a new datacenter is the step the cloud lets a company skip.

Paying for the capacity it uses still applies: under the consumption-based model you pay for the IT resources you use, and nothing more. Managing its data and accounts still applies too: under the shared responsibility model you are always responsible for the information and data stored in the cloud and for the accounts and identities in your environment.

[What is cloud computing](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/3-what-cloud-compute)
</details>

## Question #38

Your company moves payroll to a software as a service (SaaS) app. Which two items stay your company's responsibility?

- **A.** Employee data stored in the app
- **B.** Patching the operating system that hosts the SaaS app
- **C.** User accounts and identities
- **D.** Network hardware in the provider's datacenter

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Under the shared responsibility model, you are always responsible for the information and data stored in the cloud and for the accounts and identities of the people, services, and devices in your environment, whatever the service type. So employee data stored in the app and user accounts and identities stay with your company even in SaaS.

Patching the operating system that hosts the SaaS app belongs to the provider in SaaS, which places most of the responsibility with the cloud provider and takes care of patches and maintenance automatically. Network hardware in the provider's datacenter is part of the physical network, which the cloud provider is always responsible for, together with power, cooling, and network connectivity.

[Describe the shared responsibility model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/4-describe-shared-responsibility-model)
</details>

## Question #39

Your company keeps its inventory system on its own servers and is considering a hybrid cloud. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A hybrid cloud combines public cloud and private cloud resources in one connected environment.
2. Moving to a hybrid cloud requires the company to shut down its private cloud first.
3. A hybrid cloud can provide an extra layer of security for the company.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"A hybrid cloud combines public cloud and private cloud resources in one connected environment." Yes: Microsoft defines a hybrid cloud as one inter-connected environment that uses both public and private clouds. "A hybrid cloud can provide an extra layer of security for the company." Yes: Microsoft notes that a hybrid cloud can add a layer of security, because users choose which services stay in the private cloud and which go to the public cloud.

"Moving to a hybrid cloud requires the company to shut down its private cloud first." No: the private cloud is one of the two parts of a hybrid cloud, so the company keeps it and chooses which services stay in the public cloud and which it deploys to its private cloud infrastructure.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #40

You need the cloud model that gives the most flexibility over where each application runs. Which model fits?

- **A.** Public cloud
- **B.** Private cloud
- **C.** Hybrid cloud

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A hybrid cloud uses both public and private clouds in one inter-connected environment, and Microsoft's comparison of the cloud models says it provides the most flexibility: you determine where to run your applications, choosing which services stay in the public cloud and which go to your private cloud infrastructure.

Public cloud has no capital expenditures to scale up, but your applications run on the third-party provider's infrastructure and you don't have complete control over resources and security. Private cloud gives you much greater control over resources and security, but it is used by a single entity, comes with greater cost, and, when you run it yourself, needs hardware purchased for startup and maintenance.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #41

Cloud providers use a pay-as-you-go pricing model. Which benefit does this model give a customer?

- **A.** Fixed charges regardless of usage
- **B.** Ownership of the underlying hardware
- **C.** Planning and managing operating costs
- **D.** Capacity purchased before demand grows

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Planning and managing operating costs is a benefit Microsoft names for pay-as-you-go pricing, where you typically pay only for the services you consume. The model also helps you run infrastructure more efficiently and scale as workload needs change. Because you pay for cloud services as you consume them, cloud spending is classified as an operational expense.

Fixed charges regardless of usage is wrong because you pay for the IT resources you use and nothing more, so charges follow usage. Ownership of the underlying hardware stays with the provider, which maintains the power, cooling, hardware, and networking while you rent compute and storage. Capacity purchased before demand grows is the traditional datacenter approach; the consumption-based model removes the need to purchase capacity that may go underutilized.

[Describe the consumption-based model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/6-describe-consumption-based-model)
</details>

## Question #42

Your finance team wants to forecast next year's Azure spend. Which two actions support cost predictability?

- **A.** Track resource use in real time
- **B.** Add load balancing between servers
- **C.** Use the Azure pricing calculator
- **D.** Turn on autoscaling

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Cost predictability is about predicting or forecasting the cost of cloud spend. Microsoft lists tracking your resource use in real time, monitoring resources for efficient use, and applying data analytics to find patterns and trends, and it names the Azure pricing calculator as a tool to estimate potential cloud spend. Track resource use in real time and use the Azure pricing calculator both serve that goal.

Add load balancing between servers redirects some of the overload to less stressed areas. Turn on autoscaling deploys extra resources when demand rises and scales back when it drops, so it changes what you run with demand instead of forecasting what you will spend. Microsoft lists autoscaling and load balancing, with high availability, as concepts that support performance predictability, which is about planning the resources that keep your customers' experience good.

[Describe the benefits of reliability and predictability in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/3-reliability-predictability-cloud)
</details>

## Question #43

Your company is starting on Azure. When should it establish governance to keep resources updated, secure, and well managed?

- **A.** Early in its adoption
- **B.** When production workloads launch
- **C.** Once a cost baseline exists
- **D.** After the first compliance audit

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Early in its adoption is the right time: Microsoft advises that by establishing a good governance footprint early, you can keep your cloud footprint updated, secure, and well managed. Tools such as templates then help make sure that deployed resources meet your technical standards and regulatory requirements from the start.

When production workloads launch is later than that advice, because Microsoft's point is to put governance in place early in adoption and not to wait for a milestone such as a launch. Once a cost baseline exists also ties governance to a later milestone, and governance covers security and standards as well as cost. After the first compliance audit gets the order backward: cloud-based auditing flags resources that are out of compliance with your baseline, so the baseline has to be in place first.

[Describe the benefits of security and governance in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/4-security-governance-cloud)
</details>

## Question #44

Your company runs a private cloud on servers it owns and plans to add Azure resources. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Connecting your private cloud to public cloud resources in Azure forms a hybrid cloud.
2. Extending your private cloud into Azure means moving your own physical servers into Azure datacenters.
3. Azure Arc can help manage a hybrid setup that includes a private cloud in your datacenter.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Connecting your private cloud to public cloud resources in Azure forms a hybrid cloud." Yes: Microsoft describes a hybrid cloud as public and private clouds used together in one inter-connected environment. "Azure Arc can help manage a hybrid setup that includes a private cloud in your datacenter." Yes: Azure Arc helps manage a public cloud on Azure, a private cloud in your datacenter, a hybrid configuration, or a multicloud environment.

"Extending your private cloud into Azure means moving your own physical servers into Azure datacenters." No: the cloud provider builds and runs the public cloud's hardware, and you rent its compute power and storage instead of bringing your own servers. You extend a private cloud by deploying public cloud resources and connecting them to it, while your own servers stay where they are.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #45

Your organization plans to build a private cloud. Which two hosting locations can it use? Each correct answer presents a complete solution.

- **A.** Its own on-site datacenter
- **B.** Shared infrastructure open to unrelated customers
- **C.** A dedicated third-party datacenter
- **D.** Multiple public cloud providers

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

A private cloud is a cloud environment used by a single entity, keeping resources dedicated to one organization. Microsoft notes that it may be hosted from your on-site datacenter or in a dedicated datacenter offsite, potentially even run by a third party, so its own on-site datacenter and a dedicated third-party datacenter both work.

Shared infrastructure open to unrelated customers is the public cloud model, where anyone that wants to purchase cloud services can access and use resources, so it is not dedicated to one organization. Multiple public cloud providers describe a multicloud scenario, in which you use multiple public cloud providers, and that is not a dedicated environment for one organization either.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #46

After an acquisition, your company runs apps in Azure and in another provider's public cloud. Which cloud model is this?

- **A.** Hybrid cloud
- **B.** Multicloud
- **C.** Private cloud

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Multicloud means you use more than one public cloud provider, for example to get features from each of them or while moving from one provider to another. Your company now deals with two public cloud providers and must manage resources and security in both environments.

Hybrid cloud needs a private cloud connected to public cloud resources, and no private cloud is part of this setup. Private cloud is a cloud environment used by a single entity, while both platforms here are public clouds that anyone can buy services from.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #47

Select the answer that correctly completes the sentence. After your company moves every workload and all its data to the public cloud, it can ____.

- **A.** shift IT spending to CapEx
- **B.** retire its own datacenter
- **C.** hand all security duties to Microsoft
- **D.** stop all usage-based charges

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Retire its own datacenter is right because nothing is left to host there: in the public cloud you rent compute power and storage instead of buying and maintaining your own datacenter infrastructure, and the provider maintains the power, cooling, hardware, and networking.

Shift IT spending to CapEx is wrong because you pay for cloud services as you consume them, so cloud computing is classified as an operational expense (OpEx); CapEx is up-front spending on servers and datacenter space. Hand all security duties to Microsoft is wrong because you always remain responsible for your data, the devices that connect to your cloud, and the accounts and identities in your environment. Stop all usage-based charges is wrong because cloud providers use a pay-as-you-go pricing model and charge for the services you consume.

[Describe the consumption-based model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/6-describe-consumption-based-model)
</details>

## Question #48

You run an analytics VM for two weeks annually, then delete it. Why is an Azure reservation a poor fit?

- **A.** It covers storage costs only
- **B.** It shuts down idle VMs
- **C.** It requires a one- or three-year term
- **D.** It adds fees to monthly payments

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An Azure reservation gives a discount in exchange for committing to a one-year or three-year plan, and Microsoft advises basing purchases on your consistent base usage. A VM that runs for two weeks annually and is then deleted has no steady usage for the commitment to cover, so pay-as-you-go suits it better. A reservation changes billing only, so it also does not reduce the work of managing the VM.

"It covers storage costs only" is wrong: a Reserved Virtual Machine Instance covers virtual machine compute costs and doesn't cover storage charges. "It shuts down idle VMs" is wrong because reservations provide a billing discount and don't affect the runtime state of your resources. "It adds fees to monthly payments" is wrong because paying monthly costs the same in total as paying up front, with no extra fees.

[What are Azure Reservations? - Microsoft Cost Management](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations)
</details>

## Question #49

Which two cloud features help keep resources in line with technical standards and regulations?

- **A.** Templates for deploying resources
- **B.** Pay-as-you-go billing
- **C.** Auditing that flags noncompliant resources
- **D.** Automatic scale-out under load

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Templates help ensure that deployed resources meet your technical standards and regulatory requirements, and as standards change you can update resources at scale. Cloud-based auditing flags resources that are out of compliance with your baseline and provides mitigation strategies. Together they keep both new and existing resources in line.

Pay-as-you-go billing is a pricing model in which you pay only for the services you consume; it controls cost and checks nothing against your standards. Automatic scale-out under load adds resources when demand increases, which helps performance but does not test resources for compliance.

[Describe the benefits of security and governance in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/4-security-governance-cloud)
</details>

## Question #50

In platform as a service (PaaS), how much of the workload do you manage compared with IaaS and SaaS?

- **A.** More than IaaS, more than SaaS
- **B.** More than IaaS, less than SaaS
- **C.** Less than IaaS, more than SaaS
- **D.** Less than IaaS, less than SaaS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Platform as a service (PaaS) is a middle ground between renting space in a datacenter (IaaS) and paying for a complete, deployed solution (SaaS), so "Less than IaaS, more than SaaS" is right. In IaaS you manage most of the workload stack, including operating systems and patching. In PaaS the provider also manages the operating systems, middleware, and runtimes, and you focus on your application code, data, and access controls. In SaaS the provider manages almost all of the application stack, and you mainly manage your data, identity and access settings, and devices.

"More than IaaS, more than SaaS" and "More than IaaS, less than SaaS" are wrong because IaaS already leaves you the largest share of the three types to manage, and PaaS takes the operating system and platform off your hands. "Less than IaaS, less than SaaS" is wrong because SaaS leaves you the least to manage: you're essentially renting a fully developed application, while in PaaS you still build and run your own code.

[Describe Platform as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/3-describe-platform-service)
</details>

## Question #51

Your organization is moving some apps to IaaS and others to PaaS or SaaS. Match each item to the party responsible for it under the shared responsibility model. Each value may be used once, more than once, or not at all.

1. The operating systems your workloads run on
2. The physical hosts in Microsoft datacenters
3. The network controls around your workloads
4. The data your users store in the cloud

- **A.** The cloud provider
- **B.** The customer
- **C.** Depends on the service type

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-C, 2-A, 3-C, 4-B

The cloud provider fits "The physical hosts in Microsoft datacenters": the provider is always responsible for the physical datacenter, the physical network, and the physical hosts. The customer fits "The data your users store in the cloud": you always stay responsible for the information and data stored in the cloud. "Depends on the service type" fits "The operating systems your workloads run on" and "The network controls around your workloads": Microsoft lists operating systems, network controls, applications, and identity and access as items whose owner your service model determines. In IaaS you keep your virtual machines' operating systems and network configuration, while in PaaS the provider maintains the operating systems.

The common mistake is to treat the operating system as fixed to one party. Its owner moves with the service type, unlike the physical hosts, which stay with the provider, and the data, which stays with you.

[Describe the shared responsibility model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/4-describe-shared-responsibility-model)
</details>

## Question #52

Your organization is weighing a private cloud for its patient records systems. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A private cloud can deliver IT services over the internet to the one organization it serves.
2. A private cloud must run in a datacenter that the organization itself owns and operates.
3. In a private cloud, any customer who wants to buy cloud services can use the resources.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"A private cloud can deliver IT services over the internet to the one organization it serves." Yes: Microsoft describes a private cloud as delivering IT services over the internet while keeping resources dedicated to one organization, so it does not have to be cut off from the internet.

"A private cloud must run in a datacenter that the organization itself owns and operates." No: a private cloud may be hosted in your on-site datacenter or in a dedicated datacenter offsite, potentially even by a third party. "In a private cloud, any customer who wants to buy cloud services can use the resources." No: that describes a public cloud. A private cloud is a cloud environment used by a single entity.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #53

You are choosing a cloud model for a workload with strict security rules. Which two traits apply to a traditional private cloud? Each correct answer presents a complete solution.

- **A.** No hardware purchases to scale up
- **B.** Full control of resources and security
- **C.** Paying only for what you use
- **D.** Data not collocated with other tenants

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Microsoft's comparison of cloud models lists both traits for a private cloud: you have complete control over resources and security, and data isn't collocated with other tenants' data. Both follow from a private cloud being a cloud environment used by a single entity, so full control of resources and security and data not collocated with other tenants are the two answers.

No hardware purchases to scale up is a public cloud trait; the traditional private cloud model lists hardware that must be purchased for startup and maintenance. Paying only for what you use is also listed for the public cloud, where a third-party provider owns the hardware; a private cloud comes with greater cost and fewer of the benefits of a public cloud deployment.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #54

Your company already runs its workloads on VMware in a private cloud. What does Azure VMware Solution let it do?

- **A.** Manage them in place from Azure
- **B.** Stream them to users as desktops
- **C.** Run those workloads in Azure
- **D.** Ship their data on a storage device

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure VMware Solution is for an organization already established with VMware in a private cloud that wants to move to a public or hybrid cloud. It lets you run your VMware workloads in Azure with seamless integration and scalability, so the answer is run those workloads in Azure.

Manage them in place from Azure describes Azure Arc, a set of technologies that helps manage environments such as a private cloud in your own datacenter, without running them in Azure. Stream them to users as desktops describes Azure Virtual Desktop, a desktop and application virtualization service. Ship their data on a storage device describes Azure Data Box, a physical migration service that transfers large amounts of data, not running VMware workloads.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #55

Select the answer that correctly completes the sentence. When your analytics team runs a reporting job in Azure for one week each quarter and releases the resources afterward, the team pays ____.

- **A.** upfront for servers sized for peak demand
- **B.** for the resources consumed
- **C.** the same amount in weeks without jobs

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Cloud computing operates on a consumption-based model: you pay for the IT resources you use, and nothing more, and you release those resources when you are done. A job that runs one week each quarter is billed for the resources consumed during that week.

Upfront for servers sized for peak demand describes the traditional datacenter model, where you estimate future resource needs in advance and pay for hardware before you use it; the consumption-based model has no upfront costs for hardware or datacenter infrastructure. The same amount in weeks without jobs is wrong because the resources are released after the job, and you pay only for the resources you use.

[Describe the consumption-based model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/6-describe-consumption-based-model)
</details>

## Question #56

Your compute usage moves between VM sizes and App Service in several regions. Which option lowers prices in return for committing to a fixed hourly spend for one year?

- **A.** Azure Reservations
- **B.** Azure Spot Virtual Machines
- **C.** Azure savings plan for compute
- **D.** Azure Hybrid Benefit

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An Azure savings plan for compute is a commitment to an hourly spend amount on eligible compute services for one or three years. Instead of committing to a specific VM type, Azure automatically applies the best available price as usage occurs, which suits usage that moves between services and regions.

Azure Reservations also reduce cost for a one- or three-year term, but you commit to specific resources rather than an hourly spend. Azure Spot Virtual Machines use unused Azure capacity at lower prices, but Azure can evict them when it needs the capacity back, and they are not a commitment. Azure Hybrid Benefit can cover licensing costs; it is not a discount for committing to an hourly spend on compute.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #57

Your security team wants the cloud provider to be responsible for operating system patches and maintenance by design. Which two cloud service types meet this goal? Each correct answer presents a complete solution.

- **A.** Infrastructure as a service (IaaS)
- **B.** Platform as a service (PaaS)
- **C.** Software as a service (SaaS)
- **D.** A private cloud in your own datacenter

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

Microsoft's guidance is that if you want patches and maintenance taken care of automatically, platform as a service or software as a service deployments may be the best cloud strategies. In Platform as a service (PaaS) the provider maintains the operating systems, and in Software as a service (SaaS) it manages almost all of the application stack, including infrastructure, platform, and application maintenance.

Infrastructure as a service (IaaS) is the choice for maximum control of security: it provides physical resources but by design lets you manage the operating systems and installed software, including patches and maintenance. "A private cloud in your own datacenter" leaves hardware maintenance and updates to your organization.

[Describe the benefits of security and governance in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/4-security-governance-cloud)
</details>

## Question #58

Your sales team has no IT staff and needs email and calendars that take little technical knowledge to use. Which cloud service type fits best?

- **A.** Infrastructure as a service (IaaS)
- **B.** Platform as a service (PaaS)
- **C.** Software as a service (SaaS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Software as a service (SaaS) is the model where you rent a fully developed application, and email and messaging are common SaaS examples. SaaS may be the least flexible model, but it is the easiest to get up and running, it requires the least technical knowledge or expertise to fully employ, and it has the lowest operational overhead for customers, which suits a team with no IT staff.

Infrastructure as a service (IaaS) is the most flexible category, but you are responsible for operating system installation, configuration, and maintenance, which takes technical skill. Platform as a service (PaaS) gives developers a framework to build or customize applications, so it asks for more technical skill than a ready-made email and calendar service.

[Describe Software as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/4-describe-software-service)
</details>

## Question #59

Your company runs some workloads on IaaS, some on PaaS, and some on SaaS. Match each description to the cloud service type it describes. Each value may be used once, more than once, or not at all.

1. Of the three cloud service types, places the most responsibility on you
2. Splits responsibility about evenly between you and the provider
3. Of the three cloud service types, places the most responsibility on the provider
4. The provider manages the operating system, and you manage your app code and data

- **A.** Infrastructure as a service (IaaS)
- **B.** Platform as a service (PaaS)
- **C.** Software as a service (SaaS)
- **D.** On-premises datacenter

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-C, 4-B

Infrastructure as a service (IaaS) fits "Of the three cloud service types, places the most responsibility on you": IaaS places the most responsibility on the consumer, and the provider keeps physical security, power, and connectivity. Software as a service (SaaS) fits "Of the three cloud service types, places the most responsibility on the provider". Platform as a service (PaaS) fits "Splits responsibility about evenly between you and the provider", because PaaS rests in the middle, and also "The provider manages the operating system, and you manage your app code and data", because in PaaS the provider runs operating systems and runtimes while you focus on code and data.

On-premises datacenter fits no description: it is not a cloud service type, and on premises you are responsible for everything. A common mistake is SaaS for the operating system description, but in SaaS you mainly manage data, identity and access, and devices, not app code.

[Describe the shared responsibility model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/4-describe-shared-responsibility-model)
</details>

## Question #60

A government agency plans to run a self-managed private cloud on hardware in its own datacenter. Which two statements describe this choice? Each correct answer presents a complete solution.

- **A.** It must provide the hardware itself
- **B.** Costs follow usage with no capital spend
- **C.** It maintains and updates the hardware
- **D.** Other tenants share the same hardware

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Microsoft's comparison of cloud models lists two hardware duties for a private cloud: the hardware must be purchased for startup and maintenance, and the organization is responsible for hardware maintenance and updates. Because the agency runs the cloud itself in its own datacenter, it must provide the hardware itself, and it maintains and updates the hardware itself.

"Costs follow usage with no capital spend" describes a public cloud, where there are no capital expenditures to scale up and you pay only for what you use; a private cloud comes with greater cost. "Other tenants share the same hardware" is wrong because in a private cloud, data isn't collocated with other tenants' data.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #61

Your company plans to build a second on-premises datacenter to handle growth. What cost profile should it expect?

- **A.** OpEx only, billed by usage
- **B.** High CapEx and ongoing OpEx
- **C.** CapEx only, no running costs
- **D.** Low CapEx, fixed monthly OpEx

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Building a datacenter is capital expenditure: CapEx is up-front spending on physical infrastructure like servers, network hardware, and datacenter space. Once it is built, the company keeps paying to run it, which is operational expenditure, ongoing spending over time, because its team maintains the physical space, keeps it secure, and maintains or replaces the servers. So "High CapEx and ongoing OpEx" is the profile to expect.

"OpEx only, billed by usage" describes cloud services, which you pay for as you consume them and which are classified as an operational expense. "CapEx only, no running costs" is wrong because the datacenter still needs people to maintain it, plus power and cooling, after the purchase. "Low CapEx, fixed monthly OpEx" is wrong because a new datacenter starts with large up-front spending on servers and datacenter space.

[Describe the consumption-based model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/6-describe-consumption-based-model)
</details>

## Question #62

Your company is moving a video streaming service to Azure, which bills on a consumption-based model. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Video data leaving Azure datacenters costs the same each month, however much viewers stream.
2. If the service runs additional billable compute in a billing cycle, you pay more that cycle.
3. Some inbound data transfers, meaning data going into Azure datacenters, are free.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-A

"If the service runs additional billable compute in a billing cycle, you pay more that cycle." Yes: pay-as-you-go is the cloud payment model where you pay for the resources that you use during a billing cycle, so more billable compute this cycle means a higher charge. "Some inbound data transfers, meaning data going into Azure datacenters, are free." Yes: Microsoft's list of cost factors says some inbound data transfers are free.

"Video data leaving Azure datacenters costs the same each month, however much viewers stream." No: Azure tracks how much of each resource you use and charges you based on that usage, and outbound data transfer is priced by billing zone, so streaming more data can cost more.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #63

You need to run nightly test builds that can restart if interrupted, at a significant cost saving and without a long-term commitment. Which option fits?

- **A.** Azure Reservations
- **B.** Azure Spot Virtual Machines
- **C.** Azure Dedicated Host
- **D.** Pay-as-you-go virtual machines

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure Spot Virtual Machines use Azure's unused capacity at a significant cost savings. Azure evicts them when it needs the capacity back, so they suit workloads that can handle interruptions, such as batch processing jobs and dev/test environments. Nightly test builds that can restart are that kind of workload.

Azure Reservations give a discount in return for a one-year or three-year commitment, which fits consistent usage rather than short nightly runs. Azure Dedicated Host provides physical servers assigned to one Azure subscription, which does not cut the price of interruptible work. Pay-as-you-go virtual machines are charged at the standard rates that reservations and Spot pricing discount from, so they carry none of that discount.

[About Azure Spot Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms)
</details>

## Question #64

Select the answer that correctly completes the sentence. When your developers publish an order-processing routine to Azure Functions on the Flex Consumption plan, ____.

- **A.** they patch the host servers
- **B.** they pick a VM size first
- **C.** the provider manages and scales the servers
- **D.** they keep a fixed instance count

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Serverless computing removes the need to manage servers: developers focus on writing code while the cloud provider handles infrastructure, scaling, and maintenance. Azure Functions is a serverless solution in which you do not deploy or maintain servers, and its infrastructure scales out automatically by adding instances as events arrive. So the provider manages and scales the servers.

They patch the host servers describes infrastructure you run yourself; with serverless, provisioning and managing servers is replaced by deploying code. They pick a VM size first is another infrastructure task that serverless takes away. They keep a fixed instance count is wrong because the Flex Consumption plan uses fast event-driven scaling, adding instances as events arrive.

[Azure Functions Overview](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview)
</details>

## Question #65

Cloud manageability covers management of the cloud and management in the cloud. Which two capabilities are part of management of the cloud? Each correct answer presents a complete solution.

- **A.** Managing resources in a web portal
- **B.** Replacing failing resources automatically
- **C.** Scripting tasks in PowerShell
- **D.** Alerts on configured metrics

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Management of the cloud is about managing your cloud resources: the cloud can scale deployments automatically, deploy from preconfigured templates, monitor resource health and automatically replace failing resources, and send automatic alerts based on configured metrics. Replacing failing resources automatically and alerts on configured metrics are both on that list.

Managing resources in a web portal and scripting tasks in PowerShell are management in the cloud, which is about how you manage your environment and resources: through a web portal, a command line interface, APIs, or PowerShell. They are ways you reach your resources, not capabilities that look after the resources for you.

[Describe the benefits of manageability in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/5-manageability-cloud)
</details>

## Question #66

Your team moves a booking web app to PaaS on Azure App Service, using a built-in runtime stack, to cut admin work. What does it still manage?

- **A.** The operating system patches
- **B.** The language runtime
- **C.** The app code and data
- **D.** The physical servers

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

In PaaS, the cloud provider manages the physical infrastructure and platform components such as operating systems, middleware, and managed runtimes, and you focus on your application code, data, and access controls. App Service runs web apps without you managing the underlying infrastructure, so the team still manages the app code and data.

The operating system patches belong to the provider: in a PaaS scenario you do not worry about licensing or patching for operating systems. The language runtime is one of the managed runtimes the provider looks after in PaaS, which includes a built-in App Service runtime stack. The physical servers are the provider's responsibility in every cloud service type, along with the physical datacenter and network.

[Describe Platform as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/3-describe-platform-service)
</details>

## Question #67

Which two benefits does a public cloud offer a short-lived marketing campaign website? Each correct answer presents a complete solution.

- **A.** Quick provisioning and deprovisioning
- **B.** Complete control over security
- **C.** No capital expenditure to scale up
- **D.** You maintain the hardware and updates

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Microsoft's comparison of cloud models lists both as public cloud traits: there are no capital expenditures to scale up, and applications can be quickly provisioned and deprovisioned. A short-lived campaign website gains from both, because you add capacity without buying hardware and remove the resources when the campaign ends, so quick provisioning and deprovisioning and no capital expenditure to scale up are the two answers.

Complete control over security is a private cloud trait, where one organization uses the environment; the same table says that in a public cloud you don't have complete control over resources and security. You maintain the hardware and updates is a private cloud trait: Microsoft lists hardware that must be purchased and maintained for a private cloud, while a public cloud provider builds, controls, and maintains the environment.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #68

Your lab wants to keep its full on-premises cluster and temporarily extend the cluster's computing capacity with public cloud resources for a six-month project, paying only while they run. Which cloud model fits?

- **A.** Private cloud
- **B.** Hybrid cloud
- **C.** Public cloud
- **D.** Multicloud

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A hybrid cloud uses both public and private clouds in an inter-connected environment, and Microsoft notes that it can let a private cloud surge for increased, temporary demand by deploying public cloud resources. The lab's cluster stays in use, and the six-month project runs on public cloud capacity that you pay for only while you use it and that needs no capital expenditure, so no new hardware is bought.

Private cloud on its own keeps every resource dedicated to the lab, whether it is hosted on site or by a third party, so it adds no public cloud resources. Public cloud alone means a third-party provider builds, controls, and maintains the whole environment, which does not describe a setup that keeps the lab's own cluster in use. Multicloud means using multiple public cloud providers, which says nothing about the on-premises cluster.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #69

Your company is planning workloads for several departments. Match each need to the cloud model that fits it. Each value may be used once, more than once, or not at all.

1. Patient records must stay in an on-premises private cloud for legal reasons, while a booking site in a public cloud must access them
2. A new team wants no hardware purchases and pays only for the resources it uses from a provider open to the general public
3. Your existing private cloud handles normal load and is extended with public cloud resources during a temporary spike
4. Resources are dedicated to one organization and hosted offsite by a third party

- **A.** Public cloud
- **B.** Private cloud
- **C.** Hybrid cloud
- **D.** Multicloud

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-C, 2-A, 3-C, 4-B

Hybrid cloud fits "Patient records must stay in an on-premises private cloud for legal reasons, while a booking site in a public cloud must access them": a hybrid cloud uses both public and private clouds in an inter-connected environment, and you choose which services to keep in your own infrastructure. Hybrid cloud also fits "Your existing private cloud handles normal load and is extended with public cloud resources during a temporary spike", since a hybrid cloud lets a private cloud surge by deploying public cloud resources. Public cloud fits "A new team wants no hardware purchases and pays only for the resources it uses from a provider open to the general public", since the general public availability is a key difference between public and private clouds. Private cloud fits "Resources are dedicated to one organization and hosted offsite by a third party", because a private cloud may sit in a dedicated datacenter offsite, even run by a third party.

Multicloud is not used: it means two or more public cloud providers, and no need here involves a second provider. A common mistake is to pick private cloud whenever data must stay on premises; when other workloads run in a public cloud too and the two are connected, the model is hybrid.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #70

Your finance team is comparing Azure Reservations with pay-as-you-go prices for virtual machines that run all year. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Reservations can lower resource costs by up to 72 percent compared with pay-as-you-go prices.
2. Buying a reservation changes the runtime state of the virtual machines it applies to.
3. A virtual machine reservation also covers the Windows license and storage charges of that machine.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"Reservations can lower resource costs by up to 72 percent compared with pay-as-you-go prices." Yes: Azure Reservations commit you to a one-year or three-year plan, and Microsoft says they can reduce resource costs by up to 72% from pay-as-you-go prices. Virtual machines that run all year are the consistent usage that a reservation suits.

"Buying a reservation changes the runtime state of the virtual machines it applies to." No: reservations provide a billing discount and don't affect the runtime state of your resources; the discount applies automatically to matching resources. "A virtual machine reservation also covers the Windows license and storage charges of that machine." No: a reserved VM instance covers the virtual machine compute costs and doesn't cover additional software, Windows, networking, or storage charges.

[What are Azure Reservations? - Microsoft Cost Management](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations)
</details>

## Question #71

You need to run code whenever a file lands in blob storage and pay for compute only while it runs. Which service fits?

- **A.** Azure Virtual Machines
- **B.** Azure App Service
- **C.** Azure Functions
- **D.** Azure Kubernetes Service

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure Functions is an event-driven, serverless compute option: an event triggers the function, so no compute instances need to keep running when there are no events. Microsoft lists running code when a file is uploaded or changed in blob storage as a common scenario, and on a consumption-based hosting plan with no always-ready instances you are billed for compute only while the function runs. The exact compute meters differ between the consumption plans, and other charges, such as the function app's storage account, are billed separately.

Azure Virtual Machines are IaaS servers whose resources have to be running for your app to work, so you pay while they wait for uploads. Azure App Service hosts web apps, APIs and background jobs on an App Service plan, and in its dedicated tiers each VM instance of the plan is charged. Azure Kubernetes Service is a container orchestration service that manages the lifecycle of a fleet of containers, far more than one piece of upload code needs.

[Describe Azure functions](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/6-functions)
</details>

## Question #72

Select the answer that correctly completes the sentence. Designing a web app so that users can still reach it after a server's hardware fails is an example of ____.

- **A.** scalability
- **B.** high availability
- **C.** cost predictability

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

High availability focuses on ensuring maximum availability, regardless of disruptions or events that may occur. Azure supports it with uptime guarantees that depend on the service and are part of its service-level agreements (SLAs), so designing a web app that users can still reach after a hardware failure is a high availability goal.

Scalability is the ability to adjust resources to meet demand, adding resources at a peak and removing them when demand drops; it is about capacity, not about staying reachable through a failure. Cost predictability is about predicting or forecasting cloud spend, for example with the Azure Pricing Calculator, and says nothing about uptime.

[Describe the benefits of high availability and scalability in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/2-high-availability-scalability-cloud)
</details>

## Question #73

Your developers deploy a web app to a platform as a service (PaaS) offering. Which two items stay your responsibility? Each correct answer presents a complete solution.

- **A.** Operating system patches
- **B.** Application code
- **C.** Middleware updates
- **D.** Data the app stores
- **E.** Physical host security

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

In PaaS, the cloud provider manages the physical infrastructure and platform components such as operating systems, middleware, and managed runtimes, while you focus on your application code, data, and access controls. Application code and data the app stores are therefore the two items your team keeps.

Operating system patches belong to the provider in PaaS: you don't have to worry about the licensing or patching for operating systems and databases. Middleware updates are also the provider's job, since it maintains the operating systems, middleware, development tools, and analytics services. Physical host security stays with the provider in every service type, because the cloud provider is always responsible for the physical datacenter, network and hosts.

[Describe Platform as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/3-describe-platform-service)
</details>

## Question #74

A legacy accounting tool needs a vendor license service and a custom print driver installed on its host operating system. Which Azure service fits?

- **A.** Azure App Service
- **B.** Azure Functions
- **C.** Azure Virtual Machines

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure Virtual Machines run virtualized servers as infrastructure as a service (IaaS): like a physical server, you control the operating system and installed software, and VMs are a good fit when you need total control over the OS and the ability to run custom software. That control lets you install the license service and the print driver the tool needs.

Azure App Service lets you build and host web apps, background jobs, mobile back ends, and RESTful APIs without managing infrastructure, so you deploy code to its platform rather than install your own software on the host operating system. Azure Functions is an event-driven, serverless compute option that doesn't require maintaining virtual machines; it runs short pieces of code in response to events and is not a place to install software on a host.

[Describe Azure virtual machines](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/2-virtual-machines)
</details>

## Question #75

Which public cloud advantage does a company give up when it hosts a private cloud in its own datacenter?

- **A.** Complete control over resources and security
- **B.** Data kept apart from other tenants' data
- **C.** Scaling up with no capital expenditure
- **D.** Dedicated resources for one organization

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A private cloud is a cloud environment used by a single entity. Scaling up with no capital expenditure is a public cloud advantage: a company that runs its own datacenter has to buy and maintain the hardware for startup, so it gives that advantage up.

Complete control over resources and security is a private cloud trait. Data kept apart from other tenants' data also describes a private cloud, because data isn't collocated with other tenants' data. Dedicated resources for one organization is the definition of a private cloud, since it is used by a single entity.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #76

Your studio launches a mobile game whose traffic swings widely from day to day. Which two public cloud benefits apply? Each correct answer presents part of the solution.

- **A.** Pay only for what you use
- **B.** Applications can be quickly provisioned and deprovisioned
- **C.** Complete control over security
- **D.** Resources dedicated to a single organization

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

A public cloud lets you pay only for what you use, so the game pays only for the capacity it keeps running. Applications can also be quickly provisioned and deprovisioned, so the studio can add capacity when traffic rises and deprovision unused capacity when traffic falls, which lowers its charges.

Complete control over security is a private cloud trait, and the same comparison says that in a public cloud you do not have complete control over resources and security. Resources dedicated to a single organization also describe a private cloud, which is used by a single entity, while a public cloud is open to anyone who wants to purchase cloud services.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #77

Your finance team is reviewing cloud costs. Match each description to the type of expenditure it describes. Each value may be used once, more than once, or not at all.

1. Up-front spending on servers and network hardware
2. Paying for virtual machines as you consume them
3. Ongoing spending on services over time
4. Up-front spending on datacenter space

- **A.** Capital expenditure
- **B.** Operational expenditure
- **C.** Total cost of ownership

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B, 4-A

Capital expenditure fits "Up-front spending on servers and network hardware" and "Up-front spending on datacenter space", because CapEx is up-front spending on physical infrastructure like servers, network hardware, and datacenter space. Operational expenditure fits "Paying for virtual machines as you consume them" and "Ongoing spending on services over time", because OpEx is ongoing spending on services over time and cloud services are paid for as you consume them.

Total cost of ownership is not used: it is an estimate of overall cost, not a type of spending. A common mistake is to call cloud spending capital expenditure because virtual machines feel like equipment; since you rent the resources and pay as you consume them, it is operational.

[Describe the consumption-based model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/6-describe-consumption-based-model)
</details>

## Question #78

Your team runs a steady analytics workload on Azure virtual machines and is considering Azure Reserved VM Instances. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A one-year or three-year Azure Reserved VM Instance can reduce costs compared with pay-as-you-go prices.
2. An Azure Reserved VM Instance guarantees that virtual machine capacity will be available in a specific datacenter.
3. Paying for a reservation monthly costs more in total than paying for it up front.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"A one-year or three-year Azure Reserved VM Instance can reduce costs compared with pay-as-you-go prices." Yes: Azure Reservations save money by committing to one-year or three-year plans, and Microsoft says they can reduce resource costs by up to 72% from pay-as-you-go prices. "An Azure Reserved VM Instance guarantees that virtual machine capacity will be available in a specific datacenter." No: an Azure Reserved VM Instance provides a billing discount only and does not guarantee capacity, which is what a separate on-demand capacity reservation is for.

"Paying for a reservation monthly costs more in total than paying for it up front." No: the total cost of up-front and monthly reservations is the same, and you do not pay extra fees when you choose to pay monthly.

[What are Azure Reservations? - Microsoft Cost Management](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations)
</details>

## Question #79

Your team builds an event-driven app with Azure Functions, a serverless solution. Who handles deploying and maintaining the servers?

- **A.** Your development team
- **B.** The cloud provider
- **C.** Your datacenter staff
- **D.** The app's end users

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

With serverless, the servers still exist, but the cloud provider owns and runs them. Azure Functions lets you build apps with less infrastructure, and instead of worrying about deploying and maintaining servers you use the cloud infrastructure to provide the up-to-date resources your applications need.

Your development team writes the code and focuses on what matters most to the app, not on servers. Your datacenter staff is not involved either, because the apps run on Azure's infrastructure rather than hardware you operate. The app's end users call the app and never deploy or maintain servers.

[Azure Functions Overview](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview)
</details>

## Question #80

Select the answer that correctly completes the sentence. Lowering the CPU and RAM of an over-sized virtual machine is an example of ____.

- **A.** vertical scaling
- **B.** horizontal scaling
- **C.** scaling out
- **D.** high availability

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Vertical scaling is focused on increasing or decreasing the capabilities of resources. If you over-specified a virtual machine, you can vertically scale down by lowering the CPU or RAM specifications, and you scale up by adding CPUs or RAM.

Horizontal scaling adds or subtracts the number of resources, such as extra virtual machines, so it does not change the size of one machine. Scaling out is a form of horizontal scaling, where deployed resources are added, not resized. High availability focuses on keeping resources available despite disruptions, which is not about changing a machine's CPU or RAM.

[Describe the benefits of high availability and scalability in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/2-high-availability-scalability-cloud)
</details>

## Question #81

Your company is moving its staff tools to the cloud. Which two are common examples of software as a service (SaaS)? Each correct answer presents a complete solution.

- **A.** A hosted email service
- **B.** A cloud messaging application
- **C.** A virtual machine with your own OS
- **D.** A managed platform for deploying your own apps

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

SaaS means renting or using a fully developed application, and email, financial software, messaging applications, and connectivity software are all common examples. A hosted email service and a cloud messaging application are both finished applications that the provider runs for you.

A virtual machine with your own OS is infrastructure as a service, where you manage the operating system, patching, and configuration yourself. A managed platform for deploying your own apps is platform as a service, which provides a complete development environment without the headache of maintaining all the development infrastructure.

[Describe Software as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/4-describe-software-service)
</details>

## Question #82

Your IT team is moving an existing file server to the cloud with few changes and needs control of its operating system. Which service model fits?

- **A.** Platform as a service
- **B.** Software as a service
- **C.** Infrastructure as a service

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Infrastructure as a service is the most flexible category and gives you the maximum amount of control. You are responsible for operating system installation, configuration, and maintenance, and lift-and-shift migration, which means setting up cloud resources similar to your on-premises datacenter and then moving the workload, is a common scenario where it makes sense.

Platform as a service has the provider maintain the operating systems and middleware, so you would not control the operating system of the server. Software as a service is a finished hosted application that you rent or use, so it is not the model for deploying and managing virtual machines.

[Describe Infrastructure as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/2-describe-infrastructure-service)
</details>

## Question #83

Your lab will buy and maintain its own servers for complete control over infrastructure security. Which cloud model fits?

- **A.** Public cloud
- **B.** Hybrid cloud
- **C.** Private cloud
- **D.** Multicloud

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A private cloud dedicates computing resources to one organization. The lab can operate the infrastructure in its own datacenter, control security settings, and accept the expense of purchasing and maintaining the hardware.

A public cloud places the underlying infrastructure under a provider's control. A hybrid cloud connects private and public cloud environments, which the lab has no stated need to do. Multicloud involves using multiple public cloud providers, leaving the underlying hardware under those providers' control.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #84

Which two types of expenditure does traditional IT budgeting use to classify hardware purchases and ongoing cloud service costs? Select two answers. Each correct answer presents part of the solution.

- **A.** Operational expenditure
- **B.** Elastic expenditure
- **C.** Reserved expenditure
- **D.** Capital expenditure

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Operational expenditure (OpEx) covers ongoing payments for services, including cloud resources consumed over time. Capital expenditure (CapEx) covers upfront investments in physical infrastructure, such as purchasing servers or networking equipment.

Elastic expenditure confuses a cloud capability with a spending category. Elasticity lets a workload adjust its resources as demand changes. Reserved expenditure confuses a purchasing arrangement with a spending category. An Azure reservation provides a discount on eligible usage in exchange for a commitment.

[Describe the consumption-based model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/6-describe-consumption-based-model)
</details>

## Question #85

Your company is moving part of its computing workload to Azure.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Replacing a server purchase with metered Azure compute can shift spending from CapEx to OpEx.
2. Monthly charges for Azure compute usage are a form of capital expenditure.
3. A workload budget can include both hardware purchases and ongoing Azure service charges.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Replacing a server purchase with metered Azure compute can shift spending from CapEx to OpEx." Yes. Renting computing capacity replaces an upfront hardware investment with charges based on consumption. "A workload budget can include both hardware purchases and ongoing Azure service charges." Yes. A company can retain physical infrastructure while paying for cloud services.

"Monthly charges for Azure compute usage are a form of capital expenditure." No. Usage charges are operational expenditure because the company pays for a service over time. Capital expenditure covers investments such as purchasing physical servers.

[Describe the consumption-based model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/6-describe-consumption-based-model)
</details>

## Question #86

A ski resort's booking system automatically releases idle computing resources as the winter season ends. Which cloud benefit allows capacity to contract as demand falls?

- **A.** High availability
- **B.** Elasticity
- **C.** Performance predictability
- **D.** Fault tolerance

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Elasticity allows the booking system to adjust its computing capacity as demand changes. When fewer customers make reservations, the system can release unused resources and reduce consumption-based charges.

High availability focuses on keeping the booking system accessible during disruptions. Performance predictability helps the resort plan for the speed and resources its customers need. Fault tolerance allows a system to continue operating when a component fails. The seasonal decline in bookings requires a capacity adjustment.

[Autoscaling Guidance](https://learn.microsoft.com/en-us/azure/architecture/best-practices/auto-scaling)
</details>

## Question #87

Pair each capacity change with its scaling action. Each action may be used once, more than once, or not at all.

1. Automatically add three virtual machines
2. Manually remove two container instances
3. Increase the memory of an existing virtual machine
4. Manually add another container instance

- **A.** Scale up
- **B.** Scale in
- **C.** Scale down
- **D.** Scale out

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-D, 2-B, 3-A, 4-D

"Automatically add three virtual machines" and "Manually add another container instance" both match Scale out because they increase the number of instances. "Manually remove two container instances" matches Scale in because it decreases the instance count. "Increase the memory of an existing virtual machine" matches Scale up because it increases the capacity of one machine.

Scale out and Scale in are horizontal scaling actions, whether a person or an automated rule initiates them. Scale up and Scale down change the capabilities of an existing resource. Scale down would reduce its memory or processing capacity.

[Describe the benefits of high availability and scalability in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/2-high-availability-scalability-cloud)
</details>

## Question #88

Select the answer that correctly completes the sentence.
The Azure Well-Architected Framework pillar that focuses on recovering from failures and keeping a workload running is ____.

- **A.** Performance Efficiency
- **B.** Operational Excellence
- **C.** Security
- **D.** Reliability

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Reliability addresses how a workload withstands disruptions, recovers from failures, and continues serving its users. Designing a recovery process for an unavailable application component is an example of applying this pillar.

Performance Efficiency focuses on meeting demand through appropriate resource use and scaling. Operational Excellence focuses on consistent development, monitoring, and deployment practices. Security focuses on protecting data and systems against threats. Although these pillars can contribute to a dependable workload, recovery from failures is the defining concern of Reliability.

[Describe the benefits of reliability and predictability in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/3-reliability-predictability-cloud)
</details>

## Question #89

You need to deploy virtual machines and patch their operating systems to test a driver. Which cloud service model fits?

- **A.** IaaS
- **B.** SaaS
- **C.** PaaS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Infrastructure as a service (IaaS) lets you deploy virtual machines and manage their operating systems. You can install the driver, apply specific patches, and control the configuration used during testing. The provider maintains the physical infrastructure.

Software as a service (SaaS) gives you access to a finished application, leaving its underlying environment with the provider. Platform as a service (PaaS) lets you deploy applications on a managed platform. The provider manages the operating system, so you lack the guest operating system control required for this test.

[Describe Infrastructure as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/2-describe-infrastructure-service)
</details>

## Question #90

Which cloud capability lets an organization expand computing capacity without waiting for a new datacenter to be built?

- **A.** Load balancing
- **B.** Usage-based billing
- **C.** On-demand resource provisioning
- **D.** Storage redundancy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

On-demand resource provisioning lets an organization obtain additional computing resources from a cloud provider when it needs them. The provider already operates the physical infrastructure, so the organization can deploy resources without waiting for construction or hardware delivery.

Load balancing distributes incoming traffic among available servers. It does not create additional computing capacity by itself. Usage-based billing determines how the provider charges for resources. Storage redundancy maintains additional copies of data to protect against failures, which addresses data availability rather than the time required to obtain computing capacity.

[What is cloud computing](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/3-what-cloud-compute)
</details>

## Question #91

Your company started with one public cloud provider and is migrating its workloads to Azure over the next year. Which cloud model describes the environment while both providers are in use?

- **A.** Hybrid cloud
- **B.** Multicloud
- **C.** Private cloud
- **D.** Single public cloud

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Multicloud describes an environment that uses two or more public cloud providers, which includes a company that started with one provider and is migrating to another. While the migration runs, the company manages resources and security with both providers.

Hybrid cloud combines public and private clouds, and no private cloud is involved here. Private cloud is an environment used by a single entity. Single public cloud would mean the company already uses only one provider, which is no longer true during the migration.

[Define cloud models](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models)
</details>

## Question #92

Which two benefits does consumption-based pricing offer an organization whose computing needs change throughout the year? Each correct answer presents part of the solution.

- **A.** Avoid upfront hardware costs
- **B.** Pay a fixed monthly amount
- **C.** Control physical server maintenance
- **D.** Release resources as demand falls

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Avoid upfront hardware costs and Release resources as demand falls are benefits of the consumption-based model. An organization can rent computing capacity when demand increases and release it when demand decreases. This reduces the need to purchase equipment that would sit idle during quieter periods.

Pay a fixed monthly amount describes a predictable charge regardless of consumption. Under consumption-based pricing, charges can vary with usage. Control physical server maintenance belongs to an organization that manages its own hardware. In the cloud, the provider maintains the underlying physical infrastructure.

[Describe the consumption-based model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/6-describe-consumption-based-model)
</details>

## Question #93

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Because you pay for cloud services as you consume them, cloud computing is classified as operational expenditure.
2. Paying for a reservation up front gives the customer ownership of the physical server.
3. A reservation can reduce compute charges for virtual machines that match its terms.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Because you pay for cloud services as you consume them, cloud computing is classified as operational expenditure." Yes. Operational expenditure means ongoing spending on services over time, which is how the consumption-based model charges for cloud resources. "A reservation can reduce compute charges for virtual machines that match its terms." Yes. Azure applies the reservation discount to eligible usage within the selected scope.

"Paying for a reservation up front gives the customer ownership of the physical server." No. The payment purchases a commitment to use cloud resources at a discounted rate. Choosing an upfront payment changes when the customer pays, while the physical server remains the provider's asset.

[Describe the consumption-based model](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/6-describe-consumption-based-model)
</details>

## Question #94

Your mapping application needs twice as much memory on its existing Azure virtual machine. Which scaling action should you take?

- **A.** Scale out
- **B.** Scale in
- **C.** Scale down
- **D.** Scale up

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Scale up increases the capacity of an existing resource. You can change the virtual machine to a larger size that has twice the memory. Increasing memory in this way is vertical scaling.

Scale out adds instances, which would give the application more machines without increasing the memory on the existing one. Scale in removes instances when fewer machines are needed. Scale down reduces the capabilities of an existing machine, such as its available memory or processing power.

[Describe the benefits of high availability and scalability in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/2-high-availability-scalability-cloud)
</details>

## Question #95

Match each description to the appropriate cloud concept. Each value may be used once, more than once, or not at all.

1. Estimate the capacity needed to maintain response times.
2. Forecast the monthly expense of running an application.
3. Provide design guidance that influences both forms of predictability.
4. Anticipate future spending from resource usage trends.

- **A.** Cost predictability
- **B.** Reliability
- **C.** Azure Well-Architected Framework
- **D.** Performance predictability

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-D, 2-A, 3-C, 4-A

Performance predictability fits "Estimate the capacity needed to maintain response times." Cost predictability fits both "Forecast the monthly expense of running an application." and "Anticipate future spending from resource usage trends." The Azure Well-Architected Framework fits "Provide design guidance that influences both forms of predictability."

Performance predictability concerns how resources support the expected user experience. Cost predictability concerns how much those resources will cost. The Azure Well-Architected Framework guides design decisions that influence both outcomes. Reliability concerns continuing to operate and recovering from failures, so it does not describe either kind of forecast.

[Describe the benefits of reliability and predictability in the cloud](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/3-reliability-predictability-cloud)
</details>

## Question #96

Select the answer that correctly completes the sentence. Of the three cloud service models, ____ gives customers the most control over resources and the greatest operational responsibility.

- **A.** PaaS
- **B.** IaaS
- **C.** SaaS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

IaaS, or infrastructure as a service, gives customers the greatest control over their cloud computing environment. The provider maintains the physical infrastructure, while customers configure and maintain their operating systems, applications, and other workload components. That flexibility also gives customers more operational work.

PaaS, or platform as a service, transfers responsibility for the operating system and managed runtime to the provider. SaaS, or software as a service, supplies a complete application that the provider maintains. Customers have fewer infrastructure decisions to make under either of these models.

[Describe Infrastructure as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/2-describe-infrastructure-service)
</details>

## Question #97

Your team needs control over the operating systems and software of test environments that it can replicate, start, and shut down quickly. Which cloud service model should you use?

- **A.** Infrastructure as a service (IaaS)
- **B.** Software as a service (SaaS)
- **C.** Platform as a service (PaaS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Infrastructure as a service (IaaS) suits testing and development because you can start up or shut down different environments rapidly while keeping control of the operating systems and software they run.

Software as a service (SaaS) supplies ready-made applications that the provider manages, so you do not control the operating systems or software behind them. Platform as a service (PaaS) lets you deploy applications without managing VMs or operating systems, so you do not control the operating systems.

[Describe Infrastructure as a Service](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/2-describe-infrastructure-service)
</details>

## Question #98

When you deploy a resource, you often choose an Azure region, which is ____. Select the answer that correctly completes the sentence.

- **A.** a logical container that holds related resources
- **B.** a geographic area that contains datacenters
- **C.** a billing unit for Azure products
- **D.** two regions that Microsoft associates with each other

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A region is a geographical area that contains at least one, and often several, datacenters that are nearby and networked together with a low-latency network. When you deploy a resource, you often pick the region where it runs.

A logical container that holds related resources is a resource group, not a geographic area. A billing unit for Azure products is a subscription, which also gives access to Azure services. Two regions that Microsoft associates with each other form a region pair, usually in the same geography and far enough apart to be isolated from regional disasters, which is more than a single region.

[Describe Azure physical infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/5-describe-azure-physical-infrastructure)
</details>

## Question #99

Within an Azure region, an availability zone is ____. Select the answer that correctly completes the sentence.

- **A.** a logical grouping of related resources
- **B.** one or more physically separate datacenters
- **C.** a group of servers that share power
- **D.** a private network boundary for virtual machines

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Each availability zone is one or more physically separate datacenters in an Azure region, with independent power, cooling, and networking. It acts as an isolation boundary: if something goes wrong in one zone, such as a power outage, the other zones keep working.

A logical grouping of related resources is a resource group, which organizes resources but is not a physical location. A group of servers that share power describes a fault domain, a smaller isolation group inside a zone or datacenter whose hardware shares the same power, cooling, and networking. A private network boundary for virtual machines is a virtual network, which lets resources communicate but does not set where they physically run.

[What Are Azure Availability Zones?](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview)
</details>

## Question #100

A payroll system runs on Azure virtual machines. Replication and automatic traffic failover between its copies are already configured. It must keep running if a whole datacenter goes offline. Which two deployment choices meet this need? Each correct answer presents a complete solution.

- **A.** Spread the VMs across availability zones
- **B.** Place all the VMs in one availability set
- **C.** Run copies in a second region
- **D.** Apply a resource lock to the VMs

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Each correct choice puts copies of the system in separate datacenters. Spreading the VMs across availability zones places them in separate groups of datacenters within the region, each with independent power, cooling, and networking. Running copies in a second region goes further, because each region has its own datacenters, and Microsoft suggests combining regions and zones for mission-critical workloads.

Placing all the VMs in one availability set spreads them across fault domains, groups of machines that share a power source and network switch, but an availability set is still exposed to datacenter-level outages. Applying a resource lock to the VMs only protects them from accidental deletion or changes, and it does nothing when the datacenter fails.

[What Are Azure Availability Zones?](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview)
</details>

## Question #101

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Azure Virtual Desktop session hosts can run Windows Server as well as Windows 11.
2. Azure Virtual Desktop requires you to run your own gateway servers.
3. Azure Virtual Desktop can publish individual apps instead of a full desktop.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Azure Virtual Desktop session hosts can run Windows Server as well as Windows 11." is true: Azure Virtual Desktop delivers a full Windows experience with Windows 11, Windows 10, or Windows Server, in single-session or multi-session mode, so Windows 10 is not the only choice. "Azure Virtual Desktop can publish individual apps instead of a full desktop." is true: RemoteApp delivers individual apps.

"Azure Virtual Desktop requires you to run your own gateway servers." is false: you create the desktop environment in your Azure subscription without running any gateway servers, because the supporting roles such as the gateway and the broker are managed for you, unlike in Remote Desktop Services.

[What is Azure Virtual Desktop? - Azure](https://learn.microsoft.com/en-us/azure/virtual-desktop/overview)
</details>

## Question #102

Your company plans an Azure Virtual Desktop host pool of Windows 11 Enterprise multi-session hosts for its workers. For each statement, select Yes if it is true. Otherwise, select No.

1. One Windows 11 Enterprise multi-session host can have several users signed in at the same time.
2. Users need an inbound port opened to the session hosts to connect.
3. The multi-session edition of Windows 11 Enterprise is exclusive to Azure Virtual Desktop.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"One Windows 11 Enterprise multi-session host can have several users signed in at the same time." is true: Windows 11 Enterprise multi-session allows multiple concurrent interactive sessions, so a single host is not limited to one user. "The multi-session edition of Windows 11 Enterprise is exclusive to Azure Virtual Desktop." is true: Microsoft describes the Windows 11 and Windows 10 Enterprise multi-session capability as exclusive to Azure Virtual Desktop, and it lets you cut the number of virtual machines while still giving users the same resources.

"Users need an inbound port opened to the session hosts to connect." is false: users reach their desktops through reverse connections to the service, so you do not need to open any inbound ports.

[What is Azure Virtual Desktop? - Azure](https://learn.microsoft.com/en-us/azure/virtual-desktop/overview)
</details>

## Question #103

A branch office must reach an Azure virtual network through an encrypted tunnel over the internet. Which two items must you create in Azure to deploy the Azure side of the tunnel? Each correct answer presents part of the solution.

- **A.** A virtual network gateway
- **B.** A network security group
- **C.** A gateway subnet
- **D.** A private DNS zone in Azure DNS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Azure's VPN gateway is built as a virtual network gateway, so you create a virtual network gateway with the gateway type Vpn to carry the encrypted traffic between the branch network and the virtual network. Azure VPN Gateway instances are deployed in a dedicated subnet of the virtual network, so you also create a gateway subnet, always named GatewaySubnet.

A network security group filters network traffic between Azure resources with allow and deny rules; it does not build a tunnel, and network security groups on the gateway subnet are not supported. A private DNS zone in Azure DNS resolves names inside a virtual network, which helps with naming but carries no traffic between the branch office and Azure.

[Describe Azure virtual private networks](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/3-virtual-private-networks)
</details>

## Question #104

Azure virtual machines and on-premises laptops must all mount one persistent, fully managed cloud file share. Which Azure service should you use?

- **A.** Azure Files
- **B.** Azure Disk Storage
- **C.** Azure Data Box
- **D.** Azure Storage Explorer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Azure Files gives you managed file shares in the cloud that clients reach over the SMB or NFS protocols. One Azure file share can be mounted at the same time by cloud and on-premises clients, so the virtual machines and the laptops all reach the same files while Azure runs the storage.

Azure Disk Storage provides managed disks, which are block-level volumes for Azure virtual machines, not a share that office laptops can open. Azure Data Box ships a storage device to your site for moving large amounts of data into or out of Azure; it is temporary transfer storage, not a persistent managed share. Azure Storage Explorer is a standalone app for working with data in Azure Storage; it browses storage but does not provide the share itself.

[Describe Azure storage services](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/4-describe-azure-storage-services)
</details>

## Question #105

Which type of disk does Azure use for the data disks that you attach to an Azure virtual machine?

- **A.** a managed disk
- **B.** an unmanaged disk
- **C.** a temporary disk
- **D.** an Azure file share

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A data disk is a managed disk from Azure Disk Storage. You choose only the disk type and size, and Azure manages the storage accounts behind the disk for you, so you never pick or maintain a storage account yourself.

An unmanaged disk was a page blob holding a VHD file in a storage account that you managed; unmanaged disks were fully retired on March 31, 2026, and VMs that still use them can no longer start. A temporary disk is the short-term disk that most VMs include for page or swap files; it isn't a managed disk, and its data can be lost during maintenance or a redeploy. An Azure file share comes from Azure Files and is mounted over SMB or NFS by many clients; it isn't one of the disk roles of a VM.

[Overview of Azure Disk Storage](https://learn.microsoft.com/en-us/azure/virtual-machines/managed-disks-overview)
</details>

## Question #106

A blob in Azure Blob Storage has been archived. What must you do before an application can read the blob?

- **A.** rehydrate it to an online tier
- **B.** create a snapshot of the blob
- **C.** enable soft delete for the blob
- **D.** switch the account to ZRS redundancy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A blob in the archive tier is offline and can't be read or modified. To read it, you first rehydrate it to an online tier (hot, cool or cold), either by changing its tier or by copying it to a new blob, and rehydration can take several hours.

Creating a snapshot of the blob doesn't help, because snapshots aren't supported for archived blobs. Enabling soft delete for the blob protects it from accidental deletes or overwrites, but it doesn't bring archived data online. Switching the account to ZRS redundancy changes where the copies are kept, not the access tier; the archive tier isn't supported for ZRS accounts, and changing the redundancy of an account with archived blobs first requires rehydrating them.

[Blob rehydration from the archive tier](https://learn.microsoft.com/en-us/azure/storage/blobs/archive-rehydrate-overview)
</details>

## Question #107

You are choosing a redundancy option for an Azure Storage account. For each statement, select Yes if it is true. Otherwise, select No.

1. Even the lowest-cost redundancy option stores three copies of your data.
2. Locally redundant storage (LRS) spreads its three copies across availability zones.
3. With geo-redundant storage (GRS), you can read data in the secondary region at any time, without a failover.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"Even the lowest-cost redundancy option stores three copies of your data." is true: locally redundant storage (LRS), the lowest-cost option, replicates your data three times within a single datacenter in the primary region, and every other option also keeps three copies in the primary region.

"Locally redundant storage (LRS) spreads its three copies across availability zones." is false: LRS keeps all three copies within a single datacenter, so a datacenter-level disaster can still cause data loss; copying across zones is what ZRS does. "With geo-redundant storage (GRS), you can read data in the secondary region at any time, without a failover." is false: with GRS the data in the secondary region isn't available for reading unless there is a failover, and read access needs read-access geo-redundant storage (RA-GRS).

[Describe Azure storage redundancy](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/3-redundancy)
</details>

## Question #108

Confirming that a user is who they claim to be, for example by checking a password, is called ____. Select the answer that correctly completes the sentence.

- **A.** authentication
- **B.** authorization
- **C.** single sign-on
- **D.** account provisioning

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Authentication challenges a person, device or software component for credentials, such as a password, a fingerprint or a one-time passcode, to verify that they are who they claim to be. Checking a password at sign-in is authentication, often shortened to AuthN.

Authorization comes after authentication and decides what the verified user may access and at what level, often shortened to AuthZ. Single sign-on lets a user authenticate once and then reach other resources that rely on the same identity without signing in again; it reuses a sign-in rather than being the identity check itself. Account provisioning creates and manages user accounts and the access they are given.

[Identity and Access Management (IAM): Core Concepts and Benefits](https://learn.microsoft.com/en-us/entra/fundamentals/introduction-identity-access-management)
</details>

## Question #109

Match each identity requirement to the feature that meets it.

1. Require a second sign-in factor only when users sign in from outside the office network
2. Verify sign-ins with a password plus a fingerprint or a phone approval
3. Let a team restart virtual machines in one resource group, using a custom permission set that grants nothing else
4. Run legacy apps that need Kerberos and LDAP without maintaining your own Active Directory servers

- **A.** Azure role-based access control
- **B.** Microsoft Entra Conditional Access
- **C.** Microsoft Entra Domain Services
- **D.** Microsoft Entra multifactor authentication

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-D, 3-A, 4-C

Microsoft Entra Conditional Access meets "Require a second sign-in factor only when users sign in from outside the office network": its if-then policies use signals such as location, device and sign-in risk to allow, block or require multifactor authentication. Microsoft Entra multifactor authentication meets "Verify sign-ins with a password plus a fingerprint or a phone approval". Azure role-based access control meets "Let a team restart virtual machines in one resource group, using a custom permission set that grants nothing else" with a custom role that holds only the restart permission, scoped to the resource group. Microsoft Entra Domain Services meets "Run legacy apps that need Kerberos and LDAP without maintaining your own Active Directory servers", because it provides a managed domain with Kerberos and LDAP.

The common mistake is to pair the location rule with multifactor authentication alone. Multifactor authentication is the extra check itself, while Conditional Access decides from the sign-in signals when to ask for it.

[Microsoft Entra Conditional Access: Zero Trust Policy Engine](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
</details>

## Question #110

To find weaknesses in the security posture of your Azure and on-premises resources and get recommendations to fix them, you use ____. Select the answer that correctly completes the sentence.

- **A.** Microsoft Defender for Cloud
- **B.** Azure Key Vault
- **C.** Azure Policy
- **D.** Azure Monitor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Microsoft Defender for Cloud checks the security posture of cloud, on-premises, and multicloud resources and gives recommendations and alerts that help you harden them. Finding weaknesses and getting a list of fixes is its job.

Azure Key Vault stores secrets, keys, and certificates for applications; it doesn't assess your resources. Azure Policy enforces organizational standards on resource settings, such as allowed regions, and doesn't give security recommendations. Azure Monitor collects logs and metrics from resources and applications for analysis and alerts; it isn't a security posture service.

[Describe Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/9-describe-microsoft-defender-for-cloud)
</details>

## Question #111

You are preparing a briefing on Azure Government for a state agency's IT staff. Which two statements about Azure Government are true? Each correct answer presents a complete solution.

- **A.** Its datacenters are located in the US only
- **B.** Any business with a US address can join
- **C.** Customers must pass an eligibility check
- **D.** It shares datacenters with global Azure

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Azure Government uses physically isolated datacenters and networks located in the US only, so "Its datacenters are located in the US only" is true. Its customers are US federal, state, and local government or their partners, and they are subject to validation of eligibility, so "Customers must pass an eligibility check" is true as well; a state agency is one of the customer types it serves.

"Any business with a US address can join" is false: Azure Government is a dedicated cloud for government agencies and their partners, and an address in the US does not make a business eligible. "It shares datacenters with global Azure" is false too: compared to global Azure, Azure Government runs in physically isolated datacenters and networks and adds contractual commitments about storing customer data in the US.

[Azure Government Overview](https://learn.microsoft.com/en-us/azure/azure-government/documentation-government-welcome)
</details>

## Question #112

You keep the resources for a short-term test environment in one Azure resource group. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. You can place one resource group inside another resource group to build a hierarchy.
2. When you delete the resource group, the resources it contains are deleted as well.
3. Access that you grant on the resource group applies to the resources inside the group.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-A

"When you delete the resource group, the resources it contains are deleted as well.": Yes. Actions you apply to a resource group affect the resources inside it, and deleting a resource group deletes everything in it, which is why a temporary environment is easy to remove in one step. "Access that you grant on the resource group applies to the resources inside the group.": Yes. Granting or denying access on a resource group applies to all its resources.

"You can place one resource group inside another resource group to build a hierarchy.": No. Resource groups can't be nested. To build a hierarchy above them, you place resource groups in subscriptions and organize subscriptions under management groups.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure)
</details>

## Question #113

You want one storage account to belong to the resource groups of two projects at the same time. Which statement is true?

- **A.** A resource is in one group at a time
- **B.** Tags can add it to a second group
- **C.** A management group can hold it for both
- **D.** A resource group can be nested in another

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A storage account belongs to exactly one resource group, and it is associated with one group at a time. The storage account can't sit in both projects' groups at once, but it can connect to resources in other resource groups, and some resources can be moved to another group later.

"Tags can add it to a second group" is wrong because tags are metadata about a resource, used to find, report on, and act on resources; they don't change its resource group. "A management group can hold it for both" is wrong because management groups sit above subscriptions and organize subscriptions, not single resources. "A resource group can be nested in another" is false: resource groups can't be nested, so one project's group can't sit inside the other to share the account.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure)
</details>

## Question #114

Your organization uses one Azure subscription. Which two needs are common reasons to add more subscriptions? Each correct answer presents a complete solution.

- **A.** Grouping resources with one lifecycle
- **B.** Isolating production from testing
- **C.** Applying policy across subscriptions
- **D.** Separate billing for each department

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Subscriptions are a unit of management, billing, and scale. Access control occurs at the subscription level, which makes separate subscriptions a natural boundary for environments such as development, test, and production. A subscription is also a billing boundary: you can create multiple subscriptions for different billing requirements, and each subscription gets its own billing reports, so departments that need separate billing can each have one.

"Grouping resources with one lifecycle" is the job of a resource group: resources that you deploy, update, and delete together belong in the same resource group. "Applying policy across subscriptions" is done with management groups, which sit above subscriptions and pass their governance conditions to the subscriptions inside them, so it needs no new subscription.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure)
</details>

## Question #115

Your code must run briefly whenever a file arrives, and arrivals swing from zero to thousands an hour. Which service fits best?

- **A.** Azure Virtual Machines
- **B.** Azure Functions
- **C.** Azure Kubernetes Service
- **D.** Azure Virtual Desktop

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure Functions is an event-driven, serverless compute option: an event, such as a new file, wakes the function, and it suits work that completes within seconds. Functions scale automatically based on demand, which makes them a good choice when demand is variable, and there is no need to keep resources provisioned during the hours when no files arrive.

"Azure Virtual Machines" have to be running for the app to work, so you keep servers provisioned through the quiet hours. "Azure Kubernetes Service" orchestrates fleets of containers on a cluster you create and manage, and Learn notes that VMs and containers have to be running for an app built on them to function. "Azure Virtual Desktop" gives users access to Windows desktops and apps hosted in the cloud; it does not run code in response to events.

[Describe Azure functions](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/6-functions)
</details>

## Question #116

You run a web tier on a virtual machine scale set. You need it to keep serving requests if one datacenter in the region fails. What should you do?

- **A.** Add autoscale rules based on CPU
- **B.** Spread instances across availability zones
- **C.** Add instances in the same zone
- **D.** Move to larger virtual machine sizes

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

To protect a scale set from datacenter-level failures, you create it across availability zones. A zone-spanning scale set spreads instances across two or more zones; if one zone has an outage, instances in the other zones should be unaffected and keep serving requests.

"Add autoscale rules based on CPU" changes how many instances run, but it does not choose where they run, so a scale set without zones can lose any or all of its instances in a zone outage. "Add instances in the same zone" builds a zonal scale set, which places its instances in a single availability zone and leaves them exposed to that zone's failure. "Move to larger virtual machine sizes" is vertical scaling: more CPU or RAM in the same place, with no protection from an outage.

[Availability zone options for Azure Virtual Machine Scale Sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-use-availability-zones)
</details>

## Question #117

Select the answer that correctly completes the sentence. To run a containerized web API with built-in load balancing and scaling and no container management overhead, you should use ____.

- **A.** Azure Container Instances
- **B.** Azure Kubernetes Service
- **C.** Azure Container Apps
- **D.** Azure Virtual Machines

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure Container Apps is a platform as a service (PaaS) offering that removes the container management overhead and also includes built-in load balancing and scaling, so the API can adapt to changing demand without you building those parts.

"Azure Container Instances" is also PaaS and the simplest way to run a container: you upload your containers and the service runs them, but built-in load balancing and scaling are what Container Apps adds on top of a container instance. "Azure Kubernetes Service" is a container orchestration service that manages the lifecycle of a fleet of containers, which is more management than the need calls for. "Azure Virtual Machines" run an operating system that you connect to and manage, the opposite of no management overhead.

[Describe Azure containers](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/5-containers)
</details>

## Question #118

Web servers in one Azure virtual network call a database VM by its private IP address. The database VM is in a second virtual network with no peering, gateway or other connection to the first. What happens?

- **A.** The requests fail
- **B.** Azure routes the requests automatically
- **C.** The requests cross the public internet
- **D.** Azure peers the networks automatically

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The requests fail because Azure virtual networks are isolated from one another, and each virtual network is a trust boundary. The private address range of a virtual network exists only inside it and isn't internet routable, so with no connection between the two networks the web servers have no path to the database's private IP address.

"Azure routes the requests automatically" is wrong: Azure routes traffic by default between subnets and connected virtual networks, and these two networks aren't connected. "The requests cross the public internet" is wrong because a private IP range can't be reached over the internet. "Azure peers the networks automatically" is wrong: virtual network peering is a connection you create, and it is one way to let resources in the two networks communicate.

[Describe Azure virtual networking](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/2-virtual-network)
</details>

## Question #119

Your hospital connects to Azure through an ExpressRoute circuit. You need a backup path over the internet in case the circuit fails. What should you add?

- **A.** ExpressRoute Global Reach
- **B.** Azure VPN Gateway
- **C.** Virtual network peering
- **D.** Network security groups

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure VPN Gateway can be configured as a secure failover path for ExpressRoute connections. An ExpressRoute circuit has resiliency built in, but problems with the cables or an outage of the whole ExpressRoute location can still cut it, so a VPN gateway that uses the internet gives the hospital a second way to reach its virtual networks, with the traffic encrypted inside a private tunnel.

ExpressRoute Global Reach connects your on-premises sites to each other through their ExpressRoute circuits, so it depends on the circuits and gives no internet path. Virtual network peering connects Azure virtual networks to each other and adds no path from the hospital's own network. Network security groups filter traffic by IP address, port and protocol; they don't create a connection.

[Describe Azure virtual private networks](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/3-virtual-private-networks/)
</details>

## Question #120

Your company is planning storage for a new retail app. Match each requirement to the Azure Storage service that meets it. Each value may be used once, more than once, or not at all.

1. Hold background jobs as small messages until a worker app picks them up
2. Give several office PCs a shared drive that they map over SMB
3. Serve a website's images and videos directly to browsers over HTTPS
4. Attach a block-level volume to a virtual machine as its data drive

- **A.** Azure Blob Storage
- **B.** Azure Files
- **C.** Azure Queue Storage
- **D.** Azure Table Storage
- **E.** Azure Disk Storage

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-C, 2-B, 3-A, 4-E

Azure Queue Storage meets "Hold background jobs as small messages until a worker app picks them up": it stores large numbers of messages for asynchronous processing. Azure Files meets "Give several office PCs a shared drive that they map over SMB", because it offers fully managed file shares reached over SMB or NFS. Azure Blob Storage meets "Serve a website's images and videos directly to browsers over HTTPS", since blob storage is the object store meant for media files that browsers fetch straight from storage. Azure Disk Storage meets "Attach a block-level volume to a virtual machine as its data drive", because managed disks are block-level volumes for Azure VMs.

Azure Table Storage is not used: it is a NoSQL store for structured, non-relational data, and no requirement here stores rows of that kind. A common mistake is to pick Azure Files for the website media because of the word files; Azure Files is for shares that machines mount.

[Describe Azure storage services](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/4-describe-azure-storage-services/)
</details>

## Question #121

Your storage account uses geo-redundant storage (GRS). An analyst asks when an app could read the copy of the data in the secondary region. What should you answer?

- **A.** At any time, through a secondary endpoint
- **B.** Only while the primary region is healthy
- **C.** After a failover to the secondary region

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

After a failover to the secondary region is right. With an account configured for GRS, data in the secondary region isn't directly accessible to users or applications, even during an outage in the primary region, unless a failover occurs. After the failover is complete, the secondary region becomes the new primary and you can read and write data there.

"At any time, through a secondary endpoint" describes read-access geo-redundant storage (RA-GRS): only when read access to the secondary is enabled can an app read from both the primary and the secondary endpoints. "Only while the primary region is healthy" is wrong as well, because plain GRS provides geographic replication but doesn't allow read access from the secondary region, whatever state the primary region is in.

[Data redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
</details>

## Question #122

Your team keeps application data in an Azure storage account that uses locally redundant storage (LRS). For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Locally redundant storage guarantees that a copy of your data exists in a second datacenter.
2. Storage redundancy lets you recover a blob that a user deleted by mistake.
3. Locally redundant storage protects your data against a failed drive, server or rack.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-B, 3-A

"Locally redundant storage protects your data against a failed drive, server or rack." Yes: LRS replicates the data within a single physical datacenter in the primary region, and those replicas protect it against drive, server and rack failures.

"Locally redundant storage guarantees that a copy of your data exists in a second datacenter." No: LRS keeps its replicas in one datacenter, and a fire or flood there could leave all of them lost or unrecoverable; Azure might move or expand LRS accounts across zones for load balancing, but that isn't a promise you can plan on. "Storage redundancy lets you recover a blob that a user deleted by mistake." No: deletions and overwrites are applied to all copies at the same time, because redundancy guards against hardware failure and gives no protection from operations that change data, so it doesn't replace a backup.

[Data redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
</details>

## Question #123

Your company plans to move its on-premises Hyper-V servers to Azure over the next six months. Which two capabilities does Azure Migrate provide for this project? Each correct answer presents a complete solution.

- **A.** Server discovery and assessment
- **B.** Identity sync with Active Directory
- **C.** On-premises file share caching
- **D.** Support for third-party vendor tools

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Azure Migrate (now named Azure Catalyst) is a hub for assessing and moving an on-premises datacenter to Azure. Server discovery and assessment is part of what it does, because it helps you identify your inventory of workloads and assess them for Azure readiness. Support for third-party vendor tools is also built in, because you can migrate workloads by using in-product, Microsoft, and partner tools from the same hub.

Identity sync with Active Directory is the job of Microsoft Entra Connect, which synchronizes user identities between on-premises Active Directory and Microsoft Entra ID; Azure Migrate moves servers, databases and web apps and doesn't copy user accounts. On-premises file share caching is what Azure File Sync does, caching SMB Azure file shares on Windows Servers near where the data is used.

[About Azure Catalyst](https://learn.microsoft.com/en-us/azure/migrate/migrate-services-overview)
</details>

## Question #124

You will retire your on-premises domain controllers next year. Before then, the existing Active Directory user accounts must also exist in Microsoft Entra ID. What should you use?

- **A.** Microsoft Entra Domain Services
- **B.** Azure Migrate
- **C.** Microsoft Entra Connect
- **D.** Microsoft Entra Conditional Access

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Microsoft Entra Connect synchronizes user identities between on-premises Active Directory and Microsoft Entra ID. Its synchronization creates users, groups and other objects in the cloud and keeps their identity information matching the on-premises directory, so the same accounts already exist in Microsoft Entra ID before the domain controllers are retired.

Microsoft Entra Domain Services provides a managed domain with group policy, LDAP and Kerberos for legacy apps; it receives a one-way sync from Microsoft Entra ID and doesn't bring accounts from on-premises Active Directory into Microsoft Entra ID. "Azure Migrate" (now named Azure Catalyst) assesses and moves servers, databases and web apps to Azure and doesn't synchronize user accounts. Microsoft Entra Conditional Access applies if-then policies at sign-in, such as requiring multifactor authentication, and creates no accounts.

[Describe Azure directory services](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/2-directory-services)
</details>

## Question #125

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Organizations that use Microsoft 365 for business or Azure already use Microsoft Entra ID to sign in their users.
2. You must install Microsoft Entra ID on domain controllers in your own datacenter.
3. Microsoft Entra ID can handle sign-in for cloud apps that your own developers build.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Organizations that use Microsoft 365 for business or Azure already use Microsoft Entra ID to sign in their users." Yes: their work or school accounts live in the organization's tenant, and every such tenant is a Microsoft Entra tenant. People who use Microsoft 365 at home sign in with a personal Microsoft account instead. "Microsoft Entra ID can handle sign-in for cloud apps that your own developers build." Yes: Microsoft Entra ID lets you sign in and access both Microsoft cloud applications and cloud applications that you develop.

"You must install Microsoft Entra ID on domain controllers in your own datacenter." No: Microsoft Entra ID is a cloud-based identity and access management service; you control the identity accounts while Microsoft keeps the service available globally, so there is nothing to install on your own domain controllers.

[What is Microsoft Entra?](https://learn.microsoft.com/en-us/entra/fundamentals/whatis)
</details>

## Question #126

Several administrators manage your company's Azure subscription. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. The Reader role on a subscription grants a user permission to make changes to its resources.
2. You can assign the Owner role on one subscription to more than one user.
3. A user with the Owner role on a subscription can grant access to other users.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-A

"The Reader role on a subscription grants a user permission to make changes to its resources." No: the Reader role lets you view all resources but does not allow you to make any changes. "You can assign the Owner role on one subscription to more than one user." Yes: a subscription administrator is a user with the Owner role at subscription scope, and Microsoft's guidance is to keep a maximum of 3 subscription owners, which means a subscription can have several.

"A user with the Owner role on a subscription can grant access to other users." Yes: the Owner role gives full access to all resources in the subscription, including the permission to grant access to others through Azure role-based access control (Azure RBAC).

[Assign a user as an administrator of an Azure subscription with conditions](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-portal-subscription-admin)
</details>

## Question #127

Your security team is adopting the Zero Trust model. Match each practice to the Zero Trust principle that it applies. Each value may be used once, more than once, or not at all.

1. Grant admin rights for a limited time and a limited set of tasks
2. Check identity, device state and sign-in risk before granting a request
3. Segment the network so that an intruder can reach as little as possible
4. Confirm end-to-end encryption and use analytics to improve threat detection

- **A.** Verify explicitly
- **B.** Use least privilege access
- **C.** Assume breach
- **D.** Trust by network location

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-C, 4-C

Use least privilege access fits "Grant admin rights for a limited time and a limited set of tasks", because it limits user access with Just-In-Time and Just-Enough-Access. Verify explicitly fits "Check identity, device state and sign-in risk before granting a request": it means authenticating and authorizing based on all available data points. Assume breach fits both "Segment the network so that an intruder can reach as little as possible" and "Confirm end-to-end encryption and use analytics to improve threat detection", since it limits the potential impact, segments access, verifies end-to-end encryption and uses analytics to drive threat detection.

Trust by network location is not used: it is the traditional perimeter model that Zero Trust replaces, where a device inside the internal network was assumed safe; Zero Trust grants access based on authentication. The common mistake is to pair the encryption practice with Verify explicitly because of the checking involved, while Microsoft lists verifying end-to-end encryption under Assume breach.

[Describe Zero Trust model](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/7-describe-zero-trust-model/)
</details>

## Question #128

Your Azure VMs must keep an order system running even if a disaster takes their whole region offline. What should you do?

- **A.** Spread the VMs across availability zones
- **B.** Place the VMs in an availability set
- **C.** Run a copy in another region
- **D.** Add the VMs to a scale set

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Running a copy in another region, with its data replicated there and a way to fail over, lets the workload keep running when the first region is lost. Microsoft says that using multiple regions increases workload resilience to many types of failures and gives you many options for disaster recovery.

Spreading the VMs across availability zones protects against the loss of one zone, but availability zones are separated groups of datacenters within a single region, so a disaster that takes the whole region offline reaches them all. Placing the VMs in an availability set improves VM resiliency inside a region by spreading them across fault domains, which doesn't protect against a region outage. A scale set lets you create and manage a group of load-balanced VMs, but the set stays in the same region.

[What Are Azure Regions?](https://learn.microsoft.com/en-us/azure/reliability/regions-overview)
</details>

## Question #129

You are grouping the Azure resources for a new payroll app. Which statement about resource groups should you plan around?

- **A.** A resource can join two groups at once
- **B.** A group can be renamed after creation
- **C.** Resource groups can't be nested
- **D.** Deleting a group leaves its resources running

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Resource groups can't be nested: you can't place one resource group inside another, so you need a flat set of groups, with subscriptions and management groups providing any higher levels of the hierarchy.

"A resource can join two groups at once" is false, because every resource must belong to exactly one resource group and is associated with only one group at a time. "A group can be renamed after creation" is false: resource groups can't be renamed, which is why Microsoft advises choosing a clear naming convention from the start. "Deleting a group leaves its resources running" is false, because deleting a resource group deletes everything in it.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure/)
</details>

## Question #130

Your organization uses Microsoft Entra ID and plans to add Azure subscriptions. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. One Azure account can have several subscriptions with different billing models and access policies.
2. The account that a subscription links to can be an identity in Microsoft Entra ID.
3. A single subscription can have two management groups as its parent at the same time.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"One Azure account can have several subscriptions with different billing models and access policies." is Yes: an account can have multiple subscriptions, and in a multi-subscription account you can configure different billing models and access policies. "The account that a subscription links to can be an identity in Microsoft Entra ID." is Yes: an Azure subscription links to an Azure account, which is an identity in Microsoft Entra ID or in a directory that Microsoft Entra ID trusts.

"A single subscription can have two management groups as its parent at the same time." is No: each management group and subscription can have only one parent.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure/)
</details>

## Question #131

Your tenant root group contains two management groups named Europe and Asia. You assign an Azure role to auditors at Europe. Which two scopes also receive this access? Each correct answer presents a complete solution.

- **A.** The root group above Europe
- **B.** Subscriptions under Europe
- **C.** Subscriptions under Asia
- **D.** Resource groups under Europe

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Scopes in Azure are structured in a parent-child relationship, and lower levels inherit role permissions from higher levels. A role assignment on a management group is inherited by all sub-management groups, subscriptions, resource groups, and resources underneath it, so the subscriptions under Europe and the resource groups under Europe receive the auditors' access.

The root group above Europe is its parent, and inheritance runs downward from the scope where you assign the role, so the root group doesn't gain the access. The subscriptions under Asia sit in a sibling management group beside Europe instead of under it, so nothing assigned at Europe reaches them.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure/)
</details>

## Question #132

Your learning platform runs as one application on a single VM. Only its video encoder is overloaded at peak times. You want to scale just the encoder. What should you do?

- **A.** Resize the virtual machine
- **B.** Split the app into containers
- **C.** Add copies of the virtual machine
- **D.** Use an availability set

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Containers are often used for a microservice architecture, where you break a solution into smaller, independent pieces, such as one container per part of a website. Splitting the app into containers lets you maintain, scale, or update each part independently, so you can scale the video encoder on its own while the other parts of the app stay as they are.

Resizing the virtual machine is vertical scaling: it adds CPUs or RAM to the whole machine, so every part of the single application gets more capacity it doesn't need. Adding copies of the virtual machine is horizontal scaling of the whole application, because each copy runs every part, not just the encoder. Using an availability set spreads VMs across fault domains to improve resiliency inside a region; it doesn't scale any part of the app.

[Describe Azure containers](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/5-containers/)
</details>

## Question #133

Internet sensors must connect to a telemetry service on an Azure VM that already has a public IP address, over TCP port 8883. The VM's network security group has only the default rules. What should you add?

- **A.** An outbound allow rule
- **B.** A user-defined route
- **C.** Virtual network peering
- **D.** An inbound allow rule

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A network security group contains security rules that allow or deny inbound traffic to, or outbound traffic from, Azure resources, and each rule sets a direction, a port range, a protocol, and an action. The default rules can't be removed, but you can override them with rules of higher priority, so an inbound allow rule for TCP port 8883 lets the sensors connect. Because the sensors initiate the connection from outside, the inbound direction is the one that needs a rule.

An outbound allow rule doesn't help, because network security groups are stateful: the reply to an allowed inbound connection needs no outbound rule, and the sensors start the connection from outside. A user-defined route controls how traffic is routed between subnets or virtual networks, and it doesn't open a port. Virtual network peering connects two virtual networks directly, which doesn't apply to devices on the internet.

[Azure network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
</details>

## Question #134

Select the answer that correctly completes the sentence.
A VM image from a security vendor that you deploy to run as a firewall between your subnets is an example of a ____.

- **A.** network security group
- **B.** virtual network gateway
- **C.** network virtual appliance
- **D.** user-defined route

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Network virtual appliances are specialized VMs that can be compared to a hardened network appliance, and each one carries out a particular network function, such as running a firewall or performing WAN optimization. A vendor's VM that filters traffic between subnets as a firewall is therefore a network virtual appliance.

A network security group is an Azure resource that holds inbound and outbound security rules, not a VM that you deploy from a vendor image. A VPN gateway, one type of virtual network gateway, sends encrypted traffic between a virtual network and on-premises locations or other virtual networks. A user-defined route controls how traffic is routed between subnets, but it doesn't inspect or filter that traffic itself.

[Describe Azure virtual networking](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/2-virtual-network/)
</details>

## Question #135

VMs in your virtual network must reach a storage account at an IP address from the virtual network's own range. What should you create?

- **A.** A public endpoint
- **B.** A public load balancer
- **C.** A private endpoint
- **D.** A site-to-site VPN connection

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Private endpoints exist within a virtual network and have a private IP address from within the address space of that virtual network. A private endpoint is a network interface that connects you privately to a service such as Azure Storage, which brings the storage account into the virtual network for the VMs.

A public endpoint has a public IP address that can be reached from anywhere in the world, so its address doesn't come from the virtual network's range. A public load balancer is a way to enable incoming connections from the internet to a resource, which is the opposite direction of this need. A site-to-site VPN connection links an on-premises VPN device to an Azure VPN gateway, which connects networks, not a storage account, to the virtual network.

[Describe Azure virtual networking](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/2-virtual-network/)
</details>

## Question #136

You are choosing access tiers for data in Azure Blob Storage in a general-purpose v2 storage account. Match each description to the access tier it describes. Each value may be used once, more than once, or not at all.

1. Online tier for data that is read or changed often
2. Online tier for data read rarely, with a 30-day minimum storage period
3. Online tier for data read rarely, with a 90-day minimum storage period
4. Offline tier for data with a 180-day minimum storage period

- **A.** Hot tier
- **B.** Cool tier
- **C.** Cold tier
- **D.** Archive tier

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-C, 4-D

Hot tier is the "Online tier for data that is read or changed often", because hot is optimized for data that is accessed or modified frequently. Cool tier is the "Online tier for data read rarely, with a 30-day minimum storage period", since data in the cool tier should be stored for a minimum of 30 days. Cold tier is the "Online tier for data read rarely, with a 90-day minimum storage period", as data in the cold tier should be stored for a minimum of 90 days. Archive tier is the "Offline tier for data with a 180-day minimum storage period", because archive is an offline tier for rarely accessed data with latency of hours, stored for a minimum of 180 days.

In a general-purpose v2 account, the key distinction is the minimum storage period of each tier: 30 days for cool, 90 for cold, and 180 for archive. Deleting or moving a blob before that period ends can incur an early deletion charge. Only archive is offline: hot, cool, and cold are online tiers, and an archived blob must be rehydrated to one of them before it can be read.

[Describe Azure storage services](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/4-describe-azure-storage-services/)
</details>

## Question #137

Your scratch data sits in a storage account with locally redundant storage (LRS) to keep costs low. Which event could cause the data to be lost?

- **A.** A failed drive in one server
- **B.** A disaster that destroys the datacenter
- **C.** A failed server rack

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Locally redundant storage (LRS) is the lowest-cost redundancy option and replicates your data three times within a single datacenter in the primary region. Because all replicas stay in that datacenter, a datacenter-level disaster can still cause data loss, which is the risk you accept for the lower cost.

A failed drive in one server doesn't lose the data, because LRS protects against drive failures by keeping the other copies. A failed server rack doesn't lose it either: LRS also protects against server rack failures in the datacenter.

[Describe Azure storage redundancy](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/3-redundancy/)
</details>

## Question #138

You plan to keep a large media archive in Azure Storage. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. One standard general-purpose v2 storage account can hold several petabytes of data.
2. Storage accounts in two different subscriptions can use the same account name.
3. Every object in a storage account has a URL address that includes the account name.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"One standard general-purpose v2 storage account can hold several petabytes of data." is Yes: standard storage accounts have no architectural limit on capacity; scale is bounded by the available capacity of the Azure region. "Every object in a storage account has a URL address that includes the account name." is Yes: a storage account provides a unique namespace, and every object stored in Azure Storage has a URL address that includes your unique account name.

"Storage accounts in two different subscriptions can use the same account name." is No: a storage account name must be unique within Azure, so no two storage accounts can have the same name, whatever subscription they belong to.

[Storage Account Overview](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview)
</details>

## Question #139

You need to move 70 TB of sensor records from Azure Storage to your datacenter, but your internet link is too slow to download them in time. What should you use?

- **A.** AzCopy
- **B.** Azure Migrate
- **C.** Azure Data Box
- **D.** Azure File Sync

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure Data Box is a physical transfer service: you order a rugged storage device in the Azure portal, and a regional carrier moves it between Azure and your site. For an export order, you copy the records from the device to your own servers. Data Box suits very large data sets, often tens of terabytes or more, when network bandwidth is limited, and exporting large data sets from Azure is one of its listed uses.

AzCopy is a command-line utility that copies blobs or files to or from a storage account, but it sends them over the network, which is the slow link here. Azure File Sync keeps a Windows file server synced with Azure Files over the network, so it depends on the same link and is meant for ongoing file shares. Azure Migrate (now named Azure Catalyst) is a hub for assessing and migrating an on-premises datacenter to Azure, so it does not move records out of Azure.

[Identify Azure data migration options](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/6-identify-azure-data-migration-options)
</details>

## Question #140

Remote staff need to reach an internal website hosted on premises and to see their assigned cloud services on one page. Which two Microsoft Entra ID features meet these needs? Each correct answer presents part of the solution.

- **A.** Self-service password reset
- **B.** Application Proxy
- **C.** Smart lockout
- **D.** The My Apps portal

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Application Proxy is an application management feature of Microsoft Entra ID that publishes on-premises apps for secure remote access, so staff at home can reach the internal website. The My Apps portal is the web-based portal where users discover and launch the applications they have access to, which gives them one page with their assigned cloud services.

Self-service password reset is an authentication feature that lets users take care of their own password; it does not publish a website or list applications. Smart lockout is also part of authentication in Microsoft Entra ID, which verifies identity before granting access, and it does not publish or list applications either.

[Describe Azure directory services](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/2-directory-services)
</details>

## Question #141

Your company has no on-premises servers, and all of its user accounts were created directly in Microsoft Entra ID. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Apps that already sign in with Microsoft Entra ID must be rewritten before they can show Microsoft Entra multifactor authentication prompts.
2. These users can be required to complete multifactor authentication without any on-premises identity system.
3. A fingerprint scan can serve as one of the factors in Microsoft Entra multifactor authentication.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-A

"These users can be required to complete multifactor authentication without any on-premises identity system." is Yes: Microsoft lists no prerequisite tasks for Microsoft Entra multifactor authentication in a cloud-only identity environment with modern authentication; deploying Microsoft Entra Connect to synchronize on-premises identities is a prerequisite for hybrid identity scenarios. "A fingerprint scan can serve as one of the factors in Microsoft Entra multifactor authentication." is Yes: biometrics such as a fingerprint or face scan count as something you are, one of the factor types the service accepts.

"Apps that already sign in with Microsoft Entra ID must be rewritten before they can show Microsoft Entra multifactor authentication prompts." is No: you don't need to change apps and services to use Microsoft Entra multifactor authentication, because the verification prompts are part of the Microsoft Entra sign-in, which requests the MFA challenge when needed. Apps that don't use Entra sign-in are outside this statement.

[Describe Azure authentication methods](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/3-authentication-methods)
</details>

## Question #142

You need employees to reach their eight cloud apps with one set of work credentials instead of a password per app. Which Microsoft Entra ID feature should you use?

- **A.** Multifactor authentication
- **B.** Conditional Access
- **C.** Self-service password reset
- **D.** Single sign-on

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Single sign-on (SSO) lets users sign in with one set of credentials and then open every assigned application without signing in again. With federated single sign-on to Microsoft Entra ID, the apps no longer manage separate usernames and passwords, which removes the separate password for each app.

Multifactor authentication asks for an extra factor during sign-in; it makes a sign-in stronger but does not reduce the number of credentials. Self-service password reset lets users reset a password themselves, which still leaves a password for each app. Conditional Access allows or denies access based on signals such as the user, the location and the device, so it decides whether a sign-in goes through and does not merge credentials.

[What is single sign-on in Microsoft Entra ID?](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/what-is-single-sign-on)
</details>

## Question #143

Your security team wants sign-in attempts to the payroll app from countries where your company has no offices to be blocked. What should you configure?

- **A.** Azure role-based access control
- **B.** Microsoft Entra Conditional Access
- **C.** Azure Policy
- **D.** Microsoft Entra multifactor authentication

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Microsoft Entra Conditional Access collects signals during sign-in, such as where the user is, and then allows the request, denies it, or asks for multifactor authentication. A policy that blocks access from the countries or regions you select refuses sign-ins to the payroll app from countries where your company has no offices.

Azure role-based access control grants permissions through roles assigned at a scope; it controls what a user can do with Azure resources and does not look at where a sign-in comes from. Azure Policy creates and assigns policies that control or audit the configuration of Azure resources, not user sign-ins. Microsoft Entra multifactor authentication asks for an extra form of authentication during sign-in, but on its own it does not block a sign-in because of its location.

[Describe Azure conditional access](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/5-conditional-access)
</details>

## Question #144

Your company is planning its Azure security around the defense-in-depth model. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A perimeter firewall can identify malicious attacks against your network and alert you to them.
2. Encrypting all internet traffic is the primary purpose of perimeter firewalls.
3. Defense in depth places encryption of data in transit at the data layer.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"A perimeter firewall can identify malicious attacks against your network and alert you to them." is Yes: at the perimeter layer, Microsoft advises using perimeter firewalls to identify and alert on malicious attacks against your network, next to DDoS protection. "Defense in depth places encryption of data in transit at the data layer." is Yes: the data layer is where Microsoft says to protect data with encryption at rest and encryption in transit.

"Encrypting all internet traffic is the primary purpose of perimeter firewalls." is No: the perimeter layer protects against network-based attacks by identifying them, eliminating their impact and alerting you, and that is the job Microsoft gives perimeter firewalls. Encrypting data in transit is a separate control that belongs to the data layer.

[Describe defense-in-depth](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/8-describe-defense-depth)
</details>

## Question #145

Your security lead says one strong perimeter firewall is enough. Which benefit of defense in depth argues against relying on a single control?

- **A.** It encrypts data at the perimeter
- **B.** It slows attacks that pass a layer
- **C.** It removes the need for alerts
- **D.** It shifts security duties to Microsoft

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Defense in depth uses a series of layers so that if one layer is breached, a later layer is already in place to prevent further exposure. This removes reliance on any single layer of protection and slows down an attack, which is what "It slows attacks that pass a layer" describes and why one firewall is not enough.

"It encrypts data at the perimeter" is wrong because encryption at rest and in transit is a control of the data layer, while the perimeter layer uses DDoS protection and perimeter firewalls. "It removes the need for alerts" is wrong because the layered design provides alert information that security teams act upon. "It shifts security duties to Microsoft" is wrong because the layers are a guideline for your own security configuration decisions in all of the layers of your applications.

[Describe defense-in-depth](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/8-describe-defense-depth)
</details>

## Question #146

Match each security control to the defense-in-depth layer where it belongs. Each value may be used once, more than once, or not at all.

1. Filter large-scale traffic floods before they make a system unavailable to users
2. Detect malicious attacks arriving from outside the network and raise alerts
3. Split resources into segments and deny communication between them by default
4. Keep virtual machines patched and run endpoint protection on them

- **A.** Perimeter layer
- **B.** Network layer
- **C.** Compute layer
- **D.** Data layer
- **E.** Identity and access layer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B, 4-C

The Perimeter layer fits "Filter large-scale traffic floods before they make a system unavailable to users", because it uses DDoS protection to filter large-scale attacks. The Perimeter layer also fits "Detect malicious attacks arriving from outside the network and raise alerts", where perimeter firewalls identify and alert on attacks. The Network layer fits "Split resources into segments and deny communication between them by default", because it limits communication between resources through segmentation and access controls. The Compute layer fits "Keep virtual machines patched and run endpoint protection on them".

The common mistake is to put segmentation at the perimeter: the perimeter faces attacks from outside, while the Network layer limits traffic between your own resources. The Data layer and the Identity and access layer are not used here: they cover access to data, and sign-in, access and auditing.

[Describe defense-in-depth](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/8-describe-defense-depth)
</details>

## Question #147

You are choosing where to deploy resources in Azure. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. You can choose which Azure region your selected region is paired with.
2. East US and West US are two separate Azure regions that you can deploy resources to.
3. One Azure region can contain several datacenters that are linked by a low-latency network.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-A

"East US and West US are two separate Azure regions that you can deploy resources to." Yes: Microsoft's own region pair example uses Azure compute resources in East US and Azure OpenAI resources in West US. "One Azure region can contain several datacenters that are linked by a low-latency network." Yes: a region contains at least one, but potentially multiple, datacenters that are nearby and networked together with a low-latency network.

"You can choose which Azure region your selected region is paired with." No: Microsoft pairs some Azure regions with another Azure region to form region pairs, and you can't choose your own pairs.

[What Are Azure Regions?](https://learn.microsoft.com/en-us/azure/reliability/regions-overview)
</details>

## Question #148

You plan disaster recovery for an app in an Azure region that has a pair. Which statement describes most Azure region pairs?

- **A.** Same region, in separate availability zones
- **B.** Same geography, picked by the customer
- **C.** Different geographies, for maximum distance
- **D.** Same geography, at least 300 miles apart

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Same geography, at least 300 miles apart is right: Azure region pairs are typically at least 300 miles apart within the same geography, for example within Europe or within the US. The distance makes it unlikely that one natural disaster, power outage, or network outage affects both regions, so the pair can provide reliable services and data redundancy.

Same region, in separate availability zones describes availability zones, which are made up of one or more datacenters inside one region; an event can be large enough to affect several zones in a region, which is why region pairs exist. Same geography, picked by the customer is wrong because Microsoft forms the pairs and you can't choose your own. Different geographies, for maximum distance is wrong because pairs stay within one geography for data residency, with Brazil South as the exception.

[Describe Azure physical infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/5-describe-azure-physical-infrastructure/)
</details>

## Question #149

You created a resource group whose name breaks your company's new naming convention, and all of its resources support being moved. Which action gets them under a compliant name?

- **A.** Nesting it inside a group with the right name
- **B.** Changing the name in the resource group's properties
- **C.** Creating a new group and moving the resources

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Resource groups can't be renamed after they are created, which is why a clear naming convention matters from the start. Creating a new group and moving the resources works: you give the new resource group a compliant name and move the resources into it, because Azure lets you move resources between resource groups, although not every resource type supports a move.

Nesting it inside a group with the right name isn't possible, because resource groups can't be nested. Changing the name in the resource group's properties fails for the reason behind the problem itself: a resource group's name is fixed once it is created.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure/)
</details>

## Question #150

Your company has several Azure subscriptions and wants to organize and govern its resources. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. One Azure RBAC assignment on a management group is inherited by all the subscriptions under it.
2. A resource group can be placed inside another resource group.
3. A resource can belong to two resource groups at the same time.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"One Azure RBAC assignment on a management group is inherited by all the subscriptions under it." is Yes: management groups sit above subscriptions, and one Azure RBAC assignment on the group is inherited by the sub-management groups, subscriptions, resource groups, and resources underneath. "A resource group can be placed inside another resource group." is No: resource groups can't be nested.

"A resource can belong to two resource groups at the same time." is No: a resource in a resource group can't belong to a second group; you can move some resources between groups, but a resource is only associated with one group at a time.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure)
</details>

## Question #151

You place three web server VMs in an availability set to reduce the impact of a hardware failure. What are you charged for?

- **A.** The virtual machines in the set
- **B.** The virtual machines and the set itself
- **C.** The set and each of its fault domains

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

You pay for the virtual machines in the set: availability sets themselves don't add cost, and the charge comes from the VM instances. Grouping the three web servers across fault domains and update domains improves their resiliency inside the region without a separate charge for the set.

The virtual machines and the set itself is wrong because the availability set carries no charge of its own. The set and each of its fault domains is wrong too: a fault domain is a group of VMs that share a potential power or network failure point, and neither the set nor its domains is billed.

[Describe Azure virtual machines](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/2-virtual-machines/)
</details>

## Question #152

You are provisioning an Azure virtual machine to run a reporting tool. Which two choices do you make as part of provisioning?

- **A.** The hypervisor version on the host
- **B.** The VM size, such as cores and RAM
- **C.** The specific datacenter in the region
- **D.** The storage disks for the VM

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

When you provision a VM, you choose resources such as its size (purpose, number of processor cores, and amount of RAM), its storage disks, and its networking, such as the virtual network, public IP address, and ports. The VM size, such as cores and RAM, and the storage disks for the VM are both choices you make for the reporting server.

The hypervisor version on the host isn't yours to pick, because in IaaS the provider manages the physical infrastructure and the virtualization layer. The specific datacenter in the region isn't a choice either: Azure groups its datacenters into regions and availability zones, and you don't interact with individual datacenters directly.

[Describe Azure virtual machines](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/2-virtual-machines/)
</details>

## Question #153

A traveling field engineer needs to reach a database VM in an Azure virtual network from a laptop. What should you configure?

- **A.** Azure ExpressRoute
- **B.** Point-to-site VPN
- **C.** VNet-to-VNet connection
- **D.** Virtual network peering

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A point-to-site VPN lets you create a secure connection to a virtual network from an individual client computer, which suits people who connect from a remote location such as home or a conference. Point-to-site connections don't require an on-premises public-facing IP address or a VPN device, so the engineer can connect from the laptop wherever they work.

Azure ExpressRoute extends an on-premises network into the Microsoft cloud over a private connection through a connectivity provider, which a laptop on the road doesn't have. A VNet-to-VNet connection uses a VPN gateway to link one virtual network to another virtual network, not to a single computer. Virtual network peering connects two or more Azure virtual networks so they appear as one, which gives a remote laptop no way in.

[About Azure Point-to-Site VPN connections](https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-about)
</details>

## Question #154

Select the answer that correctly completes the sentence. Customers in several countries must call your Azure-hosted API over the internet without a VPN, so the API needs a ____.

- **A.** private endpoint
- **B.** public endpoint
- **C.** service endpoint
- **D.** private IP address

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Public endpoints have a public IP address and can be accessed from anywhere in the world, so customers in several countries can reach the API over the internet without a VPN.

A private endpoint exists within a virtual network and has a private IP address from that network's address space, so internet clients can't reach it directly. A service endpoint connects a virtual network to Azure resource types such as Azure SQL databases and storage accounts to improve security and routing; it doesn't open the API to internet clients. A private IP address comes from a range that exists only within the virtual network and isn't internet routable.

[Describe Azure virtual networking](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/2-virtual-network/)
</details>

## Question #155

What is the main purpose of an Azure private endpoint?

- **A.** Accept incoming connections from the internet through a public IP address
- **B.** Reach a service such as Azure Storage without sending traffic over the public internet
- **C.** Filter traffic between subnets with allow and deny rules
- **D.** Connect two virtual networks so their resources communicate privately

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A private endpoint is a network interface that uses a private IP address from your virtual network and connects you privately and securely to a service such as Azure Storage. Traffic between the clients and the storage account then travels over the virtual network and the Microsoft backbone network, so traffic that uses the endpoint stays off the public internet. Creating a private endpoint doesn't by itself block the storage account's public endpoint, which you can close with the storage firewall.

Accepting incoming connections from the internet through a public IP address is the opposite of what a private endpoint does. Filtering traffic between subnets with allow and deny rules is the job of a network security group. Connecting two virtual networks so their resources communicate privately describes virtual network peering; a storage account isn't a virtual network, so peering doesn't reach it.

[Use private endpoints](https://learn.microsoft.com/en-us/azure/storage/common/storage-private-endpoints)
</details>

## Question #156

Your app stores orders in Azure Storage. Data must stay readable and writable if an availability zone fails, and copies must stay in one region. Which redundancy option fits?

- **A.** Geo-redundant storage (GRS)
- **B.** Locally redundant storage (LRS)
- **C.** Geo-zone-redundant storage (GZRS)
- **D.** Zone-redundant storage (ZRS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Zone-redundant storage (ZRS) copies your data synchronously across availability zones in the primary region, so the data stays available for read and write operations even if one zone is unavailable. Microsoft recommends ZRS for high availability within a region and when replication must stay within a country or region.

Geo-redundant storage (GRS) and geo-zone-redundant storage (GZRS) both copy data asynchronously to a secondary region, which breaks the rule to keep copies in one region. Locally redundant storage (LRS) keeps all its replicas in a single datacenter in the primary region, so it protects against rack and drive failures but not against the loss of that datacenter.

[Describe Azure storage redundancy](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/3-redundancy/)
</details>

## Question #157

When you create a storage account, its account type decides which redundancy options you can pick. Match each description to the redundancy option it describes. Each value may be used once, more than once, or not at all.

1. Keeps three copies in a single datacenter in the primary region, with no secondary region
2. Copies data synchronously across availability zones, with no secondary region
3. Uses LRS in the primary region and lets you read the secondary region before failover
4. Uses ZRS in the primary region and LRS in a secondary region

- **A.** Locally redundant storage (LRS)
- **B.** Zone-redundant storage (ZRS)
- **C.** Geo-redundant storage (GRS)
- **D.** Read-access geo-redundant storage (RA-GRS)
- **E.** Geo-zone-redundant storage (GZRS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-D, 4-E

Locally redundant storage (LRS) matches "Keeps three copies in a single datacenter in the primary region, with no secondary region". Zone-redundant storage (ZRS) matches "Copies data synchronously across availability zones, with no secondary region". Read-access geo-redundant storage (RA-GRS) matches "Uses LRS in the primary region and lets you read the secondary region before failover". Geo-zone-redundant storage (GZRS) matches "Uses ZRS in the primary region and LRS in a secondary region". Which of these you can pick depends on the account type: a standard general-purpose v2 account supports all six redundancy options, while the premium account types support fewer.

Geo-redundant storage (GRS) is the value left over and the common mistake for the read-access description: GRS also copies data to a secondary region and uses LRS in both regions, but that secondary data isn't readable unless a failover occurs.

[Describe Azure storage redundancy](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/3-redundancy)
</details>

## Question #158

Your lab ships 70 TB of files into Azure with a Data Box import order. What happens to the device disks after the upload?

- **A.** They're kept sealed as an offline backup
- **B.** They're shipped back to you with a copy
- **C.** They're securely wiped clean
- **D.** They become the storage for your account

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

They're securely wiped clean: once the data from an import order is uploaded to Azure, the disks on the Data Box are wiped clean in accordance with NIST 800-88r1 standards, an industry data-erasure guideline. Data Box works in both directions: you can order it to import data into Azure or to export data out, and for an export order the disks are erased once the device reaches the Azure datacenter.

They're kept sealed as an offline backup is wrong because the disks are wiped after the upload, so no copy remains on the device. They're shipped back to you with a copy is wrong for the same reason; you return the Data Box to Microsoft when the transfer is finished. They become the storage for your account is wrong because the data is uploaded from the device into Azure, and the device is then cleaned.

[Identify Azure data migration options](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/6-identify-azure-data-migration-options/)
</details>

## Question #159

Your company has two Microsoft Entra tenants and several Azure subscriptions. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Several of your Azure subscriptions can trust the same Microsoft Entra tenant at the same time.
2. An Azure subscription relies on its trusted tenant to authenticate the users who access its resources.
3. One Azure subscription can trust both Microsoft Entra tenants at the same time.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"Several of your Azure subscriptions can trust the same Microsoft Entra tenant at the same time." Yes: one Microsoft Entra tenant might be trusted by multiple subscriptions, while each subscription can trust a single directory, so the trust runs from one subscription to one tenant. "An Azure subscription relies on its trusted tenant to authenticate the users who access its resources." Yes: every Azure subscription has a trust relationship with a Microsoft Entra tenant and relies on that directory to authenticate and authorize security principals and devices.

"One Azure subscription can trust both Microsoft Entra tenants at the same time." No: a subscription can only trust a single directory, even when the company has several tenants.

[Add an existing Azure subscription to your tenant](https://learn.microsoft.com/en-us/entra/fundamentals/how-subscriptions-associated-directory)
</details>

## Question #160

You are moving legacy line-of-business applications to Azure virtual machines and do not want to deploy or patch domain controllers. Which two capabilities does Microsoft Entra Domain Services provide?

- **A.** Domain join of virtual machines
- **B.** Direct sync from on-premises Active Directory, bypassing Microsoft Entra ID
- **C.** Group Policy for joined machines
- **D.** Write-back of objects to Microsoft Entra ID

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Microsoft Entra Domain Services provides managed domain services such as domain join, group policy, LDAP and Kerberos or NTLM authentication without you deploying or maintaining domain controllers. Domain join of virtual machines and Group Policy for joined machines are both features that the applications, services and virtual machines connected to the managed domain can use, which suits legacy applications that cannot use modern authentication.

Direct sync from on-premises Active Directory, bypassing Microsoft Entra ID, isn't a Domain Services capability: Microsoft Entra Connect synchronizes user identities from on-premises Active Directory to Microsoft Entra ID, and Domain Services then receives those identities from Microsoft Entra ID. Write-back of objects to Microsoft Entra ID does not happen, because a managed domain performs a one-way synchronization from Microsoft Entra ID, and resources created directly in the managed domain are not synchronized back.

[Describe Azure directory services](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/2-directory-services/)
</details>

## Question #161

Your hospital enables Microsoft Entra multifactor authentication for its nursing staff. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A nurse can approve a sign-in request through a notification in the Microsoft Authenticator app.
2. A nurse can complete the second verification step by answering password reset security questions.
3. A one-time code from a third-party authenticator app can serve as the additional verification.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"A nurse can approve a sign-in request through a notification in the Microsoft Authenticator app." Yes: Microsoft Authenticator is one of the verification methods for Microsoft Entra multifactor authentication, and users can choose a mobile app notification as their additional form of authentication. "A one-time code from a third-party authenticator app can serve as the additional verification." Yes: OATH software tokens are on the list of verification methods, and third-party applications that use OATH TOTP to generate codes can be used as well as the Microsoft Authenticator app.

"A nurse can complete the second verification step by answering password reset security questions." No: security questions aren't used as an authentication method during a sign-in event. They can be used during self-service password reset to confirm who you are, and they are not among the verification methods for multifactor authentication, such as Microsoft Authenticator, passkeys, OATH tokens and voice calls.

[Microsoft Entra multifactor authentication overview](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-mfa-howitworks)
</details>

## Question #162

Your company uses single sign-on for its cloud services, with a password as the only sign-in check. An attacker steals one user's password. What can the attacker reach?

- **A.** Only the app used to sign in
- **B.** The user's connected apps
- **C.** Nothing until each app asks again

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Single sign-on lets a user sign in once and access multiple trusted applications, and it is only as secure as the initial authenticator, because the subsequent connections are all based on the security of that first authentication. With a stolen password as the only check, the attacker passes the initial sign-in and so reaches the user's connected apps.

Only the app used to sign in is wrong: the later connections to the other apps rely on that same sign-in instead of a new check. Nothing until each app asks again is wrong: SSO ties access to one identity and removes the separate per-app passwords that would cause such prompts, which is why it reduces password sprawl.

[Describe Azure authentication methods](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/3-authentication-methods/)
</details>

## Question #163

You assign a support team the Reader role on a resource group. A week later, a developer adds a new virtual machine to that group. What access does the team have to the new virtual machine?

- **A.** No access until assigned directly
- **B.** Owner access to the new machine
- **C.** Read access through inheritance
- **D.** Access to the group but not its VMs

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure RBAC is hierarchical: access granted at a parent scope is inherited by its child scopes, and a resource group is the parent of the resources inside it. The Reader assignment on the resource group therefore covers the new virtual machine once it is in the group, so the team has read access through inheritance with no extra step.

No access until assigned directly is wrong, because lower levels inherit role permissions from higher levels and no separate assignment on the virtual machine is needed. Owner access to the new machine is wrong, because inheritance passes on the permissions of the assigned role, here Reader, whoever created the machine. Access to the group but not its VMs is wrong, because granting access on a resource group applies to all of its resources.

[Describe Azure role-based access control](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/6-role-based-access-control)
</details>

## Question #164

Your team associates a network security group with the subnet that hosts an internal reporting application. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. The network security group can allow or deny traffic by source IP address, port and protocol.
2. The network security group can decrypt HTTPS traffic to inspect its content before allowing it.
3. A network security group can be associated only with a subnet, not with a network interface.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"The network security group can allow or deny traffic by source IP address, port and protocol." Yes: a network security group contains inbound and outbound security rules that allow or block traffic based on factors such as source and destination IP address, port and protocol.

"The network security group can decrypt HTTPS traffic to inspect its content before allowing it." No: network security group rules are evaluated on the five-tuple of source, source port, destination, destination port and protocol, so they filter traffic without looking inside it, and they don't encrypt or decrypt anything. Decrypting HTTPS traffic for inspection is TLS inspection, a feature of Azure Firewall Premium. "A network security group can be associated only with a subnet, not with a network interface." No: a network security group can be associated with a subnet or with a network interface, and it filters traffic for the resources it covers.

[Azure network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
</details>

## Question #165

A customer contract requires you to track, over time, which controls of an industry standard your Azure workloads fail. Which service should you use?

- **A.** Microsoft Service Trust Portal
- **B.** Microsoft Sentinel
- **C.** Azure Service Health
- **D.** Microsoft Defender for Cloud

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Microsoft Defender for Cloud continuously assesses your resources against compliance controls and identifies issues that block a compliance certification. Its regulatory compliance dashboard helps you focus on gaps in a standard and monitor compliance over time, which is the tracking the contract asks for.

Microsoft Service Trust Portal gives access to content about Microsoft's own security, privacy and compliance practices, which describes Microsoft's cloud services rather than the workloads you deployed. Microsoft Sentinel is a cloud-native security information and event management (SIEM) solution built for threat detection, investigation, response and hunting, not for assessing resources against a standard's controls. Azure Service Health reports outages, planned maintenance and health advisories for the Azure services and regions you use.

[Improve regulatory compliance in Microsoft Defender for Cloud - Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/regulatory-compliance-dashboard)
</details>

## Question #166

Match each security task to the Microsoft Defender for Cloud component that performs it. Each value may be used once, more than once, or not at all.

1. Find misconfigurations in cloud resources and get recommendations that raise the secure score
2. Detect threats against running virtual machines, containers and databases
3. Assess Azure, AWS and GCP resources against security standards
4. Manage code-level security across pipelines and code repositories

- **A.** Cloud Security Posture Management (CSPM)
- **B.** Cloud Workload Protection Platform (CWPP)
- **C.** Development Security Operations (DevSecOps)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A, 4-C

Cloud Security Posture Management (CSPM) checks and improves the security posture of cloud resources, so it performs "Find misconfigurations in cloud resources and get recommendations that raise the secure score" and "Assess Azure, AWS and GCP resources against security standards": Defender for Cloud continually assesses Azure, AWS and GCP environments against security standards, issues recommendations to reduce misconfigurations, and tracks the result in a secure score. Cloud Workload Protection Platform (CWPP) performs "Detect threats against running virtual machines, containers and databases", because it defends workloads such as virtual machines, containers and databases from threats. Development Security Operations (DevSecOps) performs "Manage code-level security across pipelines and code repositories".

The common mistake is to send threat detection to CSPM. Posture management assesses configurations and recommends fixes, while workload protection defends the running workloads from threats.

[Microsoft Defender for Cloud Overview - Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)
</details>

## Question #167

Your company plans to serve customers from Azure regions in China. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Microsoft directly operates and maintains the datacenters that host the Azure regions in China.
2. Azure in China is a physically separated instance of cloud services located in China.
3. Azure in China has full feature parity with the services of global Azure.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-B

"Azure in China is a physically separated instance of cloud services located in China." Yes: Microsoft describes Microsoft Azure operated by 21Vianet in these terms, and its China regions are among the sovereign regions, which are isolated from the main instance of Azure.

"Microsoft directly operates and maintains the datacenters that host the Azure regions in China." No: Azure in China is independently operated and transacted by 21Vianet, through a partnership in which Microsoft doesn't directly maintain the datacenters. "Azure in China has full feature parity with the services of global Azure." No: Microsoft states that Azure in China has a feature parity gap, although the gap is narrowing.

[Microsoft Azure in China](https://learn.microsoft.com/en-us/azure/china/overview-operations)
</details>

## Question #168

Your app runs in both regions of an Azure region pair. How does Azure aim to roll out planned updates?

- **A.** To both regions together
- **B.** One region at a time
- **C.** After your team approves them

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Microsoft says planned Azure updates are rolled out to paired regions one region at a time to minimize downtime and the risk of an application outage. Region pairs help in a wide outage too: if an extensive Azure outage occurs, one region out of every pair is prioritized so that at least one is restored as quickly as possible.

To both regions together would expose both copies of your app to the same update at once, which is the risk the one-region-at-a-time rollout is meant to avoid. After your team approves them is wrong because sequencing updates across the pair is a built-in advantage of region pairs that Azure applies itself.

[Describe Azure physical infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/5-describe-azure-physical-infrastructure/)
</details>

## Question #169

Select the answer that correctly completes the sentence. When compliance or legal rules require an instance of Azure isolated from the main instance, an organization can use ____.

- **A.** an availability zone
- **B.** a region pair
- **C.** a sovereign region
- **D.** a management group

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A sovereign region fits: sovereign regions are instances of Azure that are isolated from the main instance of Azure, and you may need one for compliance or legal purposes. Examples are the US government regions such as US Gov Virginia, operated by screened U.S. personnel, and the China regions available through a partnership between Microsoft and 21Vianet.

An availability zone consists of one or more physically separate datacenters inside an Azure region, and it protects against a datacenter failure without creating an isolated instance of Azure. A region pair links two regions for resilience, most of them in the same geography and at least 300 miles apart, and it is a failover relationship, not an isolated instance of Azure. A management group sits above subscriptions to apply governance conditions; it organizes your own resources and gives you no separate instance of Azure.

[Describe Azure physical infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/5-describe-azure-physical-infrastructure/)
</details>

## Question #170

You need an existing virtual machine billed under another subscription in the same tenant. What should you do?

- **A.** Move it to that subscription
- **B.** Tag it with that subscription
- **C.** Change its Azure region
- **D.** Add it to a management group

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Move it to that subscription: Azure resources can be moved across subscriptions when both subscriptions are in the same Microsoft Entra tenant and the resource type supports the move. Azure bills each subscription separately, so after the move the VM is billed under the other subscription.

Tag it with that subscription adds a key-value metadata label that helps identify the VM, but the VM stays where it is. Change its Azure region affects where the VM runs and has no effect on which subscription pays; a move between subscriptions does not change a region either. Add it to a management group is not possible, because you organize subscriptions into management groups, while a VM belongs to a resource group.

[Move Azure resources to a new resource group or subscription](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription)
</details>

## Question #171

You are assigned the Owner role on an Azure subscription. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. The Owner role lets you manage all resources in the subscription and assign roles to others.
2. The Contributor role lets you assign roles to others in the same way as the Owner role.
3. A role assigned to you at the subscription scope applies to the resource groups and resources inside that subscription.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"The Owner role lets you manage all resources in the subscription and assign roles to others." Yes: the Owner built-in role grants full access to manage all resources, including the ability to assign roles in Azure RBAC.

"The Contributor role lets you assign roles to others in the same way as the Owner role." No: Contributor grants full access to manage all resources but does not allow you to assign roles in Azure RBAC. "A role assigned to you at the subscription scope applies to the resource groups and resources inside that subscription." Yes: scopes are structured in a parent-child relationship, and lower levels inherit role permissions from higher levels.

[Azure built-in roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)
</details>

## Question #172

Match each description to the Azure scope it describes. Each value may be used once, more than once, or not at all.

1. Is the parent of resource groups
2. Can be nested up to six levels deep
3. Directly contains virtual machines and storage accounts
4. Is the parent of subscriptions

- **A.** Resource group
- **B.** Management group
- **C.** Region
- **D.** Subscription
- **E.** Resource

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-D, 2-B, 3-A, 4-B

From the top down, the scopes are management groups, then subscriptions, then resource groups, then resources. Management group fits both "Can be nested up to six levels deep" and "Is the parent of subscriptions": management groups sit above subscriptions, and they can be nested up to six levels deep, not counting the root level or the subscription level. Subscription fits "Is the parent of resource groups", because resource groups go into subscriptions. Resource group fits "Directly contains virtual machines and storage accounts", because these resources go into resource groups, and Microsoft states that every resource must belong to exactly one resource group. Subscription does not fit it, because a subscription holds resource groups, and the virtual machines and storage accounts sit inside those groups.

Region matches no description: a region is a geographical area that contains one or more datacenters, and it is no level of the management hierarchy. Resource matches no description either: a resource is the basic building block of Azure and sits at the bottom of the hierarchy, inside a resource group.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure/)
</details>

## Question #173

Contractors need Windows apps on their own devices, hosted in Azure with Microsoft Entra ID sign-in. Which service fits?

- **A.** Azure App Service
- **B.** Azure Virtual Desktop
- **C.** Azure Container Instances
- **D.** Azure Files

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure Virtual Desktop virtualizes desktops and applications in Azure and lets users securely reach Windows desktops and apps from many device types and locations. Apps and data can stay in Azure-hosted sessions instead of on local devices, and the service integrates with Microsoft Entra ID for identity and access controls. Microsoft names contractors among the distributed users it suits.

Azure App Service hosts web apps, background jobs, mobile back ends, and APIs that you build, and it gives users no Windows desktop session. Azure Container Instances runs containers you upload without managing virtual machines, which suits application components and offers users no desktop. Azure Files offers managed file shares over SMB or NFS; it stores files and runs no apps for users.

[Describe Azure virtual desktop](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/4-virtual-desktop/)
</details>

## Question #174

Your team builds a shopping app. Which two parts can Azure App Service host without your team managing servers? Each correct answer presents a complete solution.

- **A.** Its REST API
- **B.** Virtual desktops for staff
- **C.** Its mobile app back end
- **D.** A managed Kubernetes cluster

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Azure App Service is an HTTP-based service for hosting web applications, REST APIs, and mobile back ends while Azure keeps the environment up and running. The app styles it hosts are web apps, API apps, WebJobs, and mobile apps, so its REST API and its mobile app back end both run on App Service with deployment, scaling, and load balancing built in.

Virtual desktops for staff are the job of Azure Virtual Desktop, a desktop and application virtualization service. A managed Kubernetes cluster comes from Azure Kubernetes Service (AKS), a container orchestration service that manages the lifecycle of a fleet of containers.

[Describe application hosting options](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/7-describe-application-hosting-options/)
</details>

## Question #175

You need encrypted traffic between an on-premises datacenter and an Azure virtual network that crosses the public internet. Which Azure service should you use?

- **A.** Azure ExpressRoute
- **B.** Azure VPN Gateway
- **C.** Azure DNS
- **D.** Azure Bastion

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure VPN Gateway links an on-premises datacenter with a virtual network over a site-to-site connection. All data transfer is encrypted inside a private tunnel as it crosses the internet.

Azure ExpressRoute is a private connection through a connectivity provider and does not go over the public internet. Azure DNS hosts DNS domains and provides name resolution, so it does not carry network traffic between sites. Azure Bastion gives secure RDP and SSH access to virtual machines from the Azure portal or a client, so it does not connect two networks.

[Describe Azure virtual private networks](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/3-virtual-private-networks)
</details>

## Question #176

A podcast site streams audio episodes to listeners. Which Azure storage service is ideal for storing and streaming them?

- **A.** Azure Files
- **B.** Azure Queue Storage
- **C.** Azure Blob Storage
- **D.** Azure Disk Storage

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure Blob Storage is an unstructured object storage service for large volumes of text or binary data, and streaming video and audio is one of the uses Microsoft lists as ideal for Blob Storage. Listeners' apps can reach each episode by URL over HTTP or HTTPS.

Azure Files offers managed file shares that clients mount over SMB or NFS; apps can also reach it through REST APIs, but streaming video and audio is listed among the uses of Blob Storage, while Azure Files is built for shared file access. Azure Queue Storage stores large numbers of messages for asynchronous processing between app components. Azure Disk Storage provides block-level volumes for Azure VMs.

[Describe Azure storage services](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/4-describe-azure-storage-services/)
</details>

## Question #177

Which redundancy option keeps data writable if any one availability zone fails and copies it to a secondary region?

- **A.** Zone-redundant storage (ZRS)
- **B.** Read-access geo-redundant storage (RA-GRS)
- **C.** Geo-zone-redundant storage (GZRS)
- **D.** Geo-redundant storage (GRS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Geo-zone-redundant storage (GZRS) uses ZRS in the primary region, copying data across three availability zones, and replicates the data to the paired secondary region. Because the primary copies are zone redundant, data stays available for read and write operations even if one zone is unavailable.

Zone-redundant storage (ZRS) keeps data writable through a zone outage, but it keeps every copy in the primary region. Geo-redundant storage (GRS) does copy data to a secondary region, but it uses LRS in the primary region, so all primary replicas stay in one datacenter; if that location fails, you fail over to the secondary region instead of writing on. Read-access geo-redundant storage (RA-GRS) is GRS with read access to the secondary region before failover, which adds reads during an outage but leaves the primary copies in one datacenter.

[Describe Azure storage redundancy](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/3-redundancy/)
</details>

## Question #178

You create a storage account named salesdata. Match each need to the endpoint host name an app should use. Each value may be used once, more than once, or not at all.

1. Serve product images directly to a browser
2. Stream marketing videos to website visitors
3. Mount a shared drive over SMB
4. Send messages between app components

- **A.** salesdata.blob.core.windows.net
- **B.** salesdata.file.core.windows.net
- **C.** salesdata.queue.core.windows.net
- **D.** salesdata.table.core.windows.net

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B, 4-C

Each storage service has its own endpoint, formed from the unique account name and the service endpoint, and the host name of that endpoint is what these values show. salesdata.blob.core.windows.net is the Blob Storage endpoint, and it fits both "Serve product images directly to a browser" and "Stream marketing videos to website visitors", two uses Microsoft lists for Blob Storage. salesdata.file.core.windows.net is the Azure Files endpoint and fits "Mount a shared drive over SMB". salesdata.queue.core.windows.net is the Queue Storage endpoint and fits "Send messages between app components".

salesdata.table.core.windows.net matches no need: it is the Table Storage endpoint, for structured, non-relational NoSQL data. A common mistake is to treat the account name as the whole address; the service part of the host name, such as blob or queue, decides which storage service an app reaches.

[Describe Azure storage accounts](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/2-accounts/)
</details>

## Question #179

Select the answer that correctly completes the sentence. An analyst who wants a graphical app on Linux to upload blobs and move them between accounts should use ____.

- **A.** AzCopy
- **B.** Azure Storage Explorer
- **C.** Azure File Sync
- **D.** Azure Data Box

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure Storage Explorer is a standalone app with a graphical interface for managing files and blobs in an Azure storage account. It runs on Windows, macOS, and Linux, lets you upload to Azure, download from Azure, or move data between storage accounts, and uses AzCopy on the back end to perform those tasks.

AzCopy is a command-line utility that copies blobs or files, so it does the same jobs without the graphical interface the analyst wants. Azure File Sync centralizes file shares in Azure Files while a local Windows file server stays in sync, which does not fit a Linux desktop app. Azure Data Box serves large-scale migration, far beyond uploading and moving individual blobs.

[Identify Azure file movement options](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/7-identify-azure-file-movement-options/)
</details>

## Question #180

A mobile app must sign employees in with work accounts and get access tokens. Which service provides this?

- **A.** Microsoft Entra ID
- **B.** Microsoft Entra Connect
- **C.** Microsoft Entra Domain Services
- **D.** Azure role-based access control

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Microsoft Entra ID is a cloud-based identity and access management service that provides authentication for users, devices, apps, and resources, and it lets users sign in to cloud applications that you develop. Through the Microsoft identity platform, it authenticates users and provides security tokens: an ID token, which the client app uses to authenticate the user, and an access token, which lets the app reach protected resources.

Microsoft Entra Connect synchronizes user identities between on-premises Active Directory and Microsoft Entra ID; it doesn't sign users in to an app or issue tokens. Microsoft Entra Domain Services provides managed domain services like LDAP and Kerberos authentication for legacy applications that can't use modern authentication methods. Azure role-based access control is an authorization system that decides what an identity can do with Azure resources; it doesn't authenticate the users of your app.

[What is Microsoft Entra?](https://learn.microsoft.com/en-us/entra/fundamentals/whatis)
</details>

## Question #181

Your company is rolling out Microsoft Entra multifactor authentication. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Existing apps that already use Microsoft Entra sign-in must be modified before users can get Microsoft Entra multifactor authentication prompts.
2. Security defaults in Microsoft Entra ID require accounts with the Global Administrator role to complete multifactor authentication.
3. Microsoft Entra multifactor authentication can prompt regular, non-administrator users for extra verification at sign-in.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-A

"Security defaults in Microsoft Entra ID require accounts with the Global Administrator role to complete multifactor authentication." Yes: requiring administrators to do multifactor authentication every time they sign in is one of the security defaults controls, and Global Administrator is one of the listed roles, because highly privileged accounts have more access to your environment. "Microsoft Entra multifactor authentication can prompt regular, non-administrator users for extra verification at sign-in." Yes: you can enable it to prompt users and groups for additional verification during sign-in, and security defaults also require all users to register for it.

"Existing apps that already use Microsoft Entra sign-in must be modified before users can get Microsoft Entra multifactor authentication prompts." No: you don't need to change apps and services, because the verification prompts are part of the Microsoft Entra sign-in, which requests and processes the MFA challenge when needed.

[Configure Security Defaults for Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
</details>

## Question #182

Your company wants a leaked password alone to be insufficient for signing in. What should it enable?

- **A.** Single sign-on
- **B.** Multifactor authentication
- **C.** Self-service password reset
- **D.** Azure role-based access control

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Multifactor authentication (MFA) prompts a user for an extra factor during sign-in, such as a code sent to a phone or a fingerprint scan, so a compromised password alone isn't enough for access. An attacker who has the password still needs that second factor to complete the sign-in.

Single sign-on lets a user sign in once and reach multiple trusted apps; it is only as secure as that first sign-in, and SSO alone doesn't require an additional factor, so a leaked password could still complete that first sign-in. Self-service password reset lets users change or reset their own password without the help desk, which helps after a leak is found but doesn't block a sign-in with the leaked password. Azure role-based access control manages what an identity can do with Azure resources; it acts on access after authentication rather than adding a factor to it.

[Describe Azure authentication methods](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/3-authentication-methods/)
</details>

## Question #183

Which two options does Microsoft Entra ID support as passwordless authentication methods? Each correct answer presents a complete solution.

- **A.** Security defaults
- **B.** Windows Hello for Business
- **C.** Single sign-on
- **D.** FIDO2 security keys

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Microsoft Entra ID supports passwordless options such as Windows Hello for Business, the Microsoft Authenticator app, and FIDO2 security keys. Windows Hello for Business ties biometric and PIN credentials to the user's own Windows PC, and a FIDO2 security key is a hardware device that handles authentication, so there is no password that could be exposed or guessed.

Security defaults is a set of preconfigured protections, such as requiring all users to register for multifactor authentication; it adds checks to sign-in and isn't one of the passwordless options. Single sign-on lets a user sign in once and then reach multiple trusted apps; it is only as secure as the initial authenticator, which can still be a password, and it isn't one of the passwordless options either.

[Describe Azure authentication methods](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/3-authentication-methods/)
</details>

## Question #184

Which feature lets you give an admin Owner access to a subscription?

- **A.** Microsoft Entra ID Protection
- **B.** Microsoft Entra Conditional Access
- **C.** Azure role-based access control
- **D.** Azure Policy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure role-based access control (Azure RBAC) is an authorization system that helps you manage who has access to Azure resources, what they can do with those resources, and what areas they have access to. You give an admin Owner access by creating a role assignment, which combines a security principal, a role definition such as Owner, and a scope such as a subscription.

Microsoft Entra ID Protection detects and reports identity-based risks, such as risky sign-ins, and helps remediate them; it doesn't assign roles. Microsoft Entra Conditional Access applies if-then policies when a user wants to access a resource, such as requiring multifactor authentication, but it doesn't assign roles to anyone. Azure Policy compares resource properties with business rules and has no control over who holds a role.

[What is Azure role-based access control (Azure RBAC)?](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
</details>

## Question #185

You host a web app on an Azure virtual machine that sends data to customers over the internet. The virtual network also connects to an on-premises site. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. The VM's operating system can be configured to encrypt its internet traffic with TLS.
2. A site-to-site VPN can encrypt traffic between the VM's virtual network and an on-premises site.
3. Microsoft configures TLS inside the VM's operating system for you.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"The VM's operating system can be configured to encrypt its internet traffic with TLS." Yes: Customers can use Transport Layer Security (TLS) to protect data as it travels between Azure services and customer systems, and on an IaaS virtual machine you remain responsible for the operating system, so you configure TLS in the guest. "A site-to-site VPN can encrypt traffic between the VM's virtual network and an on-premises site." Yes: an Azure VPN gateway sends encrypted traffic between your virtual network and your on-premises location across a public connection.

"Microsoft configures TLS inside the VM's operating system for you." No: in IaaS the provider manages the physical infrastructure and virtualization layer, while you remain responsible for your virtual machines' operating systems, network configuration, applications, and access controls.

[Azure encryption overview](https://learn.microsoft.com/en-us/azure/security/fundamentals/encryption-overview)
</details>

## Question #186

Which service can keep VM management ports closed until a user requests access for a limited time?

- **A.** Azure DDoS Protection
- **B.** Microsoft Defender for Cloud
- **C.** Microsoft Entra Conditional Access
- **D.** Azure Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Just-in-time machine access is a feature of Microsoft Defender for Cloud, offered in Defender for Servers Plan 2. It locks down inbound traffic to management ports such as RDP and SSH, opens the selected ports for an approved request for a specified amount of time, and restores the network security groups to their previous state when that period expires.

Azure DDoS Protection defends publicly reachable resources against attacks that try to exhaust them, at network layers 3 and 4; it doesn't open ports on request. Microsoft Entra Conditional Access applies if-then policies when users sign in to apps and services, with no control over a VM's network ports. Azure Advisor recommends ways to improve cost, performance, reliability, and security, but it doesn't change port rules.

[Understand Just-in-time Virtual Machine Access - Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/just-in-time-access-overview)
</details>

## Question #187

Your agency is evaluating Azure Government for workloads subject to US government regulations. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Like Azure's China regions, Azure Government datacenters are maintained by a partner instead of Microsoft.
2. Azure Government runs in physically isolated datacenters and networks that are located in the US only.
3. Microsoft's access to systems that process Azure Government customer data is limited to screened US persons.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-A

"Azure Government runs in physically isolated datacenters and networks that are located in the US only." Yes: Azure Government uses physically isolated datacenters and networks located in the US only. "Microsoft's access to systems that process Azure Government customer data is limited to screened US persons." Yes: compared with global Azure, Microsoft adds contractual commitments that limit its own potential access to systems processing customer data to screened US persons.

"Like Azure's China regions, Azure Government datacenters are maintained by a partner instead of Microsoft." No: the China regions are the case where Microsoft works through 21Vianet and doesn't directly maintain the datacenters. The US government regions are network-isolated instances of Azure whose datacenters are operated by screened US personnel.

[Azure Government Overview](https://learn.microsoft.com/en-us/azure/azure-government/documentation-government-welcome)
</details>

## Question #188

Some Azure regions have no traditional region pair. What do these regions mainly rely on for resiliency?

- **A.** A paired region in another geography
- **B.** Backup datacenters that you supply
- **C.** Availability zones within the region
- **D.** A sovereign region kept on standby

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Many newer Azure regions, such as Italy North, Poland Central, and Israel Central, don't have a traditional region pair; they provide multiple availability zones and use them as their primary means of redundancy. Availability zones are physically separate datacenters within the region, set up so that if one zone goes down, the others continue working.

A paired region in another geography describes Brazil South, which does have a pair outside its geography; a region without a traditional pair has no partner region. Backup datacenters that you supply are no part of this design, because you don't interact with individual datacenters directly and Azure groups its own datacenters into regions and zones. A sovereign region kept on standby is wrong because sovereign regions are separate instances of Azure, isolated from the main instance and used for compliance or legal purposes.

[Azure Region Pairs and Nonpaired Regions](https://learn.microsoft.com/en-us/azure/reliability/regions-paired)
</details>

## Question #189

Select the answer that correctly completes the sentence. Azure's physical infrastructure starts with datacenters, which are ____.

- **A.** geographic areas that group several regions
- **B.** logical containers for related resources
- **C.** server facilities with dedicated power, cooling, and networking
- **D.** isolated Azure instances for government use

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure datacenters are facilities with servers arranged in racks, with dedicated power, cooling, and networking infrastructure, much like an on-premises datacenter at a far larger scale. You don't interact with them directly; Azure groups them into regions and availability zones.

Geographic areas that group several regions is wrong because the grouping runs the other way: a region is a geographical area that contains at least one datacenter. Logical containers for related resources describes resource groups, which belong to the management infrastructure. Isolated Azure instances for government use describes sovereign regions such as US Gov Virginia, which are whole instances of Azure that run in their own datacenters.

[Describe Azure physical infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/5-describe-azure-physical-infrastructure)
</details>

## Question #190

What must exist before anyone can create an Azure virtual machine in a resource group?

- **A.** A custom management group
- **B.** An availability set
- **C.** An Azure subscription
- **D.** A region pair

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Using Azure requires an Azure subscription: resources go into resource groups, and resource groups go into subscriptions, so a subscription must exist before you can create a virtual machine in a resource group. The subscription provides access to Azure products and services and serves as the billing unit.

A management group sits above subscriptions to apply governance across many of them, and a small environment doesn't need one. An availability set is optional, because you can run single VMs for testing, development, or minor tasks. A region pair is a relationship between regions that Azure assigns, and some regions have no traditional pair, yet you can still deploy resources there.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure)
</details>

## Question #191

You signed up for an Azure free account to try services for a small side project. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. When you're ready, you can upgrade your Azure free account to a paid subscription.
2. The credit card you gave at sign-up is charged as soon as you use any service.
3. The credit in an Azure free account can be used throughout its first 12 months.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"When you're ready, you can upgrade your Azure free account to a paid subscription." Yes: Microsoft says you can choose to upgrade your free account when you're ready, and you can also create a new subscription to pay for services beyond the limits of a free account.

"The credit card you gave at sign-up is charged as soon as you use any service." No: the credit card is used for identity verification only, and you aren't charged for any services until you upgrade to a paid subscription. "The credit in an Azure free account can be used throughout its first 12 months." No: the free account's credit is for the first 30 days; the 12 months apply to free access to popular Azure products.

[Get started with Azure accounts](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/3-get-started-azure-accounts)
</details>

## Question #192

Match each description to the Azure VM resiliency term it describes. Each value may be used once, more than once, or not at all.

1. VMs that may restart together when Azure applies planned maintenance
2. VMs that could fail together because they share power or network hardware
3. Physically separate datacenters in a region, each with independent power, cooling, and networking
4. Groups of identical, load-balanced VMs that scale out or in with demand

- **A.** Fault domain
- **B.** Update domain
- **C.** Availability zone
- **D.** Virtual machine scale set
- **E.** Region pair

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-C, 4-D

An availability set groups VMs by update domain and fault domain: an update domain fits "VMs that may restart together when Azure applies planned maintenance", and a fault domain fits "VMs that could fail together because they share power or network hardware". An availability zone fits "Physically separate datacenters in a region, each with independent power, cooling, and networking", and a virtual machine scale set fits "Groups of identical, load-balanced VMs that scale out or in with demand".

The common mistake is to swap the two domains: reboots during planned maintenance follow update domains, while shared power or network failures follow fault domains. Region pair is not used, because it generally links a region to another region in the same geography, so no description inside one region fits it.

[Describe Azure virtual machines](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/2-virtual-machines)
</details>

## Question #193

How does Azure Virtual Desktop reduce data exposure on contractors' personal laptops?

- **A.** It caches file shares on the laptop for fast access
- **B.** It lets apps and data remain in Azure-hosted sessions
- **C.** It uploads files from the laptop to a storage account
- **D.** It signs contractors in and controls their access to Azure resources

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure Virtual Desktop is a managed option for remote desktop access where desktops and apps stay in the cloud instead of on local devices. Because apps and data can remain in Azure-hosted sessions, it reduces data exposure on the contractors' laptops.

Caching file shares for fast access is what Azure File Sync does on a Windows Server, which places copies of files near the user, not on a personal laptop. Uploading files from a laptop to a storage account describes Azure Storage Explorer, which would put data movement through the laptop rather than reduce it. Signing users in and controlling access is the role of Microsoft Entra ID, which Azure Virtual Desktop integrates with but which does not host the apps.

[Describe Azure virtual desktop](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/4-virtual-desktop)
</details>

## Question #194

Which two setups can host a web app in Azure App Service? Each correct answer presents a complete solution.

- **A.** Python on a Linux host
- **B.** Node.js on a macOS host
- **C.** .NET on a Windows host
- **D.** Java on VMs you patch yourself

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

App Service supports Windows and Linux and multiple languages and frameworks, including .NET, .NET Core, Java, PHP, Python, and Node.js. Python on a Linux host and .NET on a Windows host both pair a supported language with a supported host operating system.

Node.js on a macOS host fails because the host operating system for App Service is either Windows or Linux, even though Node.js itself is supported. Java on VMs you patch yourself fails because App Service hosts your app without you managing infrastructure; Azure keeps the environment up and running while you focus on the app.

[Describe application hosting options](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/7-describe-application-hosting-options)
</details>

## Question #195

Which statement about the IP address range you define for an Azure virtual network is true?

- **A.** It's internet routable
- **B.** It must use private IP ranges
- **C.** Azure always assigns it automatically
- **D.** You can divide it into subnets

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

When you set up a virtual network, you define its IP address space, and you can divide that space into subnets, allocating part of the defined address space to each named subnet. Subnets let you segment the network, for example to filter traffic between them.

"It's internet routable" is wrong because the range exists only within the virtual network and isn't internet routable; internet access comes from a public IP address or a public load balancer. "It must use private IP ranges" is wrong because you can use either public or private IP address ranges. "Azure always assigns it automatically" is wrong because you define the address space yourself when you set up the network, unless you opt in to IP address pools that allocate it for you.

[Describe Azure virtual networking](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/2-virtual-network)
</details>

## Question #196

Your photo app sends millions of small resize requests, each under 64 KB, to background workers. Which service holds them?

- **A.** Azure Table Storage
- **B.** Azure Blob Storage
- **C.** Azure Queue Storage
- **D.** Azure Disk Storage

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure Queue Storage stores large numbers of messages so that background workers can process them later. A queue can hold millions of messages of up to 64 KB each and gives reliable messaging between application components. The app hands off each resize request, and the workers process it later.

Azure Table Storage is a NoSQL store for structured, non-relational data, with no messaging between components. Azure Blob Storage is object storage for large volumes of text or binary data, such as the photos themselves. Azure Disk Storage provides block-level volumes for Azure VMs.

[Describe Azure storage services](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/4-describe-azure-storage-services)
</details>

## Question #197

Why can a primary-region failure lose the newest writes in a storage account that uses geo-redundant storage?

- **A.** Each region holds a single copy
- **B.** Writes reach the secondary region first
- **C.** Secondary replication is asynchronous
- **D.** GRS keeps all replicas in one datacenter

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Data is replicated to the secondary region asynchronously, so if the primary region fails and can't be recovered, writes not yet copied are lost. The gap between the most recent writes to the primary region and the last write to the secondary region is the recovery point objective (RPO), which for Azure Storage is typically under 15 minutes.

"Each region holds a single copy" is wrong because GRS keeps three copies with LRS in the primary region and uses LRS in the secondary region as well. "Writes reach the secondary region first" reverses the order: data is copied three times in the primary region, then to the secondary. "GRS keeps all replicas in one datacenter" describes LRS alone, which keeps all three copies in a single datacenter, while GRS also copies the data to a second region.

[Describe Azure storage redundancy](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/3-redundancy)
</details>

## Question #198

Your company is choosing tools for moving and syncing files with Azure Storage. Match each need to the tool that meets it. Each value may be used once, more than once, or not at all.

1. Keep a Windows file server and an Azure file share synced in both directions
2. Copy blobs from one storage account to another with a command-line utility
3. Browse and manage blobs in a storage account through a graphical app on macOS
4. Keep frequently used files on a local server and rarely used files in the cloud

- **A.** AzCopy
- **B.** Azure Storage Explorer
- **C.** Azure File Sync
- **D.** Azure Data Box

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-C, 2-A, 3-B, 4-C

Azure File Sync fits "Keep a Windows file server and an Azure file share synced in both directions", because once installed on the Windows server it stays bi-directionally synced with Azure, and "Keep frequently used files on a local server and rarely used files in the cloud", which is its cloud tiering feature. AzCopy fits "Copy blobs from one storage account to another with a command-line utility". Azure Storage Explorer fits "Browse and manage blobs in a storage account through a graphical app on macOS", since this graphical app runs on Windows, macOS, and Linux.

The common mistake is to choose AzCopy for the two-way sync: AzCopy synchronization works in one direction only. Azure Data Box fits none of the needs, because it is a physical device for moving very large data sets when network bandwidth is limited.

[Identify Azure file movement options](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/7-identify-azure-file-movement-options)
</details>

## Question #199

Select the answer that correctly completes the sentence. To assess and move on-premises servers, databases, and web apps from one central portal, your company should use ____.

- **A.** Azure Arc
- **B.** Azure Data Box
- **C.** Azure Migrate
- **D.** Azure File Sync

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure Migrate (now named Azure Catalyst) functions as a hub for the assessment and migration of an on-premises datacenter to Azure, with a single portal to start, run, and track the migration. Its hub includes integrated options for discovery and assessment, server migration, database migration, and web app migration.

Azure Arc helps manage cloud environments, including private, hybrid, and multicloud ones, rather than assessing and moving workloads into Azure. Azure Data Box is a physical device shipped to you for transferring large amounts of data, with no assessment of servers or apps. Azure File Sync keeps a Windows file server synced with Azure Files, which covers file shares and leaves servers, databases, and web apps where they are.

[Identify Azure data migration options](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/6-identify-azure-data-migration-options)
</details>

## Question #200

Your company needs employees to sign in to cloud apps with their on-premises Active Directory accounts. What should you do?

- **A.** Make users change their passwords
- **B.** Deploy Microsoft Entra Connect
- **C.** Deploy Microsoft Entra Domain Services
- **D.** Enable multifactor authentication

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Microsoft Entra Connect synchronizes user identities between on-premises Active Directory and Microsoft Entra ID, so employees reach cloud apps with the accounts they already have and get a consistent experience on-premises and in the cloud. Without that connection, you maintain two separate identity sets.

Making users change their passwords adds work for them and leaves the accounts in the on-premises directory alone, so nothing reaches Microsoft Entra ID. Deploying Microsoft Entra Domain Services gives you a managed domain for legacy apps; it synchronizes one way from Microsoft Entra ID, so on-premises accounts reach it only through a sync tool such as Microsoft Entra Connect. Enabling multifactor authentication adds a second sign-in factor but synchronizes no accounts.

[Describe Azure directory services](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/2-directory-services)
</details>

## Question #201

Your company is reviewing what happens to its Microsoft Entra tenant when an Azure subscription expires. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Azure roles control access to Azure resources in the subscription.
2. When an Azure subscription expires, its associated Microsoft Entra tenant remains.
3. The owner of a subscription who associates it with an existing tenant is automatically assigned the Global Administrator role in that tenant.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"Azure roles control access to Azure resources in the subscription." Yes: Azure roles control access to Azure resources, while Microsoft Entra roles control access to directory resources such as users, groups, and domains. "When an Azure subscription expires, its associated Microsoft Entra tenant remains." Yes: the trusted tenant remains; it holds the identities and exists apart from any one subscription, while the expired subscription only blocks operations that create or update resources.

"The owner of a subscription who associates it with an existing tenant is automatically assigned the Global Administrator role in that tenant." No: the user who creates a Microsoft Entra tenant is assigned Global Administrator, but an owner who joins a subscription to an existing tenant isn't assigned that role.

[Add an existing Azure subscription to your tenant](https://learn.microsoft.com/en-us/entra/fundamentals/how-subscriptions-associated-directory)
</details>

## Question #202

Which passwordless sign-in method uses a phishing-resistant hardware device that typically connects through USB?

- **A.** Microsoft Authenticator app
- **B.** Windows Hello for Business
- **C.** FIDO2 security keys

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

FIDO2 security keys are phishing-resistant hardware devices, typically USB but also available with Bluetooth or NFC, that handle authentication without a username or password. A user registers the key and selects it at the sign-in screen, and because the hardware handles authentication, there's no password that could be exposed or guessed.

The Microsoft Authenticator app turns an iOS or Android phone into the sign-in factor: the user matches a number shown on screen and confirms with a biometric signal or PIN, with no separate hardware key. Windows Hello for Business ties biometric and PIN credentials to the user's own designated Windows PC, so it suits information workers at their own PC, not a portable USB device.

[Describe Azure authentication methods](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/3-authentication-methods)
</details>

## Question #203

Which two statements describe Windows Hello for Business?

- **A.** Uses biometric or PIN credentials
- **B.** Uses a phone app notification
- **C.** Ties credentials to the user's PC
- **D.** Uses a hardware key over NFC

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Windows Hello for Business is a passwordless option for information workers who have their own designated Windows PC. It uses biometric and PIN credentials, and those credentials are bound to that PC; built-in single sign-on then gives access to work resources on-premises and in the cloud.

"Uses a phone app notification" describes the Microsoft Authenticator app, which turns an iOS or Android phone into the sign-in factor: the user gets a notification, matches a number, and confirms with a biometric signal or PIN. "Uses a hardware key over NFC" describes FIDO2 security keys, phishing-resistant hardware devices that are typically USB but also available with Bluetooth or NFC.

[Describe Azure authentication methods](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/3-authentication-methods)
</details>

## Question #204

You are planning who can reach your company's Azure resources and apps. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. External users can sign in with social identities such as Google or Facebook accounts.
2. B2B collaboration requires you to create and manage a separate password for each guest.
3. Microsoft Entra Connect can sync user accounts from on-premises Active Directory to Microsoft Entra ID.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"External users can sign in with social identities such as Google or Facebook accounts." Yes: with Microsoft Entra External ID, external users can bring their own identities, including work accounts, government-issued identities, or social identities such as Google or Facebook. "Microsoft Entra Connect can sync user accounts from on-premises Active Directory to Microsoft Entra ID." Yes: Microsoft Entra Connect synchronizes user identities between on-premises Active Directory and Microsoft Entra ID, so the same accounts work on-premises and in the cloud.

"B2B collaboration requires you to create and manage a separate password for each guest." No: business guests have no credentials in your organization. They authenticate with their home organization or identity provider, so you can invite a supplier's users without creating and managing separate local credentials for them.

[Microsoft Entra External ID Overview - Microsoft Entra External ID](https://learn.microsoft.com/en-us/entra/external-id/external-identities-overview)
</details>

## Question #205

Your company hosts apps for two clients. Which Azure item gives each client its own billing boundary?

- **A.** A resource group per client
- **B.** An Azure role assignment per client
- **C.** A subscription per client
- **D.** A tag per client

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A subscription is a billing boundary: it determines how an Azure account is billed, you can create several subscriptions for different billing requirements, and each subscription gets its own billing reports and cost tracking. A subscription per client gives each client its own billing boundary.

A resource group per client organizes the resources, but resource groups go into subscriptions and are billed through them. An Azure role assignment per client controls who has access to resources and what they can do with them; Azure RBAC manages access and has no effect on billing. A tag per client lets you group resources to report on costs and allocate internal cost centers, but tags don't create a separate billing boundary.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure)
</details>

## Question #206

Your security team tracks its secure score in Microsoft Defender for Cloud. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Remediating all the recommendations in a security control can raise your secure score.
2. Defender for Cloud can monitor only resources that run in Azure.
3. Defender for Cloud groups recommendations into security controls and calculates a secure score.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Remediating all the recommendations in a security control can raise your secure score." Yes: each security control shows a potential score increase, and when you remediate all of its recommendations, the score increases by those points. "Defender for Cloud groups recommendations into security controls and calculates a secure score." Yes: the score helps teams understand their posture and prioritize improvements.

"Defender for Cloud can monitor only resources that run in Azure." No: Defender for Cloud monitors cloud, on-premises, hybrid, and multicloud resources, including resources in AWS and GCP.

[Describe Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/9-describe-microsoft-defender-for-cloud)
</details>

## Question #207

Which description fits the primary purpose of Microsoft Defender for Cloud?

- **A.** Security information and event management (SIEM)
- **B.** Security posture management and threat protection
- **C.** Cloud access security broker (CASB)
- **D.** Identity and access management (IAM)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Microsoft Defender for Cloud is a security posture management and threat protection service for cloud, on-premises, hybrid, and multicloud resources. Microsoft also calls it a cloud-native application protection platform (CNAPP), a unified solution that combines multiple cloud security tools to protect applications across their entire lifecycle. Its three core components are Cloud Security Posture Management (CSPM), Development Security Operations (DevSecOps), and the Cloud Workload Protection Platform (CWPP).

Security information and event management (SIEM) describes Microsoft Sentinel, which supports threat detection, investigation, response, and proactive hunting. Cloud access security broker (CASB) functionality, such as shadow IT discovery and visibility into cloud app usage, is part of Microsoft Defender for Cloud Apps, which protects SaaS apps. Identity and access management (IAM) is the job of Microsoft Entra ID, Microsoft's cloud-based identity and access management service.

[Microsoft Defender for Cloud Overview - Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)
</details>

## Question #208

Your app must keep running if one datacenter fails, and all its resources must stay in one Azure region. Which option should you use?

- **A.** Region pairs
- **B.** Availability sets
- **C.** Availability zones

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Availability zones are made up of one or more physically separate datacenters within one Azure region, each with independent power, cooling, and networking, and each zone is an isolation boundary: if one zone goes down, the others keep working. Running redundant instances of the app in more than one zone lets it keep running through a datacenter failure without leaving the region.

Region pairs associate a region with another region, so a design that uses them spreads resources across regions rather than keeping all of them in one. Availability sets improve VM resiliency inside a region, but they are still susceptible to shared failures such as datacenter-level network outages, which can affect several fault domains at once.

[Describe Azure physical infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/5-describe-azure-physical-infrastructure/)
</details>

## Question #209

You are choosing a region for a new workload that must survive a zone outage. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Every Azure region supports availability zones.
2. A region that is enabled for availability zones has a minimum of three zones.
3. Some services might not support availability zones even in a region that provides them.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-A

"A region that is enabled for availability zones has a minimum of three zones." Yes: to ensure resiliency, a minimum of three separate availability zones are present in all availability zone-enabled regions. "Some services might not support availability zones even in a region that provides them." Yes: Microsoft notes that even when a region provides availability zones, some services might not support them in that region.

"Every Azure region supports availability zones." No: not all Azure regions currently support availability zones, so check the list of regions with availability zones before you choose one for a zone-resilient workload.

[Describe Azure physical infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/5-describe-azure-physical-infrastructure)
</details>

## Question #210

Select the answer that correctly completes the sentence. Each virtual network, database, or web app deployed in Azure is a ____.

- **A.** resource group
- **B.** resource
- **C.** resource provider
- **D.** management group

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

In Azure Resource Manager, a resource is a manageable item in Azure; VMs, web apps, databases, storage accounts, and virtual networks are all examples. Anything you create, provision, or deploy is a resource, the basic building block of Azure.

A resource group is a container that holds related resources for an Azure solution, so it holds these items instead of being one of them. A resource provider is a service that supplies Azure resources, such as Microsoft.Storage. A management group sits above subscriptions and organizes them for governance.

[What is Azure Resource Manager?](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
</details>

## Question #211

You need a separate billing boundary for your test environment, apart from production. What should you create for the test environment?

- **A.** A separate resource group
- **B.** A Cost Management budget
- **C.** A separate subscription
- **D.** A management group

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A subscription is a billing boundary: you can create multiple subscriptions for different billing requirements, and Azure reports each subscription's costs separately; whether it also gets its own invoice depends on the billing agreement. Subscriptions let you control billing separately from access, so a separate subscription for the test environment reports its costs apart from production.

A separate resource group only groups resources inside a subscription; resources go into resource groups, and resource groups go into subscriptions, so billing stays with the subscription. A Cost Management budget raises alerts when spending crosses thresholds you set, but it does not split the costs into a separate reporting boundary. A management group sits above subscriptions, and Microsoft advises using management groups for policy assignment versus billing purposes.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure/)
</details>

## Question #212

Your company is planning how to organize Azure for several teams. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. An Azure account can have more than one subscription, though only one is required.
2. You can place several subscriptions in one management group and apply policies to that group.
3. A single subscription can have two parent management groups at the same time.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"An Azure account can have more than one subscription, though only one is required." Yes: an account can have multiple subscriptions, but only one is required. "You can place several subscriptions in one management group and apply policies to that group." Yes: you organize subscriptions into management groups and apply governance conditions to the group, and all subscriptions in it inherit those conditions.

"A single subscription can have two parent management groups at the same time." No: each management group and subscription can have only one parent, so a subscription sits in exactly one place in the hierarchy.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure/)
</details>

## Question #213

You are planning resiliency for a set of virtual machines. Match each description to the option it describes. Each value may be used once, more than once, or not at all.

1. Spreads the VMs you add to it across fault domains and update domains, without automatic scaling
2. Physically separate datacenters within a single region
3. Associates a region with another region, usually in the same geography
4. Can change the number of VMs as demand changes

- **A.** Availability sets
- **B.** Availability zones
- **C.** Azure Virtual Machine Scale Sets
- **D.** Region pairs
- **E.** Azure Load Balancer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-D, 4-C

Availability sets fit "Spreads the VMs you add to it across fault domains and update domains, without automatic scaling": they group VMs by update domain and fault domain inside a region. Availability zones fit "Physically separate datacenters within a single region": zones are separated groups of datacenters in a region, and where a region supports them, zone-based designs are often preferred for that broader isolation. Region pairs fit "Associates a region with another region, usually in the same geography": Microsoft associates some regions this way, and most are paired with a region in the same geography at least 300 miles away. Azure Virtual Machine Scale Sets fit "Can change the number of VMs as demand changes", because scale sets can automatically scale out or in based on demand or schedules when you set that up.

The common mistake is to treat availability sets and zones as equal. An availability set improves resiliency inside a region, but it is still susceptible to shared failures such as datacenter-level network outages. Azure Load Balancer fits no row: it distributes traffic, and scale sets integrate with it, but it does not create or remove VMs.

[Describe Azure physical infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/5-describe-azure-physical-infrastructure)
</details>

## Question #214

Which VM series suits a low-cost build server that is mostly idle but has occasional CPU spikes?

- **A.** D-series
- **B.** F-series
- **C.** B-series
- **D.** M-series

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The B-series is the burstable, cost-efficient VM family, suited to dev/test workloads with occasional CPU spikes. B-series VMs build up CPU credits while a workload runs below its base performance and use them when it bursts above it, and Microsoft names development build environments among their ideal uses.

The D-series is general purpose, for web servers and small-to-medium app servers. The F-series is compute optimized, for CPU-intensive application tiers. The M-series has a large memory footprint for large enterprise databases, far more than a mostly idle build server needs.

[Describe Azure virtual machines](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/2-virtual-machines/)
</details>

## Question #215

Which two capabilities does Azure App Service include for hosting a web app? Each correct answer presents a complete solution.

- **A.** Continuous deployment from a Git repository
- **B.** Administrator control of the host OS
- **C.** Built-in load balancing across instances
- **D.** Cloud-hosted Windows desktops for staff

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Continuous deployment from a Git repository is built in: App Service supports automated deployments from GitHub, Azure DevOps, or any Git repo for continuous deployment. Built-in load balancing across instances is also included: App Service offers automatic scaling and high availability, and its built-in load balancing provides high availability without a load balancer of your own.

Administrator control of the host OS fits a virtual machine: VMs give you maximum control of the hosting environment, while App Service hosts apps without you managing infrastructure. Cloud-hosted Windows desktops for staff describe Azure Virtual Desktop, a desktop and application virtualization service, not a feature of a web hosting service.

[Describe application hosting options](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/7-describe-application-hosting-options/)
</details>

## Question #216

Traffic between two subnets in your virtual network flows directly by default. You need it to pass through a firewall appliance first. What should you configure?

- **A.** A network security group
- **B.** Virtual network peering
- **C.** A user-defined route
- **D.** A service endpoint

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

By default, Azure routes traffic between subnets with system routes, and you can override some system routes with custom routes. User-defined routes in a route table let you control the routing between subnets within a virtual network, so the traffic can be sent through the firewall appliance before it reaches the other subnet.

A network security group holds inbound and outbound security rules that allow or block traffic, but it does not change the path allowed traffic takes. Virtual network peering connects two virtual networks directly to each other, and these subnets are already in one network. A service endpoint connects a virtual network to Azure resource types such as Azure SQL databases and storage accounts.

[Describe Azure virtual networking](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/2-virtual-network/)
</details>

## Question #217

Which storage service fits millions of structured device records that have no fixed schema, need no joins, and need fast lookups by key?

- **A.** Azure Blob Storage
- **B.** Azure Table Storage
- **C.** Azure Queue Storage
- **D.** Azure Files

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure Table Storage is a NoSQL store for large amounts of structured, non-relational data. It is a key/attribute store with a schemaless design, so records are fetched by key, suited to datasets that don't require complex joins, foreign keys, or stored procedures, and Microsoft lists device information among its typical datasets.

Azure Blob Storage is an unstructured object store for large volumes of text or binary data, such as media and log files. Azure Queue Storage stores large numbers of messages for asynchronous processing between application components. Azure Files offers managed file shares accessed over SMB or NFS, which suits shared files, not queryable records.

[Describe Azure storage services](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/4-describe-azure-storage-services/)
</details>

## Question #218

Which storage account type does Microsoft recommend for most scenarios that need blobs, file shares, queues, and tables?

- **A.** Premium block blobs
- **B.** Premium file shares
- **C.** Standard general-purpose v2
- **D.** Premium page blobs

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Standard general-purpose v2 is the standard storage account type for blobs, file shares, queues, and tables, and Microsoft recommends it for most scenarios using Azure Storage. One account of this type supports Blob Storage, Queue Storage, Table Storage, and Azure Files.

Premium block blobs supports Blob Storage only and is for high transaction rates, smaller objects, or consistently low storage latency. Premium file shares is a premium type for file shares only, for high-scale or high-performance applications. Premium page blobs is a premium type for page blobs only.

[Describe Azure storage accounts](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/2-accounts/)
</details>

## Question #219

Your company plans to move its on-premises datacenter and its archives to Azure. Match each task to the service that fits it best. Each value may be used once, more than once, or not at all.

1. Discover and assess on-premises servers before moving them
2. Move 60 TB of archives when network bandwidth is limited
3. Start, run, and track the migration from a single portal
4. Export a very large data set from Azure on a shipped physical device for a regulatory need

- **A.** Azure Migrate
- **B.** Azure Data Box
- **C.** Azure File Sync
- **D.** Azure Storage Explorer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A, 4-B

Azure Migrate (now named Azure Catalyst) fits "Discover and assess on-premises servers before moving them" and "Start, run, and track the migration from a single portal": it is a hub for the assessment and migration of an on-premises datacenter, with a unified migration platform and discovery and assessment tools. Azure Data Box fits "Move 60 TB of archives when network bandwidth is limited" and "Export a very large data set from Azure on a shipped physical device for a regulatory need": it is a physical migration service, ideally suited to very large data sets when network bandwidth is limited, and it also exports large data sets from Azure for recovery or regulatory needs.

The key distinction is real-time migration of infrastructure, applications, and data with Azure Migrate against asynchronous migration of data with Azure Data Box. Azure File Sync and Azure Storage Explorer fit no row: Azure File Sync caches Azure file shares on Windows Servers, and Azure Storage Explorer manages storage data, and Microsoft groups both among tools for individual files or small file groups.

[Identify Azure data migration options](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/6-identify-azure-data-migration-options/)
</details>

## Question #220

Your three regional offices must have their Azure costs reported separately, and one help desk must manage all user accounts with minimal effort. What should you create?

- **A.** A Microsoft Entra tenant per office
- **B.** A subscription per office in one tenant
- **C.** One resource group for all offices
- **D.** An Azure Policy assignment per office

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A subscription is a unit of management, billing and scale, and each subscription gets its own billing reports, so one subscription per office reports each office separately. Keeping those subscriptions in one Microsoft Entra tenant leaves the help desk a single directory of identities to manage, and Microsoft describes a single tenant as easier to manage, govern and secure.

A Microsoft Entra tenant per office splits the user accounts into separate directories, and Microsoft says multi-tenant architectures increase management overhead and complexity, so it recommends a single tenant when that meets your needs. One resource group for all offices sits inside a single subscription, so the offices would share one subscription's billing reports. An Azure Policy assignment per office enforces organizational standards, but it does not separate cost reporting.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure/)
</details>

## Question #221

Your organization uses Microsoft Entra ID for its staff and still runs on-premises Active Directory. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Microsoft Entra Connect synchronizes user identities between on-premises Active Directory and Microsoft Entra ID.
2. Microsoft Entra Domain Services requires you to deploy and maintain domain controllers in the cloud.
3. Microsoft Entra ID can sign users in only to Microsoft cloud applications.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"Microsoft Entra Connect synchronizes user identities between on-premises Active Directory and Microsoft Entra ID." Yes: it bridges the two directories, so you no longer maintain two separate identity sets and users get a consistent experience whether they reach on-premises or cloud resources.

"Microsoft Entra Domain Services requires you to deploy and maintain domain controllers in the cloud." No: it provides managed domain services without requiring you to deploy or maintain domain controllers in the cloud. "Microsoft Entra ID can sign users in only to Microsoft cloud applications." No: it lets you sign in and access both Microsoft cloud applications and cloud applications that you develop.

[Describe Azure directory services](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/2-directory-services)
</details>

## Question #222

Which sign-in approach does Microsoft rate high for both security and user convenience?

- **A.** Password plus a second verification factor
- **B.** Password only
- **C.** Single sign-on
- **D.** Passwordless authentication

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Microsoft's comparison of authentication methods places passwordless authentication at high security and high convenience. Passwordless methods remove the password entirely and replace it with a trusted device plus a biometric signal or PIN, as Windows Hello for Business, the Microsoft Authenticator app and FIDO2 security keys do.

"Password plus a second verification factor" adds security with an extra factor, but the user still has a password, which remains a usability and risk challenge. Password only is convenient, but Microsoft rates passwords on their own as low security. Single sign-on lets a user sign in once to reach several trusted applications, but it is only as secure as the initial authenticator, so its strength depends on that first sign-in method.

[Describe Azure authentication methods](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/3-authentication-methods/)
</details>

## Question #223

Select the answer that correctly completes the sentence. To have a project sponsor confirm whether supplier guest accounts in your tenant still need their access, you should use ____.

- **A.** Conditional Access policies
- **B.** B2B direct connect
- **C.** Microsoft Entra Connect
- **D.** access reviews

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Access reviews let you ask the guests themselves or a decision maker, such as a project sponsor, to recertify (attest to) each guest's access. Reviewers give their input on each user's need for continued access, and when the review is finished you can remove access for guests who no longer need it.

Conditional Access policies allow or deny access at sign-in based on signals such as who the user is, where the user is and which device is used, but they do not ask anyone to confirm that access is still needed. B2B direct connect sets up a mutual, two-way trust with another Microsoft Entra tenant for Teams shared channels, and its users aren't represented in your directory. Microsoft Entra Connect synchronizes user identities between on-premises Active Directory and Microsoft Entra ID.

[Describe Azure external identities](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/4-external-identities/)
</details>

## Question #224

During sign-in, Microsoft Entra Conditional Access collects signals and makes a decision. Which two actions can it enforce? Each correct answer presents a complete solution.

- **A.** Require multifactor authentication
- **B.** Block access from untrusted locations
- **C.** Assign the user an Azure RBAC role
- **D.** Encrypt the files the user requests

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

Conditional Access collects signals from the user, makes a decision based on them, and enforces it by allowing or denying the access request or challenging for a multifactor authentication response. It can require multifactor authentication for administrators or for people connecting from outside trusted network locations, and it can block access from untrusted sources such as unknown or unexpected locations.

"Assign the user an Azure RBAC role" isn't a Conditional Access action: Azure RBAC is a separate way to control what access people have to resources. "Encrypt the files the user requests" isn't one either: Conditional Access grants, blocks, or adds requirements such as multifactor authentication or a managed device, and it does not encrypt files.

[Describe Azure conditional access](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/5-conditional-access)
</details>

## Question #225

Your company is deciding who can manage resources in a new Azure subscription. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A work account from your Microsoft Entra tenant can be assigned the Owner role on the subscription.
2. The Contributor role can assign roles to other users in Azure role-based access control.
3. A Global Administrator in Microsoft Entra ID can manage the subscription's resources by default.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"A work account from your Microsoft Entra tenant can be assigned the Owner role on the subscription." Yes: a subscription trusts a Microsoft Entra tenant, the directory that contains the identities used to sign in and receive access, and you grant access by assigning Azure roles such as Owner to a security principal, which can be a user, group, service principal or managed identity. The identity does not have to be a personal Microsoft account.

"The Contributor role can assign roles to other users in Azure role-based access control." No: Contributor grants full access to manage all resources but can't assign roles in Azure RBAC; the Owner role can. "A Global Administrator in Microsoft Entra ID can manage the subscription's resources by default." No: Microsoft Entra roles control directory resources such as users and groups, and by default the Global Administrator doesn't have access to Azure resources.

[Azure roles, Microsoft Entra roles, and classic subscription administrator roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/rbac-and-directory-admin-roles)
</details>

## Question #226

With the Reader role on a subscription and the Contributor role on one of its resource groups, what can you do in that resource group?

- **A.** Create and manage resources
- **B.** View resources but not change them
- **C.** Nothing, because the roles conflict
- **D.** Whatever the newer assignment grants

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Azure RBAC uses an allow model and is additive, so your effective permissions are the sum of your role assignments. Reader, inherited from the subscription, lets you view resources, and Contributor on the resource group adds the right to create and manage resources there, so in that resource group you can create and manage resources.

View resources but not change them ignores the Contributor assignment; a Reader assignment does not remove permissions that another role grants. Nothing, because the roles conflict is wrong because overlapping role assignments add up rather than cancel each other out. Whatever the newer assignment grants is wrong because Azure Resource Manager considers all the role assignments that apply to the resource, whatever order they were made in.

[Describe Azure role-based access control](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/6-role-based-access-control/)
</details>

## Question #227

Your company runs workloads in Azure, in its own datacenter and in AWS, and is evaluating Microsoft Defender for Cloud. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Defender for Cloud can protect servers in your datacenter after you connect them through Azure Arc.
2. Defender for Cloud can extend its security recommendations and compliance assessments to your AWS resources.
3. Defender for Cloud covers AWS, but resources in Google Cloud need a separate security product.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"Defender for Cloud can protect servers in your datacenter after you connect them through Azure Arc." Yes: Defender for Cloud can protect non-Azure servers in hybrid environments, and to extend protection to on-premises machines you deploy Azure Arc and enable its enhanced security features. "Defender for Cloud can extend its security recommendations and compliance assessments to your AWS resources." Yes: Defender for Cloud extends CSPM recommendations and compliance assessments to AWS resources.

"Defender for Cloud covers AWS, but resources in Google Cloud need a separate security product." No: Defender for Cloud can also protect resources in other clouds, including both AWS and GCP (Google Cloud Platform).

[Describe Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/9-describe-microsoft-defender-for-cloud/)
</details>

## Question #228

Which Microsoft Defender for Cloud component defends virtual machines, containers and serverless functions from threats?

- **A.** Cloud Security Posture Management (CSPM)
- **B.** Cloud Workload Protection Platform (CWPP)
- **C.** Development Security Operations (DevSecOps)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Cloud Workload Protection Platform (CWPP) is the Defender for Cloud component that defends workloads such as virtual machines, containers, storage, databases and serverless functions from threats. Plans such as Defender for Servers provide its threat detection and advanced defenses for machines in Azure, other clouds and on-premises environments.

Cloud Security Posture Management (CSPM) checks and improves the security posture of cloud resources, through recommendations and a secure score, rather than defending running workloads from attacks. Development Security Operations (DevSecOps) manages code-level security across multicloud and multi-pipeline environments.

[Microsoft Defender for Cloud Overview - Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)
</details>

## Question #229

Your company plans to run a mix of virtual machines in an Azure region that supports availability zones. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Spreading virtual machines across different zones helps keep the app running if one zone fails.
2. A zonal virtual machine is automatically copied to the other zones in its region.
3. You can use the Azure CLI to create a Linux virtual machine in an availability zone.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Spreading virtual machines across different zones helps keep the app running if one zone fails." Yes: when you use multiple instances of a zonal resource in different availability zones, the resource is resilient to the outage of a single zone. "You can use the Azure CLI to create a Linux virtual machine in an availability zone." Yes: Microsoft's Learn article steps through using the Azure CLI to create a Linux VM in an Azure availability zone.

"A zonal virtual machine is automatically copied to the other zones in its region." No: a zonal resource is deployed to a single availability zone that you select, and zonal deployments don't automatically provide resiliency to zone outages.

[Create a zoned VM with the Azure CLI](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/create-cli-availability-zone)
</details>

## Question #230

How many availability zones, at minimum, does an Azure region that supports zones contain?

- **A.** 2 zones
- **B.** 3 zones
- **C.** 4 zones

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

To ensure resiliency, a minimum of three separate availability zones are present in all Azure regions that support zones. Each zone consists of one or more datacenters that have their own independent power, cooling, and networking, so if one zone goes down, the others keep working. 3 zones is the answer.

2 zones is below the stated minimum of three and would not meet the resiliency design Microsoft describes. 4 zones is wrong because it is not the minimum: a region might provide four availability zones, but the guaranteed minimum in a zone-enabled region is three.

[Describe Azure physical infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/5-describe-azure-physical-infrastructure)
</details>

## Question #231

Your company creates a new Azure subscription for its finance team. What is the Azure account that the subscription links to?

- **A.** A resource group
- **B.** An identity in Microsoft Entra ID or a directory it trusts
- **C.** A management group
- **D.** An Azure region

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An Azure subscription links to an Azure account, which is an identity in Microsoft Entra ID or in a directory that Microsoft Entra ID trusts. One account can have several subscriptions, so the finance subscription is tied to "An identity in Microsoft Entra ID or a directory it trusts".

A resource group is a grouping of resources that sits inside a subscription, not the account the subscription links to. A management group sits above subscriptions to apply access and policies across them; it is a governance scope, not an identity. An Azure region is a geographical area that contains datacenters, where you choose to deploy resources.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure)
</details>

## Question #232

Select the answer that correctly completes the sentence. To apply one Azure Policy assignment that requires a cost-center tag across your 40 subscriptions, you assign it to ____.

- **A.** a management group above them
- **B.** a resource group
- **C.** the first subscription
- **D.** an Azure region

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Management groups provide a governance scope above subscriptions, and the governance conditions you apply to a management group, such as Azure Policy assignments, cascade by inheritance to all of its subscriptions. Placing the 40 subscriptions under a management group above them lets one assignment cover all of them.

A resource group is too narrow: a policy applied there covers that resource group and its resources, and another resource group doesn't get the assignment. The first subscription is also too narrow, because a policy on a subscription applies to the resource groups and resources in that subscription. An Azure region is a geographical area of datacenters, not one of the four levels of management scope.

[Organize your resources with management groups - Azure Governance - Azure governance](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
</details>

## Question #233

Your IT team is setting up Azure for four product teams, each with its own projects. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A resource group can serve as the parent of an Azure subscription.
2. One Azure subscription can contain several resource groups, for example one per project.
3. To organize several subscriptions under one scope, you can place them in a management group.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-A

"One Azure subscription can contain several resource groups, for example one per project." Yes: resources go into resource groups, and resource groups go into subscriptions, and Microsoft suggests a separate resource group for each project. "To organize several subscriptions under one scope, you can place them in a management group." Yes: management groups provide a governance scope above subscriptions and organize the subscriptions you place in them.

"A resource group can serve as the parent of an Azure subscription." No: a resource group sits inside a subscription and holds resources. Each subscription can have only one parent, and that parent is a management group.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure)
</details>

## Question #234

You are choosing Azure virtual machine sizes for several workloads. Match each workload to the VM size type that fits it. Each value may be used once, more than once, or not at all.

1. A relational database server that needs a high ratio of memory to CPU
2. A batch processing job that needs a high ratio of CPU to memory
3. A NoSQL database that needs high disk throughput and IO
4. A small test server that needs a balanced ratio of CPU to memory

- **A.** General purpose
- **B.** Compute optimized
- **C.** Memory optimized
- **D.** Storage optimized
- **E.** GPU accelerated

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-C, 2-B, 3-D, 4-A

Memory optimized fits "A relational database server that needs a high ratio of memory to CPU": these sizes offer a high memory-to-CPU ratio for relational database servers. Compute optimized fits "A batch processing job that needs a high ratio of CPU to memory": they have a high CPU-to-memory ratio and suit batch processes. Storage optimized fits "A NoSQL database that needs high disk throughput and IO", the workload these sizes are built for. General purpose fits "A small test server that needs a balanced ratio of CPU to memory": these sizes provide a balanced CPU-to-memory ratio and suit testing and development.

GPU accelerated fits none of the workloads: GPU sizes are designed for compute-intensive, graphics-intensive, and visualization workloads. A common mistake is to swap memory optimized and compute optimized, so check which resource the ratio favors.

[Virtual machine sizes overview](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/overview)
</details>

## Question #235

Which Azure VM size family should a design studio choose for 3D rendering and for training AI models?

- **A.** D-series
- **B.** N-series
- **C.** E-series
- **D.** F-series

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The N-series family is GPU enabled and is aimed at AI training and inference and at graphics workloads. GPU sizes such as the NC sub-family suit machine learning model training and graphics rendering, so the N-series fits a studio that renders in 3D and trains AI models.

The D-series is general purpose, for web servers and small-to-medium app servers. The E-series is memory optimized, for in-memory databases and analytics workloads. The F-series is compute optimized, for CPU-intensive application tiers; it adds CPU power, while the GPU work of rendering and model training is what the N-series is for.

[Describe Azure virtual machines](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/2-virtual-machines)
</details>

## Question #236

VMs in your virtual networks in two Azure regions must talk privately, off the public internet. What should you configure?

- **A.** Network security groups
- **B.** A public load balancer
- **C.** Virtual network peering
- **D.** A point-to-site VPN

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Virtual network peering connects two virtual networks directly so resources in each can communicate. Traffic between peered networks is private and travels on the Microsoft backbone network, never entering the public internet, and the networks can be in separate regions. That meets both needs.

Network security groups hold inbound and outbound security rules that allow or block traffic; they filter traffic but do not connect two virtual networks. A public load balancer enables incoming connections from the internet, so it exposes the VMs publicly instead of linking the networks privately. A point-to-site VPN connects one computer outside your environment to an Azure virtual network.

[Describe Azure virtual networking](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/2-virtual-network)
</details>

## Question #237

A web app runs on VMs in an Azure virtual network, and its inbound security rules allow the traffic. Internet users must reach it. Which two options each let internet users reach the app? Each correct answer presents a complete solution.

- **A.** Assign a public IP address
- **B.** Create a private endpoint
- **C.** Use a public load balancer
- **D.** Peer it with another network

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Azure lets you enable incoming connections from the internet by assigning a public IP address to an Azure resource, or by putting the resource behind a public load balancer. Public endpoints have a public IP address and can be reached from anywhere in the world, so either assign a public IP address or use a public load balancer.

Create a private endpoint does the opposite: a private endpoint has a private IP address from the virtual network's own address space. Peer it with another network links two virtual networks over the Microsoft backbone; peered traffic stays private and never enters the public internet, so internet users still cannot connect.

[Describe Azure virtual networking](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/2-virtual-network)
</details>

## Question #238

A database engine on an Azure virtual machine needs block-level storage for its data volumes. Which service should you use?

- **A.** Azure Blob Storage
- **B.** Azure Disk Storage
- **C.** Azure Files
- **D.** Azure Table Storage

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure Disks provide block-level storage volumes for Azure VMs. Managed disks are like the physical disks in an on-premises server, but virtualized: you pick the disk type and size, and Azure handles the rest. A database engine on a VM keeps its data volumes on Azure Disk Storage.

Azure Blob Storage is an object store for large volumes of unstructured text or binary data, such as media files and backups. Azure Files offers managed file shares accessed over SMB or NFS, not block volumes for one VM. Azure Table Storage is a NoSQL option for structured, non-relational data.

[Describe Azure storage services](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/4-describe-azure-storage-services)
</details>

## Question #239

Your app writes many small block blobs to Blob Storage and needs consistently low latency. Which storage account type fits?

- **A.** Standard general-purpose v2
- **B.** Premium file shares
- **C.** Premium block blobs
- **D.** Premium page blobs

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Premium block blobs is the premium storage account type for block blobs and append blobs, recommended for high transaction rates, smaller objects, or consistently low storage latency. Premium performance accounts use solid-state drives (SSDs) for low latency and high throughput, which fits an app writing many small objects.

Standard general-purpose v2 is the standard account type recommended for most scenarios, not the premium choice for low latency. Premium file shares is for file shares only, aimed at high-performance applications that use SMB or NFS shares. Premium page blobs is a premium type for page blobs only, not for the block blobs the app writes.

[Describe Azure storage accounts](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/2-accounts)
</details>

## Question #240

Your company is onboarding 200 new employees who all need the same access to a set of apps. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. The app permissions have to be granted to the new employees' accounts one at a time.
2. You can add the new employees as members of a Microsoft Entra group.
3. An Azure resource group holds related Azure resources, such as virtual machines, rather than user accounts.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-A

"You can add the new employees as members of a Microsoft Entra group." Yes: Microsoft Entra groups are used to manage users who all need the same access and permissions to resources, such as apps and services. "An Azure resource group holds related Azure resources, such as virtual machines, rather than user accounts." Yes: a resource group is a container that holds related resources for an Azure solution; user accounts are organized with Microsoft Entra groups instead.

"The app permissions have to be granted to the new employees' accounts one at a time." No: instead of adding special permissions to individual users, you create a group that applies the permissions to every member of that group.

[How to manage groups](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-groups)
</details>

## Question #241

Your company is moving staff sign-ins to Microsoft Entra ID. Match each requirement to the Microsoft Entra ID authentication feature that meets it. Each value may be used once, more than once, or not at all.

1. Staff who forget a password set a new one without the help desk
2. Reduce the chance that staff choose known weak passwords or terms specific to your company
3. Lock out attackers guessing passwords and treat genuine sign-ins differently
4. Sign-in asks the user for a code sent to their phone as well as a password

- **A.** Self-service password reset
- **B.** Banned password lists
- **C.** Smart lockout
- **D.** Multifactor authentication

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-C, 4-D

"Staff who forget a password set a new one without the help desk" goes to Self-service password reset, which lets users reset a password with no administrator or help desk involvement. "Reduce the chance that staff choose known weak passwords or terms specific to your company" goes to Banned password lists: a global list covers known weak passwords and a custom list adds your own terms. "Lock out attackers guessing passwords and treat genuine sign-ins differently" goes to Smart lockout, which recognizes sign-ins from valid users and treats them differently than sign-ins from attackers.

"Sign-in asks the user for a code sent to their phone as well as a password" goes to Multifactor authentication, which prompts users during sign-in for an additional form of identification, such as a code on their cellphone. A common mistake is to send the password-guessing description to Banned password lists, but a banned list only blocks weak choices and does not lock attackers out.

[Describe Azure directory services](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/2-directory-services/)
</details>

## Question #242

You need to move a legacy Kerberos app to Azure without maintaining your own directory servers. Which service should you use?

- **A.** Microsoft Entra Connect
- **B.** Microsoft Entra Domain Services
- **C.** Microsoft Entra External ID
- **D.** Microsoft Entra Conditional Access

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Microsoft Entra Domain Services provides managed domain services such as domain join, group policy, LDAP and Kerberos/NTLM authentication without you deploying or maintaining domain controllers in the cloud. Microsoft calls it especially useful for legacy applications that can't use modern authentication, which you can lift and shift into a managed domain; Azure deploys and looks after the domain controllers for you.

Microsoft Entra Connect synchronizes user identities between on-premises Active Directory and Microsoft Entra ID, but it gives the app no managed domain to join. Microsoft Entra External ID lets people outside your tenant, such as partners and customers, sign in with their own identities. Microsoft Entra Conditional Access allows or denies access based on signals such as who the user is, where they are and which device they use; it doesn't supply domain join or Kerberos.

[Describe Azure directory services](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/2-directory-services/)
</details>

## Question #243

How are users invited through B2B collaboration typically represented in the inviting organization's directory?

- **A.** As security groups
- **B.** As guest users
- **C.** As managed identities
- **D.** They aren't represented

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

B2B collaboration lets external users sign in to your Microsoft apps or other internal apps, including custom-developed apps, with their preferred identity. Microsoft states that B2B collaboration users are represented in your directory, typically as guest users, so invited partners, suppliers or auditors usually appear there as guest users.

Security groups are directory objects that collect users for assigning access, so a group doesn't represent an invited person. Managed identities are assigned to Azure compute resources so those resources can reach other services; they don't represent people. "They aren't represented" describes B2B direct connect, whose users aren't represented in your directory and are visible from within a Teams shared channel instead.

[Describe Azure external identities](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/4-external-identities/)
</details>

## Question #244

Your security team finds that no built-in Azure role matches what a group of support engineers needs. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. If no built-in Azure role fits what a group needs, you can define your own role.
2. Azure role-based access control is enforced inside the applications your team builds.
3. You can assign a role to groups as well as to individual users.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"If no built-in Azure role fits what a group needs, you can define your own role." Yes: Azure provides built-in roles that describe common access rules, and you can also define your own roles. "You can assign a role to groups as well as to individual users." Yes: when you assign individuals or groups to one or more roles, they receive all the associated access permissions.

"Azure role-based access control is enforced inside the applications your team builds." No: Microsoft states that Azure RBAC doesn't enforce access permissions at the application level, so application security must be handled by your application.

[Describe Azure role-based access control](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/6-role-based-access-control/)
</details>

## Question #245

At which two scopes can an administrator assign the Azure Reader role? Each correct answer presents a complete solution.

- **A.** A Microsoft Entra group
- **B.** A management group
- **C.** An Azure region
- **D.** A single resource

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Azure role-based access control is applied to a scope, which is a resource or set of resources that the access applies to. The scopes are a management group (a collection of multiple subscriptions), a single subscription, a resource group and a single resource, so an administrator can assign the Reader role at a management group or at a single resource. Access granted at a parent scope is inherited by all child scopes.

A Microsoft Entra group is a set of identities that you assign a role to, so it receives the permissions rather than being the scope they apply to. An Azure region is a geographic location, not a resource or set of resources, and it isn't one of the scopes Azure RBAC uses.

[Describe Azure role-based access control](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/6-role-based-access-control/)
</details>

## Question #246

Some employees approve expense claims inside your company's Azure web app. What should decide who can approve them?

- **A.** Azure role-based access control
- **B.** The application itself
- **C.** Azure Resource Manager
- **D.** Azure Policy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure role-based access control is enforced on actions against Azure resources that pass through Azure Resource Manager, and it doesn't enforce access permissions at the application level. Microsoft states that application security must be handled by your application, so the app itself has to decide which employees can approve claims.

Azure role-based access control governs management actions on Azure resources, such as changing the web app's settings, not the actions people take inside the app. Azure Resource Manager is the deployment and management service that receives, authenticates and authorizes requests to create, update and delete Azure resources. Azure Policy evaluates resources and actions in Azure against business rules, so it governs Azure resource requests and not who approves expense claims inside an app.

[Describe Azure role-based access control](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/6-role-based-access-control/)
</details>

## Question #247

Select the answer that correctly completes the sentence. You let a help desk technician restart virtual machines in one resource group and nothing else, which follows ____.

- **A.** defense in depth
- **B.** the principle of least privilege
- **C.** the shared responsibility model
- **D.** the consumption-based model

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The principle of least privilege says you should grant access only up to the level needed to complete a task. Letting the technician restart virtual machines in one resource group, and nothing more, gives exactly the access that task needs.

Defense in depth uses a series of layered mechanisms, from physical security through to data, so that no single layer of protection is relied on to slow an attack. The shared responsibility model describes how duties are split between the cloud provider and the consumer. The consumption-based model means you pay for the IT resources you use, and nothing more.

[Describe Azure role-based access control](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/6-role-based-access-control/)
</details>

## Question #248

Your company is considering Microsoft Defender for Cloud for its Azure subscriptions. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Defender for Cloud can give the company recommendations that improve its security posture.
2. Defender for Cloud can protect only resources that run in Azure.
3. Defender for Cloud is the service the company uses to restrict which regions its teams deploy to.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"Defender for Cloud can give the company recommendations that improve its security posture." Yes: Defender for Cloud uses the data it collects to provide insights, recommendations, and actions that help you protect your cloud workloads and resources, and its secure score summarizes your security posture based on those recommendations.

"Defender for Cloud can protect only resources that run in Azure." No: it provides a comprehensive view of your security posture across your cloud and on-premises resources and helps you secure multicloud and hybrid environments. "Defender for Cloud is the service the company uses to restrict which regions its teams deploy to." No: Defender for Cloud assesses and protects security posture and workloads, while limiting deployment regions is a job for Azure Policy.

[Microsoft Defender for Cloud Overview - Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)
</details>

## Question #249

Your team runs a database on an Azure virtual machine and is choosing a redundancy option for its managed disks. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A zone-redundant managed disk keeps copies of its data in separate availability zones.
2. A locally redundant managed disk keeps its three copies in separate datacenters across the region.
3. A zone-redundant managed disk can keep your data available if one availability zone fails.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"A zone-redundant managed disk keeps copies of its data in separate availability zones." Yes: zone-redundant storage (ZRS) synchronously replicates a managed disk across three Azure availability zones in the region, and each zone is a separate physical location with independent power, cooling, and networking. "A zone-redundant managed disk can keep your data available if one availability zone fails." Yes: a ZRS disk lets you recover from failures in availability zones.

"A locally redundant managed disk keeps its three copies in separate datacenters across the region." No: locally redundant storage (LRS) replicates your data three times within a single data center, so it protects against server rack and drive failures but not a zonal failure.

[Redundancy options for Azure managed disks](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-redundancy)
</details>

## Question #250

How are the availability zones within one Azure region connected to each other?

- **A.** Site-to-site VPN tunnels
- **B.** ExpressRoute circuits
- **C.** Private fiber-optic networks
- **D.** The public internet

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure builds the availability zones of a region as separate groups of datacenters, each with its own power, cooling, and networking, and Microsoft states that the zones are connected through high-speed, private fiber-optic networks. That link lets you replicate VMs, storage and databases from one zone to the other zones of the same region.

Site-to-site VPN tunnels link an on-premises VPN device to the Azure VPN gateway of a virtual network, with traffic encrypted as it crosses the internet; they connect your sites to Azure, not zones to each other. ExpressRoute circuits extend your on-premises networks into the Microsoft cloud through a connectivity provider. The public internet is the untrusted network that a VPN crosses; Microsoft describes the links between zones as private networks instead.

[Describe Azure physical infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/5-describe-azure-physical-infrastructure)
</details>

## Question #251

A colleague suggests using management groups to create a standard set of networks and VMs in each new subscription. Why won't this work?

- **A.** They can't contain subscriptions
- **B.** They nest only two levels deep
- **C.** They organize and govern but aren't a deployment tool
- **D.** Each needs its own tenant

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Management groups provide a governance scope above subscriptions: you organize subscriptions into them and apply governance conditions, such as access policies or compliance rules, that the subscriptions inherit. A management group is a container, not a deployment tool, so it doesn't create resources in its subscriptions by itself. To create the same networks and VMs in each new subscription, you would use a deployment tool such as ARM templates (which can even target a management group as the scope of a deployment), which describe the resources you want in declarative JSON and give repeatable results.

They can't contain subscriptions is wrong because management groups hold subscriptions, and the governance conditions you apply cascade to all associated subscriptions. They nest only two levels deep is wrong because a management group tree can support up to six levels of depth, not counting the root level or the subscription level. Each needs its own tenant is wrong because every Microsoft Entra tenant has a single Tenant Root Group, and all other management groups and subscriptions fold up to it.

[Organize your resources with management groups - Azure Governance - Azure governance](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
</details>

## Question #252

Select the answer that correctly completes the sentence. In Azure Functions, a function that keeps a context of its prior activity between runs is called ____.

- **A.** a stateless function
- **B.** a Durable Function
- **C.** a WebJob

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Functions can be either stateless or stateful. Stateless is the default, where the function behaves as if it restarts every time it responds to an event. A stateful function is called a Durable Function, and the runtime passes a context through the function to track prior activity.

A stateless function is the default mode, which keeps no record of earlier runs, so it is the opposite of what the sentence describes. A WebJob is a feature of Azure App Service that runs a program or script in the same context as a web app, API app, or mobile app; it is not the name for a stateful function.

[Describe Azure functions](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/6-functions)
</details>

## Question #253

Your company plans to give contract staff access to corporate apps through Azure Virtual Desktop. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Azure Virtual Desktop requires you to deploy and manage your own gateway and broker servers.
2. From a single host pool, you can publish either a full desktop or individual applications.
3. You must open inbound ports on your virtual network so users can reach their sessions.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-B

"From a single host pool, you can publish either a full desktop or individual applications." Yes: Microsoft lists publishing a full desktop or individual applications from a single host pool, and Azure Virtual Desktop can offer full desktops or use RemoteApp to deliver individual apps, so contract staff can receive just the corporate apps they need.

"Azure Virtual Desktop requires you to deploy and manage your own gateway and broker servers." No: you manage the image and virtual machines for the sessions, not the infrastructure; you don't need to manage supporting roles such as a gateway or broker, as you do with Remote Desktop Services. "You must open inbound ports on your virtual network so users can reach their sessions." No: users connect through reverse connections to the service, so you don't need to open any inbound ports.

[What is Azure Virtual Desktop? - Azure](https://learn.microsoft.com/en-us/azure/virtual-desktop/overview)
</details>

## Question #254

Your web app runs in an Azure App Service plan. What does the App Service plan define for the app?

- **A.** A set of compute resources for the app to run on
- **B.** The on-premises network the app connects to
- **C.** The Microsoft Entra tenant that signs users in
- **D.** The spending limit for the whole subscription

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An Azure App Service plan defines a set of compute resources for a web app to run. When you create a plan in a certain region, you create that set of compute resources in that region, and whatever apps you put into the plan run on them, so "A set of compute resources for the app to run on" is right.

"The on-premises network the app connects to" is wrong because the plan describes compute, such as region, VM instances and pricing tier, not a network. "The Microsoft Entra tenant that signs users in" is wrong because identity is handled by Microsoft Entra ID, not the plan. "The spending limit for the whole subscription" is wrong because the plan sets the pricing tier of its own compute, not a subscription-wide limit.

[Azure App Service Plans](https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans)
</details>

## Question #255

You are choosing where to host the parts of a new solution in Azure. Match each need to the hosting option that fits it. Each value may be used once, more than once, or not at all.

1. Total control of the operating system and hosting configuration
2. A PaaS container service with built-in load balancing and scaling that removes container management overhead
3. An HTTP-based service for web apps, REST APIs and mobile back ends
4. A managed hosting platform with a Mobile Apps feature for building an iOS and Android back end

- **A.** Azure Virtual Machines
- **B.** Azure Container Apps
- **C.** Azure App Service
- **D.** Azure Virtual Desktop

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-C, 4-C

Azure Virtual Machines fit "Total control of the operating system and hosting configuration": VMs give you maximum control of the hosting environment and let you configure it exactly how you want. Azure Container Apps fit "A PaaS container service with built-in load balancing and scaling that removes container management overhead", which is how the containers unit describes them. Azure App Service fits "An HTTP-based service for web apps, REST APIs and mobile back ends", which is how Microsoft defines it, and "A managed hosting platform with a Mobile Apps feature for building an iOS and Android back end", which is the Mobile Apps feature of App Service.

Azure Virtual Desktop is not used: it is a desktop and app virtualization service that delivers desktops and apps to users rather than hosting the parts of a solution. The key distinction is how much you manage: VMs leave the most to you, containers remove much of that work, and App Service removes the infrastructure work.

[Describe application hosting options](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/7-describe-application-hosting-options)
</details>

## Question #256

Your company hosts its public domain in Azure DNS. When a DNS query for that domain reaches Azure DNS, which name server answers it?

- **A.** A server in the domain's region
- **B.** The closest available name server by network routing
- **C.** The registrar's name server
- **D.** A server in your virtual network

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

DNS domains in Azure DNS are hosted on Azure's global network of DNS name servers, and Azure DNS uses anycast networking, so the closest available DNS server answers each DNS query. The closest available name server therefore answers, which gives the domain fast performance and high availability wherever visitors are. Closest here means closest by network routing, not necessarily by geography, and a visitor's resolver may answer from its cache before the query reaches Azure DNS at all.

A server in the domain's region is wrong because the domain sits on a global network of name servers; Microsoft lists Azure DNS among the global services that don't require you to select a region. The registrar's name server does not answer the queries: you buy a domain through App Service domains or a third-party registrar, then host it in Azure DNS for record management. A server in your virtual network relates to private DNS domains used inside virtual networks, not to answering public queries for this domain.

[Describe Azure DNS](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/5-domain-name-system)
</details>

## Question #257

Your team plans to manage name resolution for its Azure workloads with Azure DNS. Which two capabilities does Azure DNS provide? Each correct answer presents a complete solution.

- **A.** Custom domain names in private virtual networks
- **B.** Purchase of new domain names
- **C.** Alias records that follow IP address changes
- **D.** Peering between virtual networks

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Custom domain names in private virtual networks come from Azure DNS private DNS domains, which let you use your own names instead of the Azure-provided names. Alias records that follow IP address changes are the other answer: an alias record set refers to an Azure resource such as a public IP address, and if the IP address of that resource changes, the alias record set updates itself during DNS resolution.

Purchase of new domain names is not an Azure DNS feature: you can't use Azure DNS to buy a domain name, so you buy one through App Service domains or a third-party registrar and then host it in Azure DNS. Peering between virtual networks is a feature of Azure Virtual Network that lets two virtual networks connect directly over the Microsoft backbone; it carries traffic and does not resolve names.

[Describe Azure DNS](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/5-domain-name-system)
</details>

## Question #258

Your team moves rarely viewed project photos from the hot tier to the cool tier. How do the blob costs change?

- **A.** Lower storage cost, higher access cost
- **B.** Higher storage cost, lower access cost
- **C.** Lower storage and access costs
- **D.** Higher storage and access costs

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Lower storage cost, higher access cost is the change: cool and cold tiers have lower storage costs but higher access costs than the hot tier, along with lower availability SLAs. The cool tier is optimized for data that is infrequently accessed and stored for at least 30 days, so moving the photos saves on storage while each read costs more.

Higher storage cost, lower access cost describes the hot tier compared with cool, since hot is optimized for frequently accessed data. Lower storage and access costs would remove the trade-off Microsoft states for the cool tier. Higher storage and access costs fits no move away from hot; at the far end, archive has the lowest storage cost and the highest rehydration latency and access cost.

[Describe Azure storage services](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/4-describe-azure-storage-services)
</details>

## Question #259

Which name can you give a new Azure storage account, assuming no other account already uses it?

- **A.** Sales-Data-2026
- **B.** sd
- **C.** salesdata2026
- **D.** sales_data_archive_reports_2026

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Storage account names must be between 3 and 24 characters in length and may contain numbers and lowercase letters only, and the name must be unique within Azure. salesdata2026 has 13 characters, all lowercase letters and numbers, so it is valid as long as no other storage account uses it.

Sales-Data-2026 contains uppercase letters and hyphens, which the rule does not allow. sd has 2 characters, below the minimum of 3. sales_data_archive_reports_2026 has 31 characters, above the maximum of 24, and its underscores are not allowed either.

[Describe Azure storage accounts](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/2-accounts)
</details>

## Question #260

Your company is moving legacy apps that rely on Group Policy to Azure virtual machines. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Devices joined to Microsoft Entra ID can be managed with mobile device management software such as Intune.
2. Microsoft Entra Domain Services provides Group Policy without you deploying or patching domain controllers.
3. Users need a separate password for the Domain Services managed domain than for Microsoft Entra ID.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"Devices joined to Microsoft Entra ID can be managed with mobile device management software such as Intune." Yes: Microsoft Entra ID gives a device an identity, and the device can be managed using Mobile Device Management (MDM) software like Microsoft Intune. Microsoft's comparison lists Group Policy for Domain Services-joined devices instead, because Group Policy is not a feature of Microsoft Entra ID itself. "Microsoft Entra Domain Services provides Group Policy without you deploying or patching domain controllers." Yes: Domain Services provides managed domain services such as domain join, group policy, LDAP, and Kerberos/NTLM authentication without the need to deploy, manage, and patch domain controllers, which suits legacy apps that rely on Group Policy.

"Users need a separate password for the Domain Services managed domain than for Microsoft Entra ID." No: passwords for users in Domain Services are the same as in the Microsoft Entra tenant, so users sign in with their existing corporate credentials.

[Overview of Microsoft Entra Domain Services](https://learn.microsoft.com/en-us/entra/identity/domain-services/overview)
</details>

## Question #261

You plan a Microsoft Entra Domain Services managed domain for legacy LDAP apps. What is true about its domain controllers?

- **A.** Azure deploys two and manages them
- **B.** You deploy and patch them yourself
- **C.** They sync back to Microsoft Entra ID
- **D.** They run in your on-premises datacenter

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

When you create a managed domain, two Windows Server domain controllers, known as a replica set, are deployed into the Azure region you select. You don't manage, configure, or update them: the Azure platform handles them, including backups and encryption at rest. So Azure deploys two and manages them is the true statement.

You deploy and patch them yourself is wrong because the service exists so that legacy apps get domain services without you maintaining domain controllers. They sync back to Microsoft Entra ID is wrong because synchronization is one way, from Microsoft Entra ID to the managed domain, and resources created in the managed domain aren't synchronized back. They run in your on-premises datacenter is wrong because the domain controllers are deployed into your selected Azure region.

[Describe Azure directory services](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/2-directory-services/)
</details>

## Question #262

Your organization is rolling out multifactor authentication for remote staff. Match each sign-in item to its factor category. Each value may be used once, more than once, or not at all.

1. A face scan by a laptop camera
2. A code texted to a registered phone
3. A fingerprint scan on a laptop reader
4. A password set during onboarding

- **A.** Something you know
- **B.** Something you have
- **C.** Something you are

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-C, 2-B, 3-C, 4-A

Multifactor authentication draws its factors from three categories. Something you know fits "A password set during onboarding", because the user remembers it. Something you have fits "A code texted to a registered phone", because the code proves the user holds that phone. Something you are fits both "A face scan by a laptop camera" and "A fingerprint scan on a laptop reader", because each is a biometric signal.

A common mistake is to treat the texted code as something you know because the user types it in. The code only proves possession of the phone, which is why a stolen password alone isn't enough to sign in when this second factor is required.

[Describe Azure authentication methods](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/3-authentication-methods/)
</details>

## Question #263

You are publishing a retail app to consumers and want Microsoft Entra to manage their identities. Which service should you use?

- **A.** Microsoft Entra External ID
- **B.** Microsoft Entra Domain Services
- **C.** Microsoft Entra Connect
- **D.** Microsoft Entra Conditional Access

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Microsoft Entra External ID covers identities that exist outside your tenant. Its capability for customers lets you publish your own SaaS or custom-developed apps to consumers and business customers while Microsoft Entra handles identity and access management, which is the need here.

Microsoft Entra Domain Services provides a managed domain with domain join, group policy, LDAP, and Kerberos for legacy applications that can't use modern authentication, not sign-up for consumers. Microsoft Entra Connect synchronizes user identities between on-premises Active Directory and Microsoft Entra ID, which has nothing to do with outside shoppers. Microsoft Entra Conditional Access allows or denies access based on signals such as user, location, and device, but it doesn't give consumers their identities for your app.

[Describe Azure external identities](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/4-external-identities/)
</details>

## Question #264

An engineer on your team works across several subscriptions and resource groups. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. With Contributor on a subscription and Reader on a resource group within that subscription, a user can manage that group's resources.
2. A Contributor assignment on one resource group also grants access to resources in other resource groups.
3. Role assignments can be made at the management group, subscription, resource group, or resource level.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"With Contributor on a subscription and Reader on a resource group within that subscription, a user can manage that group's resources." Yes: a user can hold several role assignments, and Azure RBAC is an additive model, so effective permissions are the sum of the role assignments. Microsoft uses this pair as its example: the result is effectively Contributor for the subscription, and the Reader assignment has no impact. "Role assignments can be made at the management group, subscription, resource group, or resource level." Yes: Azure lets you specify a scope at those four levels and assign roles at any of them.

"A Contributor assignment on one resource group also grants access to resources in other resource groups." No: in Microsoft's example, a group with Contributor on one resource group can create or manage resources in it but has no access to resources outside that resource group unless it is part of another role assignment.

[What is Azure role-based access control (Azure RBAC)?](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
</details>

## Question #265

An employee signs in from a company laptop on the office network. How does Zero Trust treat this request?

- **A.** Trusted for its network location
- **B.** Verified as if from an uncontrolled network
- **C.** Admitted once the VPN connects
- **D.** Checked once at first sign-in

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Zero Trust assumes breach at the outset and verifies each request as though it came from an uncontrolled network. Being on the office network earns no trust: everyone must authenticate, and explicit authorization weighs identity signals, device state, and risk conditions, so network location alone grants no implicit trust. So the request is verified as if from an uncontrolled network.

Trusted for its network location describes the traditional perimeter model, where networks inside the perimeter were generally assumed safe, which is the assumption Zero Trust flips. Admitted once the VPN connects also relies on the perimeter, since tightly controlled VPN access was part of that older model. Checked once at first sign-in is wrong because Zero Trust access decisions are continuous and context-aware, evaluating identity signals, device state, and risk.

[Describe Zero Trust model](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/7-describe-zero-trust-model/)
</details>

## Question #266

You apply the Zero Trust principle of least privilege access to administrator accounts. Which two practices does it use? Each correct answer presents part of the solution.

- **A.** Just-in-time and just-enough access
- **B.** Risk-based adaptive policies
- **C.** Segmenting access to limit impact
- **D.** Authorizing on all data points

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

Microsoft describes least privilege access in Zero Trust as limiting user access with Just-In-Time and Just-Enough-Access (JIT/JEA), risk-based adaptive policies, and data protection. Just-in-time and just-enough access gives administrators rights only when and as far as a task needs them, and risk-based adaptive policies adjust access to the risk of each request.

Segmenting access to limit impact belongs to a different Zero Trust principle, assume breach, which limits the potential impact of an attack and segments access. Authorizing on all data points belongs to the verify explicitly principle, which authenticates and authorizes based on all available data points. Both are part of Zero Trust, but neither is how Microsoft defines least privilege access.

[Describe Zero Trust model](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/7-describe-zero-trust-model/)
</details>

## Question #267

Select the answer that correctly completes the sentence. In a defense-in-depth strategy, the first line of defense is the ____ layer.

- **A.** physical security
- **B.** perimeter
- **C.** identity and access
- **D.** data

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Defense in depth is a set of layers around the data you want to secure. Physically securing access to buildings and controlling access to computing hardware in the datacenter are the first line of defense, so the physical security layer completes the sentence. Its safeguards help ensure that the other layers can't be bypassed.

The perimeter layer uses DDoS protection and perimeter firewalls to filter network-based attacks, but it sits inside the physical layer. The identity and access layer controls access to infrastructure and change control with single sign-on and multifactor authentication. The data layer is at the center, the layer that all the other layers protect, so it is the last line, not the first.

[Describe defense-in-depth](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/8-describe-defense-depth/)
</details>

## Question #268

Your company needs protection from an event large enough to affect several availability zones in one region. Which feature lets supported services replicate resources to a second region for further resilience?

- **A.** Region pairs
- **B.** Availability sets
- **C.** Update domains
- **D.** Resource groups

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Even with availability zones, an event could be so large that it impacts multiple availability zones in a single region. Region pairs provide further resilience, because most regions are paired with another region in the same geography, so resources can be replicated across it. Pairing alone does not do this for you: you still configure replication and plan your own failover.

Availability sets improve virtual machine resiliency inside a region by spreading machines across fault and update domains, so they cannot help when the whole region is hit. Update domains are one of those groupings, covering machines that can be rebooted together during planned maintenance. Resource groups are containers for organizing and managing resources and do not replicate anything to another region.

[Describe Azure physical infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/5-describe-azure-physical-infrastructure/)
</details>

## Question #269

Your company is organizing the resources of several projects in Azure. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Deleting a resource group also deletes all the resources it contains.
2. The location you choose for a resource group is where metadata about its resources is stored.
3. A single resource can be placed in two different resource groups at the same time.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"Deleting a resource group also deletes all the resources it contains." Yes: when you delete a resource group, all resources in the resource group are also deleted. "The location you choose for a resource group is where metadata about its resources is stored." Yes: the resource group stores metadata about resources, so its location is where that metadata is stored.

"A single resource can be placed in two different resource groups at the same time." No: each resource can exist in only one resource group, although you can move it from one group to another.

[What is Azure Resource Manager?](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
</details>

## Question #270

Your company applies a policy to a management group that holds 12 subscriptions. What happens to those subscriptions?

- **A.** They inherit it, and owners can't override it
- **B.** They inherit it, but subscription owners can override it
- **C.** Only subscriptions added later inherit it
- **D.** Each subscription must accept it first

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

All subscriptions in a management group automatically inherit the governance conditions applied to the group, so the policy applies to the 12 subscriptions and to the applicable resources in them. Microsoft states that the resource or subscription owner can't override it, which strengthens governance.

They inherit it, but subscription owners can override it contradicts that statement. Only subscriptions added later inherit it is wrong because the subscriptions already in the group inherit the conditions too. Each subscription must accept it first is wrong because inheritance is automatic and needs no acceptance.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure/)
</details>

## Question #271

Select the answer that correctly completes the sentence. During a sale, your retailer can use ____ to add identical, load-balanced virtual machines automatically as demand grows.

- **A.** Azure Virtual Machine Scale Sets
- **B.** availability sets
- **C.** Azure Container Instances
- **D.** Azure Virtual Desktop

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Virtual machine scale sets let you create and manage groups of identical, load-balanced VMs. They can automatically scale out or in based on demand or schedules, which fits a sale that needs more machines at the peak.

Availability sets only improve resiliency inside a region by grouping VMs by update domain and fault domain, and they do not add instances as demand changes. Azure Container Instances runs containers without managing any virtual machines, so it is not a way to add identical virtual machines. Azure Virtual Desktop delivers virtual desktops and apps to users and is not a way to scale identical web servers.

[Describe Azure virtual machines](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/2-virtual-machines/)
</details>

## Question #272

Your company hosts web apps in Azure App Service. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. App Service requires you to manage the underlying infrastructure of the apps you host.
2. App Service supports both Windows and Linux as the host operating system.
3. App Service can host only web apps, and not API apps or mobile app back ends.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-B

"App Service requires you to manage the underlying infrastructure of the apps you host." No: App Service lets you build and host apps without managing infrastructure, and it handles most of the infrastructure decisions. "App Service supports both Windows and Linux as the host operating system." Yes: for web apps you can choose either Windows or Linux as the host operating system.

"App Service can host only web apps, and not API apps or mobile app back ends." No: with App Service you can host web apps, API apps, WebJobs, and mobile apps, all in the same infrastructure.

[Describe application hosting options](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/7-describe-application-hosting-options)
</details>

## Question #273

Your company needs a background script to run on a schedule alongside its web app in Azure App Service. Which App Service feature should it use?

- **A.** Web apps
- **B.** API apps
- **C.** WebJobs
- **D.** Mobile apps

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

WebJobs lets you run a program or script in the same context as a web app, and the run can be scheduled or started by a trigger, which fits a background script that runs on a schedule.

Web apps host the website itself, and API apps host REST-based web APIs. Mobile apps provide a back end for iOS and Android apps, so none of the three is the feature that runs background tasks next to the app.

[Describe application hosting options](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/7-describe-application-hosting-options)
</details>

## Question #274

Your company is choosing Azure services for container and server workloads. Match each description to the service that fits it. Each value may be used once, more than once, or not at all.

1. Offers the fastest and simplest way to run a container without adopting extra services
2. Orchestrates a fleet of containers and gives you direct access to the cluster's Kubernetes API
3. Hosts general-purpose containerized apps and microservices as a PaaS offering
4. Runs virtualized servers whose operating system you control

- **A.** Azure Container Instances
- **B.** Azure Container Apps
- **C.** Azure Kubernetes Service
- **D.** Azure Virtual Machines
- **E.** Azure Functions

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-C, 3-B, 4-D

Azure Container Instances fits "Offers the fastest and simplest way to run a container without adopting extra services", because that is how Microsoft describes it. Azure Kubernetes Service fits "Orchestrates a fleet of containers and gives you direct access to the cluster's Kubernetes API", because it is a container orchestration service. Azure Container Apps fits "Hosts general-purpose containerized apps and microservices as a PaaS offering". Azure Virtual Machines fits "Runs virtualized servers whose operating system you control", because you control the operating system of a VM.

Azure Functions is not used, because it is a serverless service for running event-driven code and none of the descriptions asks for that. A common mistake is to pick Azure Container Apps for the fleet description; it handles orchestration for you but does not expose the underlying Kubernetes APIs, which Azure Kubernetes Service gives you.

[Describe Azure containers](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/5-containers/)
</details>

## Question #275

Your company needs to buy a new domain name. Which option can you use to purchase it?

- **A.** Azure DNS
- **B.** App Service domains
- **C.** Azure Traffic Manager
- **D.** Azure Virtual Network

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

You can buy a domain name by using App Service domains or a third-party domain name registrar, for an annual fee. Once purchased, the domain can be hosted in Azure DNS for record management.

Azure DNS is a hosting service for DNS domains, and Microsoft states that you can't use it to buy a domain name. Azure Traffic Manager is not a domain registrar; it can be the target of an alias record in Azure DNS. Azure Virtual Network is the private network service for Azure resources and does not sell domain names.

[Describe Azure DNS](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/5-domain-name-system/)
</details>

## Question #276

Your company has an office in Brazil and a datacenter in Germany, each with an ExpressRoute Premium circuit. Which two actions can ExpressRoute support? Each correct answer presents part of the solution.

- **A.** Reach Microsoft 365 services
- **B.** Connect both sites through Global Reach
- **C.** Send traffic over the public internet
- **D.** Connect individual devices with a point-to-site VPN

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

ExpressRoute lets you establish connections to Microsoft cloud services such as Microsoft Azure and Microsoft 365, so reaching Microsoft 365 services is supported. ExpressRoute Global Reach connects your ExpressRoute circuits so that on-premises sites, such as an office and a datacenter, can exchange data without using the public internet. Because Brazil and Germany are in different geopolitical regions, the circuits must be Premium SKU.

Send traffic over the public internet is wrong because ExpressRoute connections do not go over the public internet. Connect individual devices with a point-to-site VPN is wrong because that is a VPN feature, which connects individual devices to virtual networks, while ExpressRoute is a private connection from your on-premises network.

[Describe Azure ExpressRoute](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/4-expressroute/)
</details>

## Question #277

Your company wants to set a default access tier for a whole storage account. Which tier is unavailable at the account level?

- **A.** Hot
- **B.** Cool
- **C.** Cold
- **D.** Archive

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The archive access tier isn't available at the account level, so it can only be set on individual blobs, during or after upload. Archive suits data that is rarely accessed and stored for at least 180 days.

Hot, cool, and cold can each be set as the default at the account level. Hot is optimized for frequently accessed data, cool for data infrequently accessed and stored for at least 30 days, and cold for data stored for at least 90 days.

[Describe Azure storage services](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/4-describe-azure-storage-services/)
</details>

## Question #278

Your team needs a unique namespace for its Azure Storage data, reachable from anywhere over HTTPS. What should you create?

- **A.** A storage account
- **B.** A resource group
- **C.** A virtual network
- **D.** A management group

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A storage account provides a unique namespace for your Azure Storage data that is accessible from anywhere in the world over HTTPS. Its name must be unique within Azure, and the name combined with the service endpoint forms the endpoints for the account.

A resource group only groups resources for management and does not hold data in a namespace of its own. A virtual network is a private network for Azure resources, not a place to store data. A management group organizes subscriptions for governance and has no storage endpoint.

[Describe Azure storage accounts](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/2-accounts/)
</details>

## Question #279

Your company is deploying work laptops and wants to use Microsoft Entra ID. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Microsoft Entra ID supports device registration and management through tools like Microsoft Intune.
2. Microsoft Entra join suits cloud-only and hybrid organizations.
3. You sign in to a Microsoft Entra joined device with a personal Microsoft account.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"Microsoft Entra ID supports device registration and management through tools like Microsoft Intune." Yes: device management is one of the services Microsoft Entra ID provides. "Microsoft Entra join suits cloud-only and hybrid organizations." Yes: the join model is suitable for both cloud-only and hybrid organizations.

"You sign in to a Microsoft Entra joined device with a personal Microsoft account." No: a Microsoft Entra joined device requires an organizational account to sign in, and you sign in with a Microsoft Entra account.

[What is a Microsoft Entra joined device?](https://learn.microsoft.com/en-us/entra/identity/devices/concept-directory-join)
</details>

## Question #280

Your organization connects its on-premises Active Directory to Microsoft Entra ID. Which benefit do you gain at no extra cost?

- **A.** Detection of suspicious sign-in attempts
- **B.** Managed domain controllers in Azure
- **C.** Automatic backup of all on-premises servers
- **D.** A discount on Azure Reservations

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Once on-premises Active Directory is connected to Microsoft Entra ID, Microsoft can detect suspicious sign-in attempts, at no extra cost (full details on most risk detections require Microsoft Entra ID P2). On-premises Active Directory on its own does not give you this cloud-based detection.

Managed domain controllers in Azure come from Microsoft Entra Domain Services, a separate service that avoids deploying domain controllers in the cloud and is not the benefit of this connection. Automatic backup of all on-premises servers is not an identity feature, and a discount on Azure Reservations has no link to directory services.

[Describe Azure directory services](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/2-directory-services/)
</details>

## Question #281

Match each description to the Microsoft Entra External ID capability it describes. Each value may be used once, more than once, or not at all.

1. Establishes a mutual, two-way trust with another Microsoft Entra tenant
2. Represents external users in your directory, typically as guests
3. Publishes apps to consumers and customers
4. Shows external users inside a Teams shared channel

- **A.** B2B collaboration
- **B.** B2B direct connect
- **C.** Microsoft Entra External ID for customers
- **D.** Microsoft Entra Connect
- **E.** Microsoft Entra Domain Services

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-C, 4-B

Establishes a mutual, two-way trust with another Microsoft Entra tenant describes B2B direct connect, and so does Shows external users inside a Teams shared channel, because direct connect users are not represented in your directory but are visible in the Teams shared channel. Represents external users in your directory, typically as guests describes B2B collaboration. Publishes apps to consumers and customers describes Microsoft Entra External ID for customers.

B2B collaboration is the one that creates guest user objects in your directory, while B2B direct connect leaves no directory object. Microsoft Entra Connect synchronizes identities between on-premises Active Directory and Microsoft Entra ID, and Microsoft Entra Domain Services provides managed domain services, so neither fits any row.

[Describe Azure external identities](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/4-external-identities/)
</details>

## Question #282

Your company invites a supplier's staff as guests through B2B collaboration, and they sign in with accounts the supplier manages. Who handles authentication and who handles authorization?

- **A.** The supplier authenticates and you authorize
- **B.** You authenticate and the supplier authorizes
- **C.** You handle both
- **D.** The supplier handles both

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

In B2B collaboration the guest signs in with their own organization or identity provider, so the supplier's side handles authentication. Your organization decides which of your applications the guest can reach, so you handle authorization with Microsoft Entra ID.

You authenticate and the supplier authorizes reverses the roles, and your tenant does not hold the guest's credentials. You handle both is wrong because guests bring their own identities instead of local credentials you create. The supplier handles both is wrong because the supplier cannot grant access to your applications.

[Describe Azure external identities](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/4-external-identities/)
</details>

## Question #283

Your company assigns roles at the resource group scope with Azure role-based access control. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. More than one user can hold the Owner role at the same resource group scope.
2. A user with Contributor at the subscription scope loses those permissions when also given Reader on a resource group.
3. A group given Contributor on one resource group cannot reach resources outside it, unless another role assignment grants access.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

Yes, "More than one user can hold the Owner role at the same resource group scope.": a role assignment attaches a role definition to a user, group, service principal or managed identity at a scope, and many assignments can share one scope. Yes, "A group given Contributor on one resource group cannot reach resources outside it, unless another role assignment grants access.": access reaches only the scope of the assignment.

No, "A user with Contributor at the subscription scope loses those permissions when also given Reader on a resource group.": Azure RBAC is an additive model, so effective permissions are the sum of the assignments, and the Reader assignment has no impact.

[What is Azure role-based access control (Azure RBAC)?](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
</details>

## Question #284

Your security team applies the Zero Trust principle of assume breach. Which two actions follow this principle? Each correct answer presents a complete solution.

- **A.** Segment access to limit the impact of an attack
- **B.** Use analytics to detect threats
- **C.** Trust devices inside the corporate network
- **D.** Grant standing administrator rights to key staff

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

Assume breach means expecting an attacker may already be inside, so you limit the potential impact and segment access, verify end-to-end encryption, and use analytics to get visibility, drive threat detection and improve defenses. Segmenting access and using analytics to detect threats both do that.

Trusting devices inside the corporate network is the old perimeter model, which Zero Trust flips by requiring everyone to authenticate. Granting standing administrator rights to key staff goes against least privilege access, which limits user access with just-in-time and just-enough-access.

[Describe Zero Trust model](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/7-describe-zero-trust-model/)
</details>

## Question #285

An employee signs in from a personal, unmanaged laptop on a public network. How does a Zero Trust approach handle the request?

- **A.** It evaluates identity, device state and risk first
- **B.** It blocks every request from a public network
- **C.** It allows access once the password is correct
- **D.** It trusts the request because the employee is known

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Zero Trust still evaluates identity signals, device state and risk conditions before granting access. Depending on the result, it can allow access to low-risk apps, require multifactor authentication for sensitive systems, or block the sign-in when risk is too high.

Blocking every request from a public network is wrong because access decisions are context-aware instead of resting on location alone. Allowing access once the password is correct skips the device and risk checks. Trusting the request because the employee is known is wrong because Zero Trust verifies each request as though it came from an uncontrolled network.

[Describe Zero Trust model](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/7-describe-zero-trust-model/)
</details>

## Question #286

Which pair of locations can a customer select when deploying an Azure virtual machine in a supported location?

- **A.** An availability zone and a datacenter
- **B.** A region and an availability zone
- **C.** A fault domain and an update domain
- **D.** A region and a datacenter

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A region and an availability zone identify where a customer can place a virtual machine. The region defines the geographic area, and the selected availability zone identifies an isolated location within that region.

An availability zone and a datacenter would require selecting an individual datacenter, which Azure manages internally. A fault domain and an update domain are assigned by Azure to virtual machines in an availability set. A region and a datacenter does not fit: the region is a valid choice, but you cannot select an individual datacenter directly.

[Describe Azure physical infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/5-describe-azure-physical-infrastructure)
</details>

## Question #287

An auditor needs Reader access to a backup vault and a storage account in the same project. Both belong to resource group RG1 in subscription Sub1. At which two scopes would a single role assignment cover both items? Select two answers.

- **A.** Resource group RG1
- **B.** The backup vault
- **C.** The storage account
- **D.** Subscription Sub1

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Resource group RG1 contains both items, so a Reader assignment at that scope grants access to both through inheritance. Subscription Sub1 contains RG1 and passes the same permissions down to its resource groups and their resources. The subscription assignment also grants broader access beyond the project if other resources exist there.

The backup vault is an individual resource. Assigning Reader there leaves the storage account outside the assignment's scope. The storage account is also an individual resource, so an assignment there leaves the backup vault outside its scope.

[Understand scope for Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview)
</details>

## Question #288

Your company has dozens of Azure subscriptions and wants one governance condition that every subscription inherits. Which feature do you use?

- **A.** Resource groups
- **B.** Resource locks
- **C.** Management groups
- **D.** Availability zones

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Management groups provide a governance scope above subscriptions. When you organize subscriptions into management groups, a policy or role assignment applied to the management group cascades by inheritance to every subscription under it, so you configure it once.

Resource groups organize resources inside a subscription, so they do not sit above subscriptions. Resource locks prevent resources from being accidentally deleted or changed and do not carry governance conditions across subscriptions. Availability zones are physical datacenter locations within a region that protect against datacenter failures, so they play no part in governing subscriptions.

[Organize your resources with management groups - Azure Governance - Azure governance](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
</details>

## Question #289

Select the answer that correctly completes the sentence.
When deploying an Azure virtual machine (VM), you can use ____ to supply the operating system and preinstalled software.

- **A.** a VM extension
- **B.** a VM size
- **C.** an availability set
- **D.** a virtual machine image

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

You can use a virtual machine image as the starting template for a new VM. The image contains an operating system and can include software such as web hosting components. Using the same image helps create machines with a consistent starting configuration.

You use a VM extension to perform configuration or automation after deployment. You choose a VM size to determine computing capabilities such as processor count and memory. You use an availability set to distribute machines across failure boundaries and reduce the likelihood of related machines becoming unavailable together.

[Describe Azure virtual machines](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/2-virtual-machines)
</details>

## Question #290

Two web apps share an Azure App Service plan. You are reviewing ways to increase their computing capacity.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Scaling up the plan can give both web apps more CPU and memory.
2. Scaling out the plan increases the memory available on an existing instance.
3. Both apps can use the new plan capacity without a new code deployment.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Scaling up the plan can give both web apps more CPU and memory." Yes. A higher pricing tier or larger instance size can increase the computing resources available to the apps sharing the plan. "Both apps can use the new plan capacity without a new code deployment." Yes. App Service applies the scale settings without requiring application redeployment.

"Scaling out the plan increases the memory available on an existing instance." No. Scaling out adds instances to distribute the workload. Increasing the memory of an individual instance requires scaling up to a suitable configuration.

[Scale Up Features and Capacities](https://learn.microsoft.com/en-us/azure/app-service/manage-scale-up)
</details>

## Question #291

Which Azure service offers the simplest way to run a standalone container without managing virtual machines or a cluster?

- **A.** Azure App Service
- **B.** Azure Container Instances
- **C.** Azure Kubernetes Service
- **D.** Azure Virtual Machine Scale Sets

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure Container Instances runs a container directly from its image without requiring you to manage virtual machines or adopt a container orchestration platform. It suits a standalone task that needs a straightforward way to start a container.

Azure App Service specializes in hosting web applications and APIs. Azure Kubernetes Service is a container orchestration service that manages many containers together, and it introduces a Kubernetes cluster, which is a group of machines that run them. Azure Virtual Machine Scale Sets lets you create and manage groups of virtual machines, which adds infrastructure management to the standalone task.

[Describe Azure containers](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/5-containers)
</details>

## Question #292

Choose the Azure VPN Gateway connection type for each requirement. Each type may be used once, more than once, or not at all.

1. Connect a traveling engineer's laptop to a virtual network
2. Connect a factory's on-premises network to Azure
3. Connect two Azure virtual networks to each other with the connection type designed specifically for that purpose
4. Connect an individual home computer to a virtual network

- **A.** Site-to-site
- **B.** VNet-to-VNet
- **C.** Point-to-site

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-C, 2-A, 3-B, 4-C

"Connect a traveling engineer's laptop to a virtual network" and "Connect an individual home computer to a virtual network" both use Point-to-site because the connection originates from an individual device. "Connect a factory's on-premises network to Azure" uses Site-to-site. "Connect two Azure virtual networks to each other with the connection type designed specifically for that purpose" uses VNet-to-VNet, which Microsoft describes as the connection type designed specifically for connecting virtual networks.

The distinction is the endpoints. Point-to-site connects a device, Site-to-site connects an on-premises network, and VNet-to-VNet connects Azure virtual networks. Azure VPN Gateway uses a dedicated subnet and protects traffic crossing the internet with an encrypted tunnel.

[Describe Azure virtual private networks](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/3-virtual-private-networks)
</details>

## Question #293

Your company connects several branch sites to a single Azure virtual network. Which VPN configuration can you deploy on the Azure side?

- **A.** One gateway per office
- **B.** One gateway per subnet
- **C.** One shared gateway
- **D.** Two gateways for redundancy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

One shared gateway lets the virtual network establish separate VPN connections to multiple on-premises locations. A single Azure VPN gateway resource can serve several offices while remaining within the limit for that virtual network.

One gateway per office would require multiple Azure VPN gateway resources in the same virtual network. One gateway per subnet would also exceed the limit when several subnets exist. Two gateways for redundancy confuses gateway resources with gateway instances. Azure can provide redundant instances within a single VPN gateway resource.

[Describe Azure virtual private networks](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/3-virtual-private-networks)
</details>

## Question #294

Which two types of traffic typically use the public internet even when a company has an Azure ExpressRoute connection? Select two answers. Each correct answer presents part of the solution.

- **A.** Certificate revocation list checks
- **B.** VM traffic over private peering
- **C.** Azure Content Delivery Network requests
- **D.** ExpressRoute Global Reach traffic

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Certificate revocation list checks and Azure Content Delivery Network requests can still travel over the public internet when a company uses ExpressRoute. Microsoft also identifies DNS queries among the requests that can require public internet connectivity. A private circuit therefore does not eliminate the need to plan for these requests.

VM traffic over private peering uses the private connection to reach virtual machines through their private IP addresses. ExpressRoute Global Reach traffic travels between connected on-premises sites through the Microsoft network.

[Describe Azure ExpressRoute](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/4-expressroute)
</details>

## Question #295

You upload a block blob to standard Azure Blob Storage. Which statement about its access tier is correct?

- **A.** You can set it during upload and change it afterward.
- **B.** It is fixed once the upload finishes.
- **C.** It can be chosen only after the upload finishes.
- **D.** The account default tier always overrides the tier you choose.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

"You can set it during upload and change it afterward." You can specify an access tier when creating the block blob and change the tier of the existing blob later as its access pattern changes.

"It is fixed once the upload finishes." Azure supports changing the tier of an existing blob. "It can be chosen only after the upload finishes." An upload can include an explicit tier selection. "The account default tier always overrides the tier you choose." An explicit blob-level tier overrides the account default, which applies only when no tier is set for the blob.

[Set a blob's access tier](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-online-manage)
</details>

## Question #296

You need a command-line tool to copy blobs and synchronize files in one direction. Which tool should you use?

- **A.** Azure File Sync
- **B.** Azure Storage Explorer
- **C.** AzCopy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AzCopy is a command-line utility for uploading, downloading, and copying blobs or files. During synchronization, you designate a source and a destination. AzCopy transfers changes in that direction, which suits a scheduled task that copies updated files to a storage account.

Azure File Sync maintains synchronization between Windows file servers and Azure file shares, including changes in both directions. Azure Storage Explorer provides a graphical interface for managing blobs and files. It uses AzCopy internally, while the requested workflow calls for a command-line utility.

[Identify Azure file movement options](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/7-identify-azure-file-movement-options)
</details>

## Question #297

Your organization is reviewing the capabilities of Microsoft Entra ID.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Microsoft Entra ID is a cloud-based identity and access management service.
2. Microsoft Entra Domain Services requires you to deploy and maintain its domain controllers in the cloud.
3. Single sign-on in Microsoft Entra ID requires a separate set of credentials for each application.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"Microsoft Entra ID is a cloud-based identity and access management service." Yes: it is Microsoft's cloud-based identity and access management service, and it lets people sign in to Microsoft cloud applications and to cloud applications that you develop.

"Microsoft Entra Domain Services requires you to deploy and maintain its domain controllers in the cloud." No: it provides managed domain services without requiring you to deploy or maintain domain controllers in the cloud. "Single sign-on in Microsoft Entra ID requires a separate set of credentials for each application." No: single sign-on lets one identity access multiple applications.

[Describe Azure directory services](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/2-directory-services)
</details>

## Question #298

An engineer enters a valid password to access Azure Pipelines. Which method can Microsoft Entra ID use for secondary authentication during this sign-in?

- **A.** A second password
- **B.** A QR code sign-in badge
- **C.** An Authenticator notification
- **D.** A Verified ID credential

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An Authenticator notification lets the engineer approve a request on a registered device after entering a password. Microsoft Entra multifactor authentication can use that approval to show that the engineer has the registered device, in addition to knowing the password.

A second password would repeat the same category of authentication and cannot serve as a secondary method. A QR code sign-in badge supports primary authentication. A Verified ID credential can provide proof of identity during account recovery, but it cannot satisfy a multifactor authentication request.

[Microsoft Entra authentication overview](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-methods)
</details>

## Question #299

You need to require multifactor authentication when employees sign in to Microsoft 365 from outside the corporate network. Which feature should you configure?

- **A.** Azure Key Vault
- **B.** Microsoft Entra Conditional Access
- **C.** Single sign-on
- **D.** Azure resource locks

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Microsoft Entra Conditional Access uses signals such as IP location to decide whether a user must complete an action such as multifactor authentication. You can configure a policy that requires multifactor authentication for sign-ins from outside the corporate network.

Azure Key Vault stores sensitive information such as passwords and cryptographic keys. It does not evaluate sign-in conditions. Single sign-on lets employees use one sign-in to access multiple applications. Azure resource locks help prevent accidental changes to Azure resources and have no role in requiring multifactor authentication.

[Microsoft Entra Conditional Access: Zero Trust Policy Engine](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
</details>

## Question #300

Match each example to the appropriate stage of Microsoft Entra Conditional Access. Each value may be used once, more than once, or not at all.

1. The location of a user signing in
2. The application a user wants to open
3. Determining whether additional verification is required
4. Prompting the user for additional verification

- **A.** Enforcement
- **B.** Signal
- **C.** Decision

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-B, 3-C, 4-A

"The location of a user signing in" and "The application a user wants to open" both match Signal because they provide information about the request. "Determining whether additional verification is required" matches Decision because the policy evaluates the available information. "Prompting the user for additional verification" matches Enforcement because the system carries out the requirement.

The distinction between Decision and Enforcement is whether Microsoft Entra Conditional Access is selecting an outcome or acting on it. A Signal supplies information before either of those stages.

[Describe Azure conditional access](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/5-conditional-access/)
</details>

## Question #301

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. You can assign an Azure role directly to a Microsoft Entra group.
2. An application needs a user account to receive an Azure role assignment.
3. A managed identity can receive an Azure role at resource group scope.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"You can assign an Azure role directly to a Microsoft Entra group." Yes. Group members receive the permissions granted through the group's role assignment. "A managed identity can receive an Azure role at resource group scope." Yes. A managed identity is a security principal, and a resource group is a supported scope.

"An application needs a user account to receive an Azure role assignment." No. An application can use a service principal to receive permissions. Azure role-based access control supports identities that represent applications as well as identities that represent people.

[What is Azure role-based access control (Azure RBAC)?](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
</details>

## Question #302

Your Azure virtual machine has a public IP address and listens on TCP port 443. Its network security group is the only thing blocking internet clients. Which change lets them connect?

- **A.** Allow outbound TCP 443
- **B.** Enable Azure DDoS Protection
- **C.** Allow inbound TCP 80
- **D.** Allow inbound TCP 443

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Allow inbound TCP 443 permits clients to initiate connections to the port where the virtual machine is listening. Because the virtual machine already has a public IP address, an inbound security rule that allows the intended client addresses, with a higher priority (a lower number) than any conflicting deny rule, removes the remaining barrier.

Allow outbound TCP 443 permits connections initiated from the virtual machine. Enable Azure DDoS Protection helps defend against traffic floods but does not create an inbound allow rule. Allow inbound TCP 80 permits traffic to a different destination port, so it leaves the service on port 443 inaccessible.

[Azure network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
</details>

## Question #303

Which two layers of defense in depth cover datacenter entry controls and restrictions on traffic between subnets? Each correct answer presents part of the solution.

- **A.** Network
- **B.** Perimeter
- **C.** Physical security
- **D.** Compute

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Physical security covers safeguards that restrict entry to datacenters and access to the hardware inside them. Network covers segmentation and controls that restrict communication between resources. Placing workloads in separate subnets and controlling traffic between them illustrates this layer.

Perimeter focuses on threats reaching the environment from outside, such as large-scale denial-of-service attacks. Compute focuses on securing virtual machines and other computing resources. Protecting a virtual machine's operating system serves a different purpose from controlling building entry or communication between subnets.

[Describe defense-in-depth](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/8-describe-defense-depth/)
</details>

## Question #304

You place two VMs in different resource groups in one region. How does this affect their protection from a datacenter failure?

- **A.** It protects them, because each group uses its own datacenter
- **B.** It does not protect them, because a resource group is only a container
- **C.** It protects them, because each group has its own power source
- **D.** It protects them from the loss of the whole region

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A resource group is a container that holds related resources for an Azure solution. Placing VMs in different resource groups only organizes them: it does not change where the VMs run, so both can still sit in the same datacenter and fail together. Protection from a datacenter loss comes from deploying the VMs across different availability zones.

The options that say each group uses its own datacenter or its own power source are wrong because membership in a resource group does not set physical placement. Protection from the loss of the whole region is wrong too, because the VMs stay in one region whichever resource group holds them.

[Availability options for Azure Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/availability)
</details>

## Question #305

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A web app can connect to a database in a different resource group.
2. Resources automatically inherit the tags that you assign to their resource group.
3. You can use a resource group to control administrative access to its resources.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"A web app can connect to a database in a different resource group." Yes. Resource group membership does not prevent communication when network settings and permissions allow it. "You can use a resource group to control administrative access to its resources." Yes. An administrator can assign permissions at the resource group scope.

"Resources automatically inherit the tags that you assign to their resource group." No. Tags applied to a resource group describe that group. You can assign tags directly to individual resources or configure a policy to apply tags from the group.

[What is Azure Resource Manager?](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
</details>

## Question #306

Your university assigns separate Azure subscriptions to its campuses. Which two boundaries does this establish for a campus? Each correct answer presents part of the solution.

- **A.** Network isolation
- **B.** Billing
- **C.** Geographic location
- **D.** Access control

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Billing and Access control are subscription boundaries. The university can track a campus's resource charges separately and assign administrators permissions over that campus's subscription. This lets campuses manage their spending and administrative responsibilities independently.

Network isolation depends on how virtual networks and their connections are configured. Networks in different subscriptions can communicate through peering. Geographic location depends on the regions selected when deploying resources. A campus can deploy resources in multiple supported regions within its subscription, and separate subscriptions can contain resources in the same region.

[Describe Azure management infrastructure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure)
</details>

## Question #307

Which compute option runs isolated application instances on a shared host without requiring a separate guest operating system per instance?

- **A.** Azure Virtual Machines
- **B.** Availability sets
- **C.** Azure Virtual Machine Scale Sets
- **D.** Containers

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Containers isolate application processes while allowing multiple instances to share the host operating system kernel. This reduces the overhead of running a separate guest operating system for each application instance. With a managed offering such as Azure Container Instances, the customer also avoids managing the host machines.

Azure Virtual Machines run individual guest operating systems that customers manage. Availability sets distribute virtual machines across fault domains to improve availability. Azure Virtual Machine Scale Sets manage groups of virtual machines and adjust their instance count. Both grouping features retain the virtual machines' separate operating systems.

[Describe Azure containers](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/5-containers)
</details>

## Question #308

You need to filter traffic to Azure print servers by source address, protocol, and destination port. What should you configure?

- **A.** A route table
- **B.** A network security group
- **C.** A service tag
- **D.** An application security group

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A network security group contains rules that allow or deny inbound and outbound traffic. You can specify the source address, destination address, protocol, and ports in a rule to restrict which clients can reach the print servers.

A route table determines where network traffic travels. A service tag represents IP address ranges associated with an Azure service and can simplify a security rule. An application security group collects network interfaces into a group that rules can reference. The latter two features identify traffic sources or destinations but do not independently enforce filtering rules.

[Azure network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
</details>

## Question #309

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. You can associate a network security group with a virtual machine's network interface.
2. A network security group contains rules that allow or deny inbound and outbound network traffic.
3. A network security group can filter traffic only by port number, not by IP address or protocol.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"You can associate a network security group with a virtual machine's network interface." Yes. This lets you apply traffic rules at the interface level. "A network security group contains rules that allow or deny inbound and outbound network traffic." Yes. Each rule applies to traffic in one direction, so the group can filter both traffic entering and traffic leaving.

"A network security group can filter traffic only by port number, not by IP address or protocol." No. Network security group rules allow or block traffic based on factors such as source and destination IP address, port, and protocol, so port number is only one of the factors.

[How Network Security Groups Filter Network Traffic in Azure](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works)
</details>

## Question #310

Which connection from an on-premises network to Azure offers more consistent latency by bypassing the public internet through a connectivity provider?

- **A.** Site-to-site VPN
- **B.** Virtual network peering
- **C.** Azure ExpressRoute
- **D.** Point-to-site VPN

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure ExpressRoute connects an on-premises network to Microsoft cloud services through a private connection. A connectivity provider can supply the circuit. Bypassing the public internet generally provides more predictable latency, greater reliability, and higher speeds than a typical internet connection.

Site-to-site VPN connects networks using an encrypted tunnel that commonly crosses the public internet. Virtual network peering connects Azure virtual networks directly to one another. Point-to-site VPN connects an individual client device to an Azure virtual network through an encrypted tunnel, which serves a different connectivity requirement.

[Describe Azure ExpressRoute](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/4-expressroute)
</details>

## Question #311

Match each description to the appropriate Azure endpoint type. Each value may be used once, more than once, or not at all.

1. Extends a virtual network's identity to an Azure storage account so traffic takes an optimized route.
2. Provides a network interface with a private IP address from your virtual network.
3. Uses a public IP address for internet connectivity.
4. Unless access is restricted, can be accessed from anywhere in the world.

- **A.** Private endpoint
- **B.** Service endpoint
- **C.** Public endpoint

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-C, 4-C

Service endpoint matches "Extends a virtual network's identity to an Azure storage account so traffic takes an optimized route." Private endpoint matches "Provides a network interface with a private IP address from your virtual network." Public endpoint matches "Uses a public IP address for internet connectivity." and "Unless access is restricted, can be accessed from anywhere in the world."

A Service endpoint extends the virtual network's identity to Azure resource types such as storage accounts and Azure SQL databases, which are then reached over an optimized route while they keep their public endpoint. A Private endpoint exists within a virtual network and has a private IP address from that network's address space. A Public endpoint has a public IP address and, unless access is restricted, can be accessed from anywhere in the world.

[Describe Azure virtual networking](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/2-virtual-network)
</details>

## Question #312

Which two protocols does Azure Files offer for mounting Azure file shares from on-premises and cloud clients? Each correct answer presents a complete solution.

- **A.** SMB
- **B.** SFTP
- **C.** NFS
- **D.** iSCSI

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

SMB (Server Message Block) and NFS (Network File System) are the two industry-standard protocols Azure Files offers for mounting Azure file shares, and the shares can be mounted from cloud or on-premises environments when network connectivity and permissions allow it. You choose the protocol that best fits your workload when you create the share, and one share is not accessed with both.

SFTP (SSH File Transfer Protocol) supports transferring files to and from Azure Blob Storage. It is not a mounting protocol for Azure Files. iSCSI provides block-level access to storage volumes, such as Azure Elastic SAN volumes, instead of file-level access to an Azure file share.

[SMB File Shares in Azure Files](https://learn.microsoft.com/en-us/azure/storage/files/files-smb-protocol)
</details>

## Question #313

You retain database backups for seven years and can wait a day for rare restores. Which Azure Blob Storage tier minimizes storage costs?

- **A.** Cold
- **B.** Hot
- **C.** Cool
- **D.** Archive

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Archive offers the lowest storage cost for blob data that you rarely retrieve. Archived backups are offline, so you must first bring one back online, which is called rehydration, before you can read it. The seven-year retention period and the ability to wait for a restore make that trade-off suitable.

Cold keeps rarely accessed data online for fast retrieval at a higher storage cost. Hot favors frequently accessed data and has higher storage charges. Cool also keeps data online and suits infrequent access when prompt retrieval matters. The backup requirements allow the longer retrieval time associated with offline storage.

[Access tiers for blob data](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview)
</details>

## Question #314

Which Azure File Sync feature keeps frequently accessed files on a local server and retrieves other files on demand?

- **A.** Sync groups
- **B.** Cloud tiering
- **C.** Server endpoints
- **D.** Cloud endpoints

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Cloud tiering reduces local storage requirements by keeping frequently accessed file content on the Windows server. Less frequently accessed content stays in an Azure file share. Users can still browse the local directory and open a tiered file to retrieve its content when needed.

Sync groups define which endpoints synchronize their files with one another. Server endpoints identify the local paths that participate in synchronization. Cloud endpoints identify the Azure file shares involved in that synchronization. These components establish the synchronization relationship, while cloud tiering determines which file content remains available locally.

[Identify Azure file movement options](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/7-identify-azure-file-movement-options)
</details>

## Question #315

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Your organization manages user accounts while Microsoft keeps Microsoft Entra ID available worldwide.
2. Using Microsoft Entra ID requires you to deploy domain controllers on Azure virtual machines.
3. Microsoft Entra ID can provide access to cloud applications developed by your organization.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Your organization manages user accounts while Microsoft keeps Microsoft Entra ID available worldwide." Yes. Microsoft operates the directory service, while your administrators manage the identities it contains. "Microsoft Entra ID can provide access to cloud applications developed by your organization." Yes. Developers can integrate their applications with Microsoft Entra ID so employees can use their existing organizational identities.

"Using Microsoft Entra ID requires you to deploy domain controllers on Azure virtual machines." No. Microsoft Entra ID is a managed cloud service. Deploying and maintaining domain controllers is a responsibility associated with running your own Active Directory Domain Services environment.

[Describe Azure directory services](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/2-directory-services)
</details>

## Question #316

Your company is adopting a cloud app. What makes existing on-premises Active Directory accounts available in Microsoft Entra ID?

- **A.** Single sign-on
- **B.** Directory synchronization
- **C.** Microsoft Entra multifactor authentication
- **D.** Self-service password reset

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Directory synchronization creates corresponding identities in Microsoft Entra ID and keeps their information consistent with on-premises Active Directory. Your employees can then use their existing organizational identities when accessing the cloud app.

Single sign-on lets users access multiple applications after signing in once, but it does not create the corresponding cloud accounts. Microsoft Entra multifactor authentication strengthens sign-in by requesting additional verification. It does not synchronize accounts between directories. Self-service password reset lets users recover access to an existing account without contacting the help desk.

[What is hybrid identity with Microsoft Entra ID?](https://learn.microsoft.com/en-us/entra/identity/hybrid/whatis-hybrid-identity)
</details>

## Question #317

Intune flags Android tablets missing security patches. Which Microsoft Entra Conditional Access requirement should you use to block those tablets from a dispatch app?

- **A.** Multifactor authentication
- **B.** Terms of use acceptance
- **C.** Device compliance
- **D.** A password change

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Device compliance lets Microsoft Entra Conditional Access use the status that Microsoft Intune assigns to a tablet. Intune can evaluate its security patch level. Requiring a compliant device prevents a tablet that fails that check from accessing the dispatch app.

Multifactor authentication verifies the user's identity through additional factors. Terms of use acceptance requires the user to agree to stated conditions before gaining access. A password change helps address risks associated with a user's credentials. These user actions leave the tablet's missing security patches unresolved.

[How to Require Device Compliance with Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-device-compliance)
</details>

## Question #318

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Microsoft Entra ID authenticates users when they sign in to the Azure portal.
2. Signing in to the Azure portal grants permission to modify existing Azure resources.
3. Azure role-based access control determines which actions a user can perform on Azure resources.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Microsoft Entra ID authenticates users when they sign in to the Azure portal." Yes. Authentication establishes the identity of the person signing in. "Azure role-based access control determines which actions a user can perform on Azure resources." Yes. Azure role assignments grant permissions at a defined scope, such as a resource group or subscription.

"Signing in to the Azure portal grants permission to modify existing Azure resources." No. Successful authentication establishes who the user is. The user also needs authorization for the requested change. For example, someone with the Reader role can sign in and inspect resources without permission to modify them.

[What is Azure role-based access control (Azure RBAC)?](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
</details>

## Question #319

Match each description of the access a new group member receives to the Azure built-in role assigned to the group, which has no other role assignments. Each role may be used once, more than once, or not at all.

1. Can view resources but cannot make changes
2. Manage resources and assign Azure roles
3. Manage resources without assigning Azure roles
4. Can inspect resource settings but cannot edit them

- **A.** Contributor
- **B.** Reader
- **C.** Owner

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-C, 3-A, 4-B

Reader matches both "Can view resources but cannot make changes" and "Can inspect resource settings but cannot edit them" because it grants read access. Owner matches "Manage resources and assign Azure roles" because it includes permission to manage access. Contributor matches "Manage resources without assigning Azure roles" because it permits resource management but excludes role assignment.

When an administrator assigns a role to a group, new members receive the permissions granted to that group at the assigned scope. The distinction between Owner and Contributor is especially important when someone needs to grant another user access to resources.

[Azure roles, Microsoft Entra roles, and classic subscription administrator roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/rbac-and-directory-admin-roles)
</details>

## Question #320

A game server faces floods of UDP packets. Which Azure service mitigates this attack automatically?

- **A.** Azure Firewall
- **B.** Network security groups
- **C.** Azure Web Application Firewall
- **D.** Azure DDoS Protection

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Azure DDoS Protection mitigates large volumes of malicious traffic at the perimeter. It can absorb and filter a UDP flood before it overwhelms the game server.

Azure Firewall inspects network traffic and enforces security rules, but it does not absorb and scrub volumetric floods. Network security groups allow or deny traffic according to configured rules. Azure Web Application Firewall protects web applications against threats such as SQL injection, which involve different traffic and attack patterns.

[Azure DDoS Protection Overview](https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-protection-overview)
</details>

## Question #321

Which two controls belong to the identity and access layer of the defense-in-depth model for Azure resources? Each correct answer presents part of the solution.

- **A.** Single sign-on
- **B.** Virtual machine patching
- **C.** Multifactor authentication
- **D.** Network segmentation

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Single sign-on lets a user access multiple trusted applications with one sign-in. Multifactor authentication strengthens that sign-in by requiring additional verification. Both controls help secure identities and access to resources. This layer also includes auditing sign-in events and changes so administrators can investigate suspicious activity.

Virtual machine patching belongs to the compute layer because it addresses vulnerabilities in operating systems and software. Network segmentation belongs to the network layer because it restricts communication between resources and helps prevent an attacker from moving between systems.

[Describe defense-in-depth](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/8-describe-defense-depth/)
</details>

## Question #322

Your team runs two Azure virtual machines in the same region, of the same size and running the same operating system, both billed pay-as-you-go. For each statement, select Yes if it is true. Otherwise, select No.

1. Attaching more storage to one of them can raise its cost.
2. The operating system license can change the cost of a virtual machine of a given size.
3. A machine that is deallocated for half of the month has the same compute charge as one that runs all month.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"Attaching more storage to one of them can raise its cost." is true: besides the processor and number of cores, a virtual machine's price depends on the attached storage and the network interface. "The operating system license can change the cost of a virtual machine of a given size." is true: licensing for the operating system or other software is also part of what a VM costs.

"A machine that is deallocated for half of the month has the same compute charge as one that runs all month." is false: with pay-as-you-go you pay for the resources you use during a billing cycle, and a deallocated VM is not billed for compute, so the machine that runs all month has the higher compute charge.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #323

You want to cut the cost of Azure virtual machines that sit idle overnight. For each statement, select Yes if it is true. Otherwise, select No.

1. Shutting down the operating system from inside a virtual machine stops its compute charges.
2. A virtual machine in the Stopped (deallocated) state doesn't incur compute charges.
3. When you deprovision a virtual machine, its storage and networking resources always deprovision at the same time.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-B

"A virtual machine in the Stopped (deallocated) state doesn't incur compute charges." is true: the Deallocated state is not billed for instance usage, although resources such as disks and networking continue to incur charges.

"Shutting down the operating system from inside a virtual machine stops its compute charges." is false: a shutdown from within the guest OS leaves the VM in the Stopped state, still allocated on a host, and that state is billed; to end compute charges, you stop the VM from Azure so that it is deallocated. "When you deprovision a virtual machine, its storage and networking resources always deprovision at the same time." is false: those additional resources may not deprovision with the VM, so you keep an eye on leftovers to control cloud costs.

[States and billing status](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing)
</details>

## Question #324

Which service gives you one unified view of your data across on-premises, multicloud, and SaaS sources, with automated discovery and sensitive data classification?

- **A.** Microsoft Purview
- **B.** Azure Monitor
- **C.** Azure Policy
- **D.** Azure Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Microsoft Purview is a family of data security, data governance, and data compliance solutions. It pulls together insights about data that lives on-premises, in several clouds, and in SaaS apps, using automated data discovery, sensitive data classification, and end-to-end lineage.

Azure Monitor collects logs and metrics from resources and applications to analyze their performance and health; it doesn't classify your data. Azure Policy enforces organizational standards on resource settings, such as allowed regions, and doesn't discover or classify data. Azure Advisor analyzes your Azure resource configuration and usage and gives recommendations; it doesn't give you a view of your data estate.

[Describe the purpose of Microsoft Purview](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/2-describe-purpose-microsoft-purview)
</details>

## Question #325

Your organization uses Microsoft Purview. For each statement, select Yes if it is true. Otherwise, select No.

1. Microsoft Purview can automatically discover data in on-premises, multicloud, and SaaS sources.
2. Microsoft Purview can classify only data that is stored in Azure.
3. Microsoft Purview includes solutions that help protect sensitive data across clouds, apps, and devices.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Microsoft Purview can automatically discover data in on-premises, multicloud, and SaaS sources." is true: automated data discovery is one of the core abilities of Purview, and it reaches data on-premises, in several clouds, and in SaaS apps. "Microsoft Purview includes solutions that help protect sensitive data across clouds, apps, and devices." is true: its data security solutions do this.

"Microsoft Purview can classify only data that is stored in Azure." is false: Purview covers sensitive data classification across data on-premises, in several clouds, and in SaaS apps, not just Azure.

[Describe the purpose of Microsoft Purview](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/2-describe-purpose-microsoft-purview)
</details>

## Question #326

To create and manage Azure resources through a graphical interface in a web browser, you sign in at ____. Select the answer that correctly completes the sentence.

- **A.** portal.azure.com
- **B.** shell.azure.com
- **C.** entra.microsoft.com
- **D.** learn.microsoft.com

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The Azure portal, at portal.azure.com, is a web-based, unified console where you create and manage all your Azure resources through a graphical user interface, in any supported browser.

shell.azure.com opens Azure Cloud Shell on its own: a browser-accessible terminal where you manage resources with Bash or PowerShell commands, not a graphical console. entra.microsoft.com is the Microsoft Entra admin center, which manages Microsoft Entra products such as users, groups and Conditional Access policies, not all Azure resources. learn.microsoft.com is Microsoft Learn, the documentation and training site, where you read about Azure but don't manage resources.

[What is the Azure portal? - Azure portal](https://learn.microsoft.com/en-us/azure/azure-portal/azure-portal-overview)
</details>

## Question #327

From a laptop that has only a web browser and no installed software, you need to restart an Azure virtual machine. Which two tools can do it? Each correct answer presents a complete solution.

- **A.** Azure portal
- **B.** Azure Cloud Shell
- **C.** The AzCopy utility
- **D.** Azure Arc

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

The Azure portal is a web-based, unified console, so you can sign in from a browser and restart the virtual machine from its page. Azure Cloud Shell is a browser-based shell with no local installation or configuration required, so you can run an Azure CLI or Azure PowerShell command that restarts the virtual machine.

The AzCopy utility is a command-line tool that copies blobs or files to or from a storage account; it moves data and cannot restart a virtual machine. Azure Arc projects non-Azure resources, such as on-premises servers, into Azure Resource Manager so that Azure tools can manage them; it is not a browser tool and adds nothing for a virtual machine that already runs in Azure.

[Describe tools for interacting with Azure](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/2-describe-interacting-azure)
</details>

## Question #328

Match each task to the Azure tool that you use for it.

1. Find and deploy a virtual machine image that a third-party vendor publishes
2. Run Azure CLI commands in a browser terminal without installing anything
3. Analyze and track your Azure spending over time
4. Allow new resources only in approved regions

- **A.** Azure Policy
- **B.** Microsoft Marketplace
- **C.** Microsoft Cost Management
- **D.** Azure Cloud Shell

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-D, 3-C, 4-A

Microsoft Marketplace fits "Find and deploy a virtual machine image that a third-party vendor publishes": it is a single destination to find, try, and buy partner solutions, including virtual machines, and you can deploy them from the Azure portal. Azure Cloud Shell fits "Run Azure CLI commands in a browser terminal without installing anything", as a browser-accessible terminal with the Azure CLI ready to use. Microsoft Cost Management fits "Analyze and track your Azure spending over time", because it analyzes, monitors and manages Azure costs. Azure Policy fits "Allow new resources only in approved regions" by enforcing rules such as allowed regions.

The usual mix-up is Microsoft Marketplace with Microsoft Cost Management, because a Marketplace purchase also adds to your bill, with billing set by the vendor. Marketplace is where you find and deploy an offer; Cost Management is where you analyze what everything costs afterward.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #329

Match each description to the Azure tool that it describes.

1. Lists security recommendations next to cost, reliability and performance recommendations in one dashboard
2. Assesses resources against security policies and produces the security recommendations
3. Collects metrics and logs from resources and alerts when a defined condition is met

- **A.** Azure Monitor
- **B.** Azure Advisor
- **C.** Microsoft Defender for Cloud

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-C, 3-A

Azure Advisor matches "Lists security recommendations next to cost, reliability and performance recommendations in one dashboard": its dashboard shows personalized recommendations in categories such as reliability, security, performance and cost. Microsoft Defender for Cloud matches "Assesses resources against security policies and produces the security recommendations": it assesses resources against built-in and custom security policies and turns the results into security recommendations. Azure Monitor matches "Collects metrics and logs from resources and alerts when a defined condition is met", because it gathers logs and metrics and raises alerts when a condition you defined is met.

The key point is where the security advice comes from. Advisor includes your recommendations from Microsoft Defender for Cloud, so the same security recommendation can appear in both tools, but Defender for Cloud is the service that produces it.

[Introduction to Azure Advisor](https://learn.microsoft.com/en-us/azure/advisor/advisor-overview)
</details>

## Question #330

Match each need to the tool that meets it.

1. See outages and planned maintenance for the Azure services and regions that you use
2. Check whether one specific virtual machine is available right now
3. View a public global page that shows widespread Azure service incidents
4. Get notified when a metric of your resource crosses a threshold that you set

- **A.** Azure Resource Health
- **B.** Azure Monitor alerts
- **C.** Azure Service Health
- **D.** Azure Status

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-C, 2-A, 3-D, 4-B

Azure Service Health meets "See outages and planned maintenance for the Azure services and regions that you use": its view is personalized to what you use. Azure Resource Health meets "Check whether one specific virtual machine is available right now", because it reports the health of an individual resource such as a specific VM. Azure Status meets "View a public global page that shows widespread Azure service incidents", as a public global view of Azure service health and incidents with wide-ranging impact. Azure Monitor alerts meet "Get notified when a metric of your resource crosses a threshold that you set", since an alert rule fires when your condition is met.

The common mix-up is Azure Status with Azure Service Health: Azure Status shows one global picture, while Service Health knows which services you use. Its events are also recorded in the Azure Monitor activity log, so you can track them from Azure Monitor.

[What is Azure Service Health?](https://learn.microsoft.com/en-us/azure/service-health/overview)
</details>

## Question #331

You review ____ to find out who deleted a storage account three weeks ago. Select the answer that correctly completes the sentence.

- **A.** Azure Monitor activity log
- **B.** Azure Advisor
- **C.** Azure Resource Health
- **D.** Microsoft Defender for Cloud

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The activity log in Azure Monitor records management (control plane) operations through Resource Manager, such as creating or deleting a storage account, along with who made each change. Azure keeps activity log events for 90 days at no charge, so an action from three weeks ago is still there; for longer retention you send the entries elsewhere with a diagnostic setting.

Azure Advisor analyzes your resource configuration and usage and recommends improvements for cost, performance, reliability and security; it does not record who did what. Azure Resource Health shows whether an individual resource is available and whether Azure service problems made it unavailable, without naming who changed it. Microsoft Defender for Cloud assesses security posture and raises security recommendations and alerts; it is not an audit trail of management operations.

[Activity Log in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/activity-log)
</details>

## Question #332

You run an inventory app on an Azure virtual machine around the clock, its load will stay steady for three years, and it must never be evicted. You need a lower compute cost than pay-as-you-go. Which two options should you use? Each correct answer presents a complete solution.

- **A.** Azure Reservations
- **B.** Azure Spot Virtual Machines
- **C.** Azure savings plan for compute
- **D.** Azure pricing calculator

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Azure Reservations and Azure savings plan for compute both trade a one-year or three-year commitment for lower prices. A reservation locks in savings for a specific resource, size, and region and works best when usage is stable and predictable, which fits a virtual machine that runs all day at a steady load. A savings plan commits to a fixed hourly spend and discounts eligible compute such as Azure Virtual Machines. Either one gives a billing discount on eligible usage and moves that usage off pay-as-you-go rates; neither changes how the virtual machine runs.

"Azure Spot Virtual Machines" are cheap because they use unused capacity, but Azure can evict them whenever it needs the capacity back, with a best-effort warning of up to 30 seconds, and they offer no high availability guarantees, so they suit workloads that can handle interruptions, not an app that must never be evicted. "Azure pricing calculator" estimates what resources would cost; it is for information purposes, and nothing you add to it changes your bill.

[What are Azure Reservations? - Microsoft Cost Management](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations)
</details>

## Question #333

Match the descriptions to the Azure tools you use to manage resources. Each value may be used once, more than once, or not at all.

1. A web-based console with a graphical user interface
2. Runs cmdlets and installs on Windows, Linux, and Mac
3. Runs az commands and installs on Windows, Linux, and Mac
4. A browser-based shell that needs no local installation

- **A.** Azure portal
- **B.** Azure Advisor
- **C.** Azure CLI
- **D.** Azure Cloud Shell
- **E.** Azure PowerShell

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-E, 3-C, 4-D

The Azure portal is "A web-based console with a graphical user interface" for managing your subscription. Azure PowerShell "Runs cmdlets and installs on Windows, Linux, and Mac", with commands that call the Azure REST API. The Azure CLI "Runs az commands and installs on Windows, Linux, and Mac", and does the same work as Azure PowerShell with a different syntax. Azure Cloud Shell is "A browser-based shell that needs no local installation", and it supports both Azure PowerShell and the Azure CLI.

Azure Advisor matches no description: it evaluates your resources and makes recommendations, and none of the four descriptions fits it. A common mistake is to pair the az description with Azure Cloud Shell. Cloud Shell offers the Azure CLI too, but it runs in the browser, while the Azure CLI is the tool you install on Windows, Linux, and Mac.

[Describe tools for interacting with Azure](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/2-describe-interacting-azure)
</details>

## Question #334

Your company's directory runs on Microsoft Entra ID Free, and you need to lower next month's Azure bill. Which action helps?

- **A.** Deleting inactive Entra ID user accounts
- **B.** Deleting disks left by removed VMs
- **C.** Deleting an empty virtual network

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Deleting disks left by removed VMs lowers the bill. When you provision a virtual machine, storage and networking resources are provisioned with it, and deprovisioning the VM may leave them behind; billable ones, such as the disks, keep adding cost until you clean them up.

Deleting inactive Entra ID user accounts doesn't lower the bill: Microsoft Entra ID Free is included with Microsoft cloud subscriptions such as Azure, so the accounts in it carry no extra charge, even though removing them can still be good security practice. Deleting an empty virtual network saves nothing either, because there's no charge for using Azure Virtual Network itself; standard charges apply to resources such as VMs.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #335

Your company is comparing Azure regions for a new workload. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Some inbound data transfers, meaning data going into Azure datacenters, are free of charge.
2. Running an identical virtual machine in two Azure regions can produce two different costs.
3. Outbound data transfer costs the same no matter which Azure regions the data moves between.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"Some inbound data transfers, meaning data going into Azure datacenters, are free of charge." Yes: bandwidth is data moving in and out of Azure datacenters, and some inbound data transfers are free. "Running an identical virtual machine in two Azure regions can produce two different costs." Yes: the cost of power, labor, taxes and fees varies by location, so provisioning the same virtual machine in different regions may result in different costs, just as the same storage account can.

"Outbound data transfer costs the same no matter which Azure regions the data moves between." No: pricing for data leaving Azure datacenters is based on billing zones, which are geographical groupings of regions, and moving data within Europe costs less than moving it from Europe to Asia or South America.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #336

You are estimating the monthly cost of a new Azure storage account for archived logs. Which two choices affect the price? Each correct answer presents a complete solution.

- **A.** The tags you apply to it
- **B.** The region you deploy it in
- **C.** The resource group that holds it
- **D.** How quickly you need the data

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

The type of a resource, its settings and its Azure region all affect what it costs. For a storage account, the settings that change the price include how fast you need to access the data, which matters for archived logs that are rarely read, and creating the same storage account in a different region may show a different cost.

The tags you apply to it are metadata that help you group resources and report on costs; they organize the bill without changing the price of the storage. The resource group that holds it helps keep related resources organized, and it isn't one of the cost factors Microsoft lists: resource type, consumption, maintenance, geography, subscription type and Azure Marketplace purchases.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #337

Select the answer that correctly completes the sentence. In Azure, a resource tag is made up of ____.

- **A.** a role and a scope
- **B.** a name and a value
- **C.** a condition and an effect
- **D.** a lock level and notes

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A resource tag consists of a name and a value, such as Environment = Production. Tags are metadata, and you can assign one or more tags to an Azure resource, for example one for its cost center and another for its owner.

A role and a scope are parts of an Azure role-based access control (Azure RBAC) role assignment, which also names a security principal. A condition and an effect make up an Azure Policy definition, where the effect, such as deny, takes place when the conditions are met. A lock level and notes describe a resource lock, which prevents deletion or modification of a resource.

[Describe the purpose of tags](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/7-describe-purpose-of-tags)
</details>

## Question #338

New resources must be restricted to two approved Azure regions, even for users who hold the Owner role. What should you use?

- **A.** Azure role-based access control
- **B.** Resource locks
- **C.** Azure Policy
- **D.** Microsoft Cost Management

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure Policy enforces rules on resource properties, and its built-in Allowed Locations definition denies new resources outside the regions you list. With a Deny effect, Policy evaluates the resource being created, so even a user whose role allows the deployment is blocked when the resource wouldn't comply, as long as the policy is assigned at a scope that the Owners can't change, such as a management group.

Azure role-based access control manages which actions users can take at a scope, so an Owner could still deploy to any region. Resource locks prevent deletion or modification of resources across all users and roles, and they can't restrict where new resources go. Microsoft Cost Management analyzes and monitors spending with tools such as budgets and alerts, and it doesn't block deployments.

[Overview of Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
</details>

## Question #339

Your team runs several Azure virtual machines and reviews Azure Advisor weekly. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Azure Advisor analyzes your resource configuration and usage telemetry to recommend solutions.
2. Viewing Azure Advisor recommendations for a subscription requires the Contributor role on that subscription.
3. Security is one of the recommendation categories on the Azure Advisor dashboard.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Azure Advisor analyzes your resource configuration and usage telemetry to recommend solutions." Yes: Advisor is a digital cloud assistant that analyzes your resource configuration and usage telemetry and then recommends solutions for cost, performance, reliability and security. "Security is one of the recommendation categories on the Azure Advisor dashboard." Yes: the Advisor dashboard divides its recommendations into five categories: reliability, security, performance, cost and operational excellence.

"Viewing Azure Advisor recommendations for a subscription requires the Contributor role on that subscription." No: you can access Advisor recommendations as the Owner, Contributor, or Reader of a subscription, resource group, or resource, so a Reader on the subscription can view them too.

[Introduction to Azure Advisor](https://learn.microsoft.com/en-us/azure/advisor/advisor-overview)
</details>

## Question #340

You manage Azure resources for a logistics company. Match each need to the tool that meets it. Each value may be used once, more than once, or not at all.

1. Check whether an outage reported in the news affects Azure services in any region
2. Review planned maintenance for the Azure services and regions your subscriptions use
3. Find out whether one specific virtual machine has a problem on the Azure side
4. Get an alert when an Azure service incident affects a service and region you use

- **A.** Azure Status
- **B.** Azure Service Health
- **C.** Azure Resource Health
- **D.** Azure Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-C, 4-B

Azure Status fits "Check whether an outage reported in the news affects Azure services in any region", because it gives a global picture of Azure health across all services and regions. Azure Service Health fits "Review planned maintenance for the Azure services and regions your subscriptions use" and "Get an alert when an Azure service incident affects a service and region you use": it focuses on the services and regions you use, shows outages, planned maintenance and health advisories, and can notify you through alerts. Azure Resource Health fits "Find out whether one specific virtual machine has a problem on the Azure side", since it reports whether a single resource is running normally and whether an issue is on Azure's side or yours.

Azure Advisor is not used: it recommends best-practice changes, such as for reliability, security and cost, and doesn't report outages. A common mistake is to pick Azure Status for the alert; it is one global view for everyone, while Service Health knows which services matter to you.

[Describe Azure Service Health](https://learn.microsoft.com/en-us/training/modules/describe-monitoring-tools-azure/3-describe-azure-service-health)
</details>

## Question #341

You are setting up Azure Monitor alerts for a payment application. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. An action group can be used by only one alert rule.
2. An alert can start an automation runbook when its rule's conditions are met.
3. An alert rule based on log data can notify your team through an SMS message.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-A

"An action group can be used by only one alert rule." No: multiple alert rules can use the same action group, so you create the group once and apply it to multiple rules. "An alert can start an automation runbook when its rule's conditions are met." Yes: when the conditions of an alert rule are met, the alert initiates its action group, and an action group can include automation runbooks as well as Azure functions, logic apps and webhooks.

"An alert rule based on log data can notify your team through an SMS message." Yes: you can alert on any metric or log data source in Azure Monitor, and an action group's notification methods include email, SMS and push notifications.

[Create and manage action groups in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups)
</details>

## Question #342

Your company is estimating the network traffic costs of its Azure workloads. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Some data transfer into Azure datacenters is free.
2. Pricing for data leaving Azure datacenters is based on zones.
3. A billing zone is the same thing as an availability zone.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"Some data transfer into Azure datacenters is free." is Yes: some inbound data transfers, meaning data going into Azure datacenters, are free. "Pricing for data leaving Azure datacenters is based on zones." is Yes: for outbound data transfers, pricing is based on zones, which are geographical groupings of Azure regions used for billing.

"A billing zone is the same thing as an availability zone." is No: a billing zone is a geographical grouping of Azure regions used specifically for data-transfer pricing, which makes it a different concept from an availability zone.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #343

Before leaving your datacenter, your finance team wants a monthly estimate for the planned Azure resources. Which tool should you use?

- **A.** Microsoft Cost Management
- **B.** Azure pricing calculator
- **C.** Total Cost of Ownership (TCO) calculator
- **D.** Azure Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The Azure pricing calculator gives an estimated cost for provisioning resources in Azure before you deploy them. You can price individual resources or a whole solution, and nothing is provisioned or charged while you build the estimate, so it fits a finance team planning a move.

The Total Cost of Ownership (TCO) calculator has been retired, so it is no longer available for this estimate. Microsoft Cost Management analyzes, monitors and manages the Azure costs of resources you already run, with cost analysis, budgets and alerts, so it doesn't model a proposed configuration the way the pricing calculator does. Azure Advisor evaluates your existing Azure resources and recommends improvements, including cost efficiency, so it also needs resources that are already deployed.

[Explore the pricing calculator](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/3-compare-pricing-total-cost-of-ownership-calculators)
</details>

## Question #344

You want to price a planned batch-processing workload on Azure virtual machines before deployment. Which two can you do with the Azure pricing calculator? Each correct answer presents a complete solution.

- **A.** Track last month's actual spend
- **B.** Compare estimates across regions
- **C.** Include associated network costs
- **D.** Lock in the quoted prices

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

"Include associated network costs" is right because the Azure pricing calculator estimates the cost of provisioned resources, including compute, storage and associated network costs. "Compare estimates across regions" is right because you can compare monthly estimates across regions, service tiers and redundancy options before deployment, and also account for storage type and access tier.

"Track last month's actual spend" is a job for Microsoft Cost Management, whose cost analysis shows the costs of resources you already run. "Lock in the quoted prices" is wrong because the calculator is for information purposes: its prices are an estimate, and nothing is provisioned when you add resources to it.

[Explore the pricing calculator](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/3-compare-pricing-total-cost-of-ownership-calculators)
</details>

## Question #345

Using the Microsoft Purview data map, an analyst finds a sensitive sales table on an on-premises SQL Server. Besides being able to find the table, what does the analyst need to read the table's contents?

- **A.** Permissions on the source system
- **B.** A reader role in Microsoft Purview
- **C.** A lineage map of the table
- **D.** An Azure Policy assignment

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Microsoft Purview data governance creates a map of your data estate with classification and lineage, shows where sensitive data is stored, and helps data consumers discover data and request access. Access to the underlying data still requires permissions on the source system, here the on-premises SQL Server.

A reader role in Microsoft Purview helps the analyst discover the table in the governance tool, but Microsoft Learn states that access to the underlying data requires permissions on the source system. A lineage map of the table shows how the data moves end to end; it describes the data and grants no access. An Azure Policy assignment controls or audits the configuration of Azure resources and does not give anyone access to the rows of a database.

[Describe the purpose of Microsoft Purview](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/2-describe-purpose-microsoft-purview)
</details>

## Question #346

You assign an enforced Azure Policy that allows only approved virtual machine sizes. An administrator then tries to resize an existing VM to an unapproved size. What happens?

- **A.** Azure Advisor reverts the size later
- **B.** The resize succeeds because the VM already exists
- **C.** The resize succeeds until a lock is added
- **D.** The resize request is blocked

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A policy that allows only certain virtual machine sizes is invoked when you create a new VM and whenever you resize an existing VM. Azure Policy can prevent noncompliant resources, so for a size outside the approved list, "The resize request is blocked" is what happens, the same as for a new VM of that size.

"The resize succeeds because the VM already exists" is wrong: the policy covers resizes of existing VMs, and Azure Policy also evaluates VMs created before the policy. "Azure Advisor reverts the size later" is wrong because Advisor makes recommendations that you can take, postpone or dismiss, and it does not enforce rules. "The resize succeeds until a lock is added" is wrong because a resource lock prevents a resource from being deleted or changed and is not needed for the policy to apply.

[Describe the purpose of Azure Policy](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/3-describe-purpose-azure-policy)
</details>

## Question #347

A Windows build server must run a nightly script of Azure cmdlets that creates test virtual machines. What should you install on the server?

- **A.** Azure Storage Explorer
- **B.** The Azure CLI
- **C.** The Az PowerShell module
- **D.** Microsoft Entra Connect

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The Az PowerShell module contains the Azure cmdlets: it is the current version of Azure PowerShell and the recommended module for managing Azure resources on Windows, Linux, and macOS. Installed on the server, it lets the script run its cmdlets, which call the Azure REST API to create the virtual machines on a repeatable schedule.

The Azure CLI provides broadly overlapping Azure management capabilities but uses az commands instead of PowerShell cmdlets, so it doesn't provide the Az cmdlets this script runs. Azure Storage Explorer is a standalone app with a graphical interface for managing files and blobs in a storage account; it doesn't run scripts. Microsoft Entra Connect synchronizes user identities between on-premises Active Directory and Microsoft Entra ID.

[What is Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/what-is-azure-powershell)
</details>

## Question #348

Your company runs workloads in its own datacenter and in another public cloud. Which two resource types running there can Azure Arc manage from Azure? Each correct answer presents a complete solution.

- **A.** Kubernetes clusters
- **B.** Microsoft Entra user accounts
- **C.** SQL Server instances
- **D.** Network routers and switches

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Azure Arc extends Azure management, compliance and monitoring to hybrid and multicloud environments by projecting non-Azure resources into Azure Resource Manager. The resource types it manages outside Azure include servers, Kubernetes clusters, Azure data services and SQL Server, so the clusters and the SQL Server instances in the datacenter and the other cloud can be managed as if they ran in Azure.

Microsoft Entra user accounts are identities, managed in Microsoft Entra ID, the cloud identity and access management service, and they are not a resource type that Azure Arc projects into Azure. Network routers and switches are not among the resource types Azure Arc manages outside Azure.

[Describe the purpose of Azure Arc](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/3-describe-purpose-of-azure-arc)
</details>

## Question #349

Your company runs dozens of virtual machines in Azure, and several of them are barely used. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Azure Advisor can recommend shutting down a virtual machine that went unused for seven days.
2. Azure Advisor resizes underused virtual machines to cheaper sizes by itself, without any action from you.
3. Recommendations to resize underused virtual machines appear in the Performance category of Azure Advisor.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"Azure Advisor can recommend shutting down a virtual machine that went unused for seven days." is Yes: Advisor identifies resources that weren't used at all over the last seven days, its default lookback period, and recommends shutting them down.

"Azure Advisor resizes underused virtual machines to cheaper sizes by itself, without any action from you." is No: Advisor recommends resizing when the current load fits a less expensive size, and each recommendation is a suggested action that you can take, postpone or dismiss. "Recommendations to resize underused virtual machines appear in the Performance category of Azure Advisor." is No: shutdown and resize recommendations for underused virtual machines are cost recommendations, in the Cost category that finds ways to reduce your Azure spending.

[Optimize virtual machine (VM) or virtual machine scale set (VMSS) spend by resizing or shutting down underutilized instances](https://learn.microsoft.com/en-us/azure/advisor/advisor-cost-recommendations)
</details>

## Question #350

Your payroll virtual machine stopped responding. In Azure monitoring, which view shows whether that machine is running normally and whether the cause is on Azure's side or yours?

- **A.** Azure Status
- **B.** Resource Health
- **C.** Service Health

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Resource Health zooms in on individual resources, such as a specific virtual machine. It tells you whether that resource is running normally or has a problem, and whether the issue is on Azure's side or yours, which is what you need for the payroll VM.

Azure Status gives a global picture of Azure health across all services and regions, so it helps during a widespread outage but says nothing about one machine. Service Health covers the Azure services and regions you use, with outages, planned maintenance and health advisories for your environment, and it does not diagnose a single resource.

[Describe Azure Service Health](https://learn.microsoft.com/en-us/training/modules/describe-monitoring-tools-azure/3-describe-azure-service-health)
</details>

## Question #351

Match each description to the Azure Monitor component it describes. Each value may be used once, more than once, or not at all.

1. Defines the condition, such as a metric crossing a threshold, that fires an alert
2. Sends an SMS and an email to the on-call engineers when an alert fires
3. Can be reused by notifications from Azure Service Health and Azure Advisor
4. Lets you write queries that find error patterns in collected logs

- **A.** Action group
- **B.** Alert rule
- **C.** Log Analytics
- **D.** Application Insights

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-A, 4-C

Alert rule matches "Defines the condition, such as a metric crossing a threshold, that fires an alert". Action group matches "Sends an SMS and an email to the on-call engineers when an alert fires", because action groups define who gets notified and what actions are taken, and it also matches "Can be reused by notifications from Azure Service Health and Azure Advisor", since action groups work across those services as well as Azure Monitor. Log Analytics matches "Lets you write queries that find error patterns in collected logs": it is where you write and run queries against the data Azure Monitor collects.

The common mistake is to expect the rule itself to send the notifications: the rule states the condition, and you attach an action group to decide who hears about it and what happens next. Application Insights is not used: it monitors the performance and usage of web applications.

[Describe Azure Monitor](https://learn.microsoft.com/en-us/training/modules/describe-monitoring-tools-azure/4-describe-azure-monitor)
</details>

## Question #352

You add two virtual machines and a managed database to the Azure pricing calculator to prepare a budget request. What happens in your Azure subscription?

- **A.** Capacity is reserved
- **B.** A budget is created
- **C.** Nothing is deployed or billed
- **D.** Estimated charges are billed

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The pricing calculator is for information purposes only and gives an estimated cost for resources you might provision. Nothing is provisioned when you add resources to it, and you are not charged for any services you select, so nothing is deployed or billed in your subscription.

Capacity is reserved is wrong, because the calculator provisions nothing, so no capacity is set aside for you. A budget is created is wrong: budgets are a feature of Microsoft Cost Management, where you set a spending threshold and get alerts. Estimated charges are billed is wrong, because the figures are only an estimate and you won't be charged for any services you select.

[Explore the pricing calculator](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/3-compare-pricing-total-cost-of-ownership-calculators)
</details>

## Question #353

Your organization has an Enterprise Agreement and tracks its Azure spending in Microsoft Cost Management. Which two alert types can appear in cost alerts?

- **A.** Metric alerts
- **B.** Credit alerts
- **C.** Resource Health alerts
- **D.** Budget alerts

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Cost alerts in Microsoft Cost Management give one place to check three alert types: budget alerts, credit alerts and department spending quota alerts. Credit alerts are generated at 90 and 100 percent of the Azure Prepayment credit balance of an Enterprise Agreement, and budget alerts notify you when spending reaches or exceeds a threshold you define, so both appear in cost alerts.

Metric alerts belong to Azure Monitor, where they evaluate resource metrics such as CPU use at regular intervals, and they do not track spending. Resource Health alerts are activity log alerts in Azure Monitor that report on the health of your resources, such as a virtual machine that becomes unavailable, and they are not cost alerts either.

[Describe the Microsoft Cost Management tool](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/6-describe-azure-tool)
</details>

## Question #354

You want to stop anyone, including users with the Owner role, from accidentally deleting a production storage account. Which feature should you apply to the storage account?

- **A.** Microsoft Cost Management
- **B.** A resource lock
- **C.** Azure role-based access control
- **D.** Azure Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A resource lock is right: it prevents a resource from being accidentally deleted or changed, and it applies regardless of role-based access control permissions, so even a user with the Owner role must remove the lock before deleting the storage account.

Microsoft Cost Management is wrong because it tracks and analyzes spending, so it cannot stop a deletion. Azure role-based access control is wrong because the Owner role already allows deletion, which is the risk in the question. Azure Advisor is wrong because it only gives recommendations and blocks nothing.

[Describe the purpose of resource locks](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/4-describe-purpose-resource-locks)
</details>

## Question #355

Select the answer that correctly completes the sentence. To flag existing storage accounts that allow public network access and to block new ones with that setting, you should use ____.

- **A.** Azure role-based access control
- **B.** Azure Policy
- **C.** Resource locks
- **D.** Azure Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure Policy creates, assigns and manages policies that control or audit your resources, so that resource configurations stay compliant with your standards. It evaluates existing resources and highlights the ones that are not compliant, and it can also deny the creation of noncompliant resources, which covers both flagging the current storage accounts and blocking new ones.

Azure role-based access control manages which users can perform actions at a scope based on their roles, and it does not evaluate a resource's settings. Resource locks prevent resources from being deleted or changed, but they do not check configurations or report noncompliance. Azure Advisor evaluates your resources and recommends improvements, but a recommendation does not stop a deployment that uses a setting you disallow.

[Describe the purpose of Azure Policy](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/3-describe-purpose-azure-policy)
</details>

## Question #356

Your engineers deploy resources from Azure Copilot suggestions and from scheduled scripts. You need to block public IP addresses on new virtual machines, however the change is proposed. What should you use?

- **A.** Azure role-based access control
- **B.** Resource locks
- **C.** Microsoft Entra Conditional Access
- **D.** Azure Policy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Azure Policy keeps resource state compliant with your rules without concern for who made the change or who has permission to make it, and it can deny the creation of noncompliant resources. Microsoft notes that when teams use Copilot recommendations or agent-like automation, Azure Policy still enforces standards such as security baseline controls regardless of how a change was proposed, so one rule covers both the Copilot suggestions and the scripts.

Azure role-based access control manages which users can perform actions at a scope; even a user with access is blocked by Azure Policy when the result is a noncompliant resource. Resource locks prevent existing resources from being deleted or changed and do not inspect the settings of new ones. Microsoft Entra Conditional Access applies if-then rules to sign-ins, such as requiring multifactor authentication, and does not evaluate resource configurations.

[Describe the purpose of Azure Policy](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/3-describe-purpose-azure-policy)
</details>

## Question #357

Your company runs Kubernetes clusters on premises and SQL Server instances in another public cloud. You need to govern and inventory them from Azure without moving them. Which service should you use?

- **A.** Azure Arc
- **B.** Azure Migrate
- **C.** Azure Kubernetes Service
- **D.** Azure VPN Gateway

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Azure Arc projects existing non-Azure resources into Azure Resource Manager, so you can manage Kubernetes clusters, SQL Server instances and servers outside Azure as if they ran in Azure. Operations teams can then apply consistent governance, policy and inventory tracking across the on-premises clusters and the other cloud from Azure, while the resources stay where they are.

Azure Migrate (now named Azure Catalyst) is a hub for assessing and migrating an on-premises datacenter to Azure, which moves workloads instead of managing them in place. Azure Kubernetes Service is a managed Kubernetes service for deploying and managing containerized applications; it provides managed clusters rather than bringing your existing clusters in other locations under Azure management. Azure VPN Gateway connects on-premises networks to an Azure virtual network through an encrypted tunnel, which gives connectivity but no resource management.

[Describe the purpose of Azure Arc](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/3-describe-purpose-of-azure-arc)
</details>

## Question #358

Your team builds a web app, a database and a storage account for each new customer project. Which two capabilities does Azure Resource Manager provide for these resources?

- **A.** Measuring app response times
- **B.** Deploying the resources as a group
- **C.** Estimating costs before deployment
- **D.** Defining dependencies between resources

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Azure Resource Manager is the service that deploys and manages resources in Azure. Deploying the resources as a group is one capability: you deploy, manage and monitor all the resources of a solution together instead of one by one. Defining dependencies between resources is the other, so that Resource Manager deploys them in the correct order.

Measuring app response times is a job for Application Insights, the Azure Monitor feature that tracks request rates, response times and failure rates of web applications. Estimating costs before deployment is done in the pricing calculator, which estimates the cost of resources and provisions nothing.

[Describe Azure Resource Manager and Azure ARM templates](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/4-describe-azure-resource-manager-azure-arm-templates)
</details>

## Question #359

Your company wants best-practice recommendations for its Azure resources and notices about Azure problems that affect the services it uses. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Azure Advisor analyzes resource configuration and usage data to recommend improvements to your Azure resources.
2. Azure Service Health shows outages, planned maintenance, and health advisories for the Azure services and regions you use.
3. Azure Service Health suggests ways to reduce the cost of your Azure virtual machines.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"Azure Advisor analyzes resource configuration and usage data to recommend improvements to your Azure resources." Yes: Advisor analyzes your resource configuration and usage telemetry and recommends solutions that improve the cost effectiveness, performance, reliability and security of your Azure resources. "Azure Service Health shows outages, planned maintenance, and health advisories for the Azure services and regions you use." Yes: Service Health focuses on the Azure services and regions you actually use and shows outages, planned maintenance and health advisories relevant to your environment.

"Azure Service Health suggests ways to reduce the cost of your Azure virtual machines." No: Service Health reports on the health of Azure services, not on spending. Cost recommendations come from Azure Advisor, whose cost category helps you optimize and reduce your overall Azure spending.

[Introduction to Azure Advisor](https://learn.microsoft.com/en-us/azure/advisor/advisor-overview)
</details>

## Question #360

Azure platform incidents have disrupted your web app several times in the past 90 days. You want to review past Azure event alerts to see whether they recur. Which service should you use?

- **A.** Azure Advisor
- **B.** Application Insights
- **C.** Azure Service Health
- **D.** Microsoft Defender for Cloud

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure Service Health keeps you informed about the health of Azure and of the services and regions you use, and it retains historical alerts so you can spot recurring trends. When an event affects one of your workloads, it also provides links to support so you can respond quickly.

Azure Advisor makes best-practice recommendations for reliability, security, performance, operational excellence and cost, and it is not a record of Azure platform events. Application Insights monitors the performance and usage of your own web application, such as response times and failure rates, which shows the symptoms in the app but not the Azure incidents behind them. Microsoft Defender for Cloud raises security alerts when it detects threats to your resources, which are not Azure service incidents.

[Describe Azure Service Health](https://learn.microsoft.com/en-us/training/modules/describe-monitoring-tools-azure/3-describe-azure-service-health)
</details>

## Question #361

Match each monitoring requirement to the Azure Monitor alert type that fits it best. Each value may be used once, more than once, or not at all.

1. Email the team when a storage account's latency metric stays above 200 milliseconds
2. Every 15 minutes, alert if a Log Analytics query finds more than 20 failed sign-ins across several servers
3. Notify you when Microsoft announces planned maintenance in a region you use
4. Trigger when a virtual machine's Percentage CPU metric stays above 90 percent for 5 minutes

- **A.** Metric alert
- **B.** Log search alert
- **C.** Activity log alert

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-C, 4-A

Metric alerts evaluate resource metrics at regular intervals, so they fit "Email the team when a storage account's latency metric stays above 200 milliseconds" and "Trigger when a virtual machine's Percentage CPU metric stays above 90 percent for 5 minutes". Log search alerts run a Log Analytics query against resource logs at a set frequency, and a log alert can watch for an error pattern across several resources, so they fit "Every 15 minutes, alert if a Log Analytics query finds more than 20 failed sign-ins across several servers". Activity log alerts fire on new activity log events, and Service Health alerts are activity log alerts, so they fit "Notify you when Microsoft announces planned maintenance in a region you use".

The common mistake is to mix up the two data sources. A value that a resource reports as a metric, such as storage latency or virtual machine CPU, is watched by a metric alert, while a query over the logs of several servers needs a log search alert.

[Overview of Azure Monitor alerts](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)
</details>

## Question #362

Your team is estimating the monthly bill for a standard storage account that will hold block blob data. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Write operations, such as blob uploads, are billed in addition to the data the account stores.
2. Data transferred into Azure datacenters is billed at the same rates as data transferred out.
3. Data sent out of the storage account's Azure region can add a data transfer charge.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Write operations, such as blob uploads, are billed in addition to the data the account stores." Yes: Blob Storage is billed on several meters, including data storage per GB and operations per transaction, so you estimate the cost of an upload by multiplying the write operations it needs by the price of one. "Data sent out of the storage account's Azure region can add a data transfer charge." Yes: data that leaves the Azure region can incur either a data transfer or a network bandwidth charge.

"Data transferred into Azure datacenters is billed at the same rates as data transferred out." No: some inbound data transfers into Azure datacenters are free, while outbound data transfer pricing is based on billing zones.

[Plan and manage costs for Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-plan-manage-costs)
</details>

## Question #363

Your startup uses a pay-as-you-go subscription. What must it add before it can use Microsoft Cost Management?

- **A.** A Microsoft Customer Agreement
- **B.** Nothing extra is required
- **C.** A paid support plan
- **D.** An Azure reservation

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Nothing extra is required: Cost Management is available to anyone with access to a billing account, subscription, resource group, or management group, and the supported Azure offers it lists include pay-as-you-go subscriptions. The startup can analyze its costs and set budgets with the subscription it already has.

A Microsoft Customer Agreement is one supported way to buy Azure, but pay-as-you-go is supported on its own, so changing agreements isn't a prerequisite. A paid support plan buys technical help, and support costs aren't even included in Cost Management data. An Azure reservation is a one-year or three-year commitment that gives a billing discount; it lowers prices but doesn't unlock any cost tool.

[Understand Cost Management data - Microsoft Cost Management](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/understand-cost-mgt-data)
</details>

## Question #364

Match each task to the Azure tool that performs it. Each value may be used once, more than once, or not at all.

1. Get an email when a subscription's spending reaches a limit you set
2. Estimate the monthly cost of an app before you deploy anything
3. See which resource groups drove last month's Azure spending
4. Find out whether an Azure outage affects the regions you use

- **A.** Microsoft Cost Management
- **B.** Azure pricing calculator
- **C.** Azure Service Health
- **D.** Azure Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A, 4-C

Microsoft Cost Management fits "Get an email when a subscription's spending reaches a limit you set" and "See which resource groups drove last month's Azure spending": its budget alerts email the recipients you list, and cost analysis shows costs by subscription, resource group, or service. The Azure pricing calculator fits "Estimate the monthly cost of an app before you deploy anything", since it estimates costs and provisions nothing. Azure Service Health fits "Find out whether an Azure outage affects the regions you use", because it shows outages for the services and regions you actually use.

Azure Advisor fits no row: it recommends improvements but sets no budgets, prices no plans, and reports no outages. A common mistake is to pick the pricing calculator for last month's spending; it estimates planned costs, while cost analysis reports actual ones.

[Describe the Microsoft Cost Management tool](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/6-describe-azure-tool)
</details>

## Question #365

Your team must add a CostCenter tag to Azure resources. Which two tools can do this? Each correct answer presents a complete solution.

- **A.** Azure Advisor
- **B.** Azure CLI
- **C.** Azure pricing calculator
- **D.** Azure Resource Manager templates
- **E.** Azure Service Health

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

You can add, modify, or delete resource tags through the Azure portal, PowerShell, the Azure CLI, Azure Resource Manager templates, or the REST API. The Azure CLI can tag resources with a command, and an Azure Resource Manager template can apply tags to the resources it deploys, so either tool adds the CostCenter tag.

Azure Advisor analyzes resource configuration and usage and recommends improvements; it doesn't edit tags. The Azure pricing calculator only estimates costs, and nothing you add to it is provisioned, so it can't change real resources. Azure Service Health shows outages, planned maintenance, and health advisories for the services and regions you use, with no way to write tags.

[Describe the purpose of tags](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/7-describe-purpose-of-tags)
</details>

## Question #366

Which service can be assigned at a management group to check resources in all its subscriptions against company rules?

- **A.** Azure Policy
- **B.** Azure role-based access control
- **C.** Resource locks
- **D.** Azure Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Azure Policy evaluates resources by comparing their properties to business rules called policy definitions. A definition or initiative can be assigned to a management group, and the assignment applies to all resources within that scope, so resources in the subscriptions under the group are evaluated and the compliance dashboard shows their overall state.

Azure role-based access control manages who has access to Azure resources and what they can do; it doesn't check whether resources follow company rules. Resource locks protect a subscription, resource group, or resource from accidental deletion or modification, with no compliance evaluation. Azure Advisor recommends best practices for cost, performance, reliability, and security, but it doesn't evaluate resources against rules you define.

[Overview of Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
</details>

## Question #367

A pipeline modifies existing resources in place in a production resource group nightly. What prevents accidental deletions without blocking those updates?

- **A.** A read-only lock
- **B.** A delete lock
- **C.** A Reader role assignment

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A delete lock, called CanNotDelete on the command line, lets authorized users read and modify a resource but not delete it, and the lock overrides user permissions. Applied to the resource group, the lock is inherited by every resource in the group, including resources added later, so in-place changes to the existing resources keep working. One side effect to know: a cannot-delete lock on a resource group stops Resource Manager from automatically deleting old deployments from the history, and deployments fail once the history reaches 800.

A read-only lock also blocks deletion, but it stops updates to the resources too, so the pipeline's changes would fail. A Reader role assignment would likewise let the pipeline only view the resources, and users who hold higher roles could still delete them, because a role assignment doesn't override other users' permissions the way a lock does.

[Lock your Azure resources to protect your infrastructure](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
</details>

## Question #368

Select the answer that correctly completes the sentence. Azure CLI commands can run in a browser, already signed in and with no local installation, through ____.

- **A.** Azure Cloud Shell
- **B.** Azure Storage Explorer
- **C.** Azure Resource Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Azure Cloud Shell is a browser-based shell experience with no local installation or configuration required. It is authenticated to your Azure credentials, so it knows who you are and what permissions you have, and it supports both the Azure CLI and Azure PowerShell.

Azure Storage Explorer is a standalone app that you install on Windows, macOS, or Linux to work with Azure Storage data, so it fails the no-installation need and isn't a command shell. Azure Resource Manager is the deployment and management service that receives requests from Azure tools; it processes the commands you send, but it gives you no shell to type them in.

[Describe tools for interacting with Azure](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/2-describe-interacting-azure)
</details>

## Question #369

Your team deploys environments with Azure CLI scripts and wants declarative, repeatable deployments next. What should the team adopt?

- **A.** Azure PowerShell scripts
- **B.** Bicep files
- **C.** Azure Cloud Shell
- **D.** Azure Policy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Infrastructure as code can start with Azure CLI or Azure PowerShell and grow into repeatable environment deployments with Azure Resource Manager templates and Bicep. Bicep is a declarative language for deploying Azure resources through Azure Resource Manager, and Bicep files are idempotent, so deploying the same file again gives consistent results.

Azure PowerShell scripts would keep the team on imperative code, the same step-by-step approach as their CLI scripts with a different command syntax. Azure Cloud Shell is a browser-based place to run CLI or PowerShell commands, so the scripts would stay imperative. Azure Policy evaluates resources against business rules for compliance; it isn't a way to describe and deploy an environment.

[Describe Azure Resource Manager and Azure ARM templates](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/4-describe-azure-resource-manager-azure-arm-templates)
</details>

## Question #370

Your operations team is reviewing backup protection for its Azure virtual machines. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Azure Advisor can recommend enabling Azure Backup for SQL Server databases running on your virtual machines.
2. Azure Advisor lists the virtual machines that Azure Backup already protects, as a backup inventory.
3. Azure Advisor applies its recommendations to your virtual machines automatically, with no action from you.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"Azure Advisor can recommend enabling Azure Backup for SQL Server databases running on your virtual machines." Yes: one of Advisor's reliability recommendations is to enable Azure Backup for SQL databases on your virtual machines, for benefits such as point-in-time restore.

"Azure Advisor lists the virtual machines that Azure Backup already protects, as a backup inventory." No: Advisor analyzes resource configuration and usage telemetry and recommends improvements; it doesn't keep a list of protected items. Resiliency in Azure (formerly Azure Business Continuity Center) is where you see which resources are protected. "Azure Advisor applies its recommendations to your virtual machines automatically, with no action from you." No: you select a recommendation's recommended action to implement it, and Advisor can take up to a day to recognize the change.

[Reliability recommendations](https://learn.microsoft.com/en-us/azure/advisor/advisor-reference-reliability-recommendations)
</details>

## Question #371

You need VM, firewall and sign-in records in one store for correlated queries. What should you set up?

- **A.** Azure Monitor alerts
- **B.** A Log Analytics workspace
- **C.** Azure Service Health
- **D.** Azure Resource Health

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A Log Analytics workspace is a data store into which you can collect any type of log data from all of your Azure and non-Azure resources and applications. With the logs in one workspace, the Log Analytics tool runs log queries across all of its records, so events from different sources can be filtered and correlated together.

Azure Monitor alerts notify you when a condition you defined is met; they act on collected data but don't store it. Azure Service Health shows outages, planned maintenance, and health advisories for the Azure services and regions you use. Azure Resource Health reports whether one specific resource, such as a virtual machine, is running normally; neither health view collects your own logs.

[Log Analytics workspace overview](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-workspace-overview)
</details>

## Question #372

You add Application Insights to a web app that runs on premises. Which two kinds of data can it collect? Each correct answer presents a complete solution.

- **A.** Server CPU and memory use
- **B.** Subscription activity log events
- **C.** Request response times
- **D.** Region outage advisories

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Application Insights is an Azure Monitor feature that monitors the performance and usage of web applications, whether they run in Azure, on premises, or in another cloud. It can monitor request rates, response times, and failure rates, and server performance counters such as CPU, memory, and network usage, so it collects both server CPU and memory use and request response times.

Subscription activity log events come from the Azure Monitor activity log, which records management operations on your Azure resources, such as creating a virtual machine; Application Insights doesn't collect them from an app. Region outage advisories come from Azure Service Health, which shows outages, planned maintenance, and health advisories for the Azure services and regions you use.

[Describe Azure Monitor](https://learn.microsoft.com/en-us/training/modules/describe-monitoring-tools-azure/4-describe-azure-monitor)
</details>

## Question #373

You plan to explore Azure by signing up for an Azure free account. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. An Azure free account gives you limited free access to popular Azure products for 12 months.
2. Free service quantities that you leave unused in one month roll over to the next month.
3. An Azure free account also includes a set of services that are always free.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"An Azure free account gives you limited free access to popular Azure products for 12 months." Yes: the free account includes limited free access to popular Azure products for 12 months, along with a credit to use for the first 30 days. "An Azure free account also includes a set of services that are always free." Yes: it also gives access to services that are always free, so it covers far more than a few compute and storage products.

"Free service quantities that you leave unused in one month roll over to the next month." No: you get a limited quantity of free services each month, and the free quantity expires at the end of the month. For example, if you use 2 GB of a 5 GB monthly File storage allowance, the remaining 3 GB doesn't roll over.

[Get started with Azure accounts](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/3-get-started-azure-accounts)
</details>

## Question #374

You need an email when spending in one resource group nears a planned monthly amount. What should you create?

- **A.** A pricing calculator estimate
- **B.** A Cost Management budget
- **C.** An Azure Policy assignment
- **D.** A Service Health alert

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A budget in Cost Management sets a spending amount for a subscription, a resource group, or a service type. When you set a budget you also set a budget alert; when spending reaches that level, the alert shows up in cost alerts and, if configured, an email notification goes out.

A pricing calculator estimate gives an estimated cost for setting up resources, and nothing is set up or tracked, so it can't follow actual spending. An Azure Policy assignment controls or audits how resources are configured, and it has no spending amount to compare against. A Service Health alert notifies you about Azure service issues, such as outages and planned maintenance, that might affect your resources.

[Describe the Microsoft Cost Management tool](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/6-describe-azure-tool)
</details>

## Question #375

Match each description to the type of Azure alert that it describes. Each value may be used once, more than once, or not at all.

1. Generated automatically when 90 percent of an Enterprise Agreement's Azure Prepayment balance is used
2. Available only to Enterprise Agreement customers, sent when a business unit reaches a fixed share of its allotted spend
3. Sent when spending on a resource group reaches a threshold that you define
4. Emailed to account owners when an Enterprise Agreement's Azure Prepayment is fully used

- **A.** Budget alerts
- **B.** Credit alerts
- **C.** Department spending quota alerts
- **D.** Service Health alerts

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-C, 3-A, 4-B

Credit alerts fit "Generated automatically when 90 percent of an Enterprise Agreement's Azure Prepayment balance is used" and "Emailed to account owners when an Enterprise Agreement's Azure Prepayment is fully used": they are generated at 90 percent and at 100 percent of the credit balance and emailed to the account owners. Department spending quota alerts fit "Available only to Enterprise Agreement customers, sent when a business unit reaches a fixed share of its allotted spend": they are specific to Enterprise Agreement customers and fire when department spending reaches a fixed threshold of its quota. Budget alerts fit "Sent when spending on a resource group reaches a threshold that you define", because a budget can cover a resource group.

Service Health alerts fit none of the descriptions: they report Azure service issues, not spending. A common mistake is to treat credit alerts as alerts you configure; Azure generates them automatically at fixed points, while budget alert thresholds are the ones you set.

[Describe the Microsoft Cost Management tool](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/6-describe-azure-tool)
</details>

## Question #376

Your company wants an Owner tag on its Azure resources. Which two actions can Azure Policy take to enforce this?

- **A.** Delete resources missing the tag
- **B.** Require the tag on new resources
- **C.** Create one invoice per tag value
- **D.** Reapply the tag after removal

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Azure Policy can enforce tagging rules and conventions. It can require that certain tags be added to new resources as they're provisioned, and you can define rules that reapply tags that have been removed, so the Owner tag stays in place over time.

"Delete resources missing the tag" isn't how Azure Policy enforces a tagging rule: Azure Policy highlights resources that aren't compliant and can prevent noncompliant resources from being created, but it doesn't delete an existing resource because it lacks a tag. "Create one invoice per tag value" isn't possible either; tags let you group resources to report on costs and allocate internal cost centers, and an invoice is not produced per tag value.

[Describe the purpose of tags](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/7-describe-purpose-of-tags)
</details>

## Question #377

Your resource group has an enforced Not allowed resource types policy assignment with the Deny effect that lists only virtual machines. You deploy a VM and, separately, a storage account there. What happens?

- **A.** Both deploy; the VM is marked noncompliant
- **B.** The VM is blocked; the storage account deploys
- **C.** The VM deploys, then Azure Policy deletes it
- **D.** Both deployments are blocked

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

This assignment of the built-in Not allowed resource types definition uses the Deny effect, which prevents the listed resource types from being deployed. When a request creates a matched resource, deny stops it before it reaches the resource provider and returns 403 (Forbidden), so the VM deployment fails. The storage account isn't on the list, so its separate deployment succeeds, which makes "The VM is blocked; the storage account deploys" right.

"Both deploy; the VM is marked noncompliant" describes the audit effect, which creates a warning event in the activity log but doesn't stop the request. "The VM deploys, then Azure Policy deletes it" is wrong because deny stops the request before the VM is created, and existing resources that match a deny definition are only marked as non-compliant. "Both deployments are blocked" is wrong because deny acts on resources that match the rule, and a storage account doesn't match a rule that lists virtual machines.

[Overview of Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
</details>

## Question #378

A user with the Owner role tries to delete a resource group that has a Delete lock. What happens?

- **A.** The deletion succeeds for Owners
- **B.** The resources are deleted, the group stays
- **C.** The deletion is blocked
- **D.** The lock is removed automatically

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A Delete lock lets authorized users read and modify the resource group but not delete it, and a lock applies its restriction across all users and roles, overriding any user permissions. Even the owner of a resource must remove the lock before performing the blocked activity, so the deletion is blocked.

"The deletion succeeds for Owners" is wrong because resource locks apply regardless of Azure RBAC permissions. "The resources are deleted, the group stays" is wrong because a partial deletion isn't possible; a lock blocks the whole delete operation. "The lock is removed automatically" is wrong because removing the lock is a separate first step that someone with the right permissions has to take before the delete can run.

[Lock your Azure resources to protect your infrastructure](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
</details>

## Question #379

Select the answer that correctly completes the sentence. To make test environment setup and teardown repeatable, you can script commands called cmdlets in ____.

- **A.** the Azure CLI
- **B.** Azure PowerShell
- **C.** the Azure portal
- **D.** ARM templates

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure PowerShell is the collection of official Microsoft PowerShell modules for managing Azure resources, and it gives you commands called cmdlets, which call the Azure REST API to perform management tasks. Cmdlets can be combined for the routine setup, teardown, and maintenance of resources, and capturing them in a script makes the process repeatable and automatable.

The Azure CLI is functionally equivalent and also scriptable, but it uses az commands, which run in shells such as Bash and PowerShell, instead of PowerShell cmdlets. The Azure portal is a web-based console with a graphical user interface, an alternative to command-line tools. ARM templates describe the desired resources in declarative JSON instead of step-by-step commands.

[Describe tools for interacting with Azure](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/2-describe-interacting-azure)
</details>

## Question #380

You manage resources with the Azure portal, Azure CLI, and Azure PowerShell. Why do they give consistent results?

- **A.** They share one command syntax
- **B.** Requests go through Azure Resource Manager
- **C.** They all run in Cloud Shell

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

When a request comes from any of the Azure tools, APIs, or SDKs, Azure Resource Manager receives it, authenticates and authorizes it, and sends it to the Azure service that takes the action. Because all of these management requests are handled through the same API, you see consistent results and capabilities in all the tools.

"They share one command syntax" is wrong: syntax is the primary difference between Azure PowerShell and the Azure CLI, which uses az commands, and the portal is a graphical console. "They all run in Cloud Shell" is wrong: Cloud Shell is a browser-based shell for Azure PowerShell and the Azure CLI, both of which you can also install on Windows, Linux, and Mac, while the portal is its own web console.

[Describe Azure Resource Manager and Azure ARM templates](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/4-describe-azure-resource-manager-azure-arm-templates)
</details>

## Question #381

Your company runs workloads in two Azure regions and wants to follow platform issues. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Service Health shows outages and planned maintenance for the Azure services and regions that you use.
2. The Azure Status page reports the health of a specific virtual machine that you run.
3. The Azure Status page shows the health of all Azure services across all Azure regions.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Service Health shows outages and planned maintenance for the Azure services and regions that you use." Yes: Service Health offers a personalized view of the health of the Azure services and regions you use, with communications about outages, planned maintenance, and health advisories. "The Azure Status page shows the health of all Azure services across all Azure regions." Yes: the status page is a global view of the health of all Azure services across all Azure regions.

"The Azure Status page reports the health of a specific virtual machine that you run." No: the status page covers incidents with widespread effect. The health of an individual resource, such as a specific virtual machine instance, comes from Resource Health.

[What is Azure Service Health?](https://learn.microsoft.com/en-us/azure/service-health/overview)
</details>

## Question #382

Which Azure tool tracks the response times and failure rates of a live website?

- **A.** Azure Resource Health
- **B.** Application Insights
- **C.** Azure Service Health
- **D.** Azure Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Application Insights is an Azure Monitor feature that monitors the performance and usage of web applications, whether they run in Azure, on-premises, or in another cloud. It tracks request rates, response times, and failure rates, and its availability tests confirm that the app keeps responding.

Azure Resource Health reports whether an individual resource, such as a specific virtual machine, is running normally. It does not track the website's requests. Azure Service Health keeps you informed about outages and planned maintenance for the Azure services and regions you use. Azure Advisor makes recommendations to improve reliability, security, performance, and cost efficiency, but doesn't track live request metrics.

[Describe Azure Monitor](https://learn.microsoft.com/en-us/training/modules/describe-monitoring-tools-azure/4-describe-azure-monitor)
</details>

## Question #383

Which two statements about Application Insights are true?

- **A.** Supported apps can use its agent without code changes
- **B.** Requires apps hosted in Azure
- **C.** Availability tests send synthetic requests
- **D.** Availability tests need app code changes

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

You can set up Application Insights by adding an SDK to your application code or by enabling the Application Insights agent without code changes. You can also set up availability tests that send synthetic requests to your application, so you know it's responding even during low-traffic periods.

"Requires apps hosted in Azure" is false: Application Insights monitors web applications whether they run in Azure, on-premises, or in another cloud. "Availability tests need app code changes" is false: availability tests don't require any modifications to the website or application you're testing, and they work for any HTTP or HTTPS endpoint reachable from the public internet.

[Describe Azure Monitor](https://learn.microsoft.com/en-us/training/modules/describe-monitoring-tools-azure/4-describe-azure-monitor)
</details>

## Question #384

You create a monthly budget for a subscription with a threshold at 80 percent and set up no automation. What happens when costs reach the threshold?

- **A.** Its resources shut down
- **B.** A cost alert is generated
- **C.** New deployments are blocked
- **D.** Spending stops at the budget amount

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

When you set a budget you also set a budget alert level, and when spending hits that level the budget triggers a budget alert that shows up in the cost alerts area, with an email to the budget's alert recipients if configured. On its own, a budget tracks spending against a limit and reports it; acting on resources needs something more.

Its resources shut down describes what happens when you also configure the budget to trigger automation that suspends or modifies resources, which was not set up here. New deployments are blocked is not something a budget does; it raises a notification and leaves deployments alone. Spending stops at the budget amount is wrong because the alert is a notification, so charges keep accruing unless automation or a person acts on the resources.

[Describe the Microsoft Cost Management tool](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/6-describe-azure-tool)
</details>

## Question #385

You add the tag Environment = Test to a subscription that holds two resource groups of virtual machines. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. The virtual machines in both resource groups receive the Environment tag automatically.
2. An Azure Policy assignment can apply the subscription's tag to the virtual machines inside it.
3. You can also apply the Environment tag to the management group that contains the subscription.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-B

"An Azure Policy assignment can apply the subscription's tag to the virtual machines inside it." Yes: to apply tags from a subscription or resource group to the resources in it, Microsoft points you to policy definitions for tag compliance, and Azure Policy can enforce tagging rules and reapply tags that have been removed; for virtual machines that already exist, the policy needs a remediation step before they receive the tag.

"The virtual machines in both resource groups receive the Environment tag automatically." No: resources don't inherit the tags you apply to a resource group or a subscription, so a tag set at one level does not show up automatically at another. "You can also apply the Environment tag to the management group that contains the subscription." No: you can apply tags to resources, resource groups and subscriptions, but not to management groups.

[Use tags to organize your Azure resources and management hierarchy](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)
</details>

## Question #386

Match each tagging goal to the tag purpose that Microsoft lists for it. Each value may be used once, more than once, or not at all.

1. Allocate spending to internal cost centers
2. Label data as public or confidential
3. Group resources by how critical their uptime is
4. Mark resources that fall under ISO 27001 requirements

- **A.** Resource management
- **B.** Cost management and optimization
- **C.** Operations management
- **D.** Security
- **E.** Governance and regulatory compliance

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-D, 3-C, 4-E

"Allocate spending to internal cost centers" goes to Cost management and optimization, because tags let you group resources to report on costs and allocate internal cost centers. "Label data as public or confidential" goes to Security, which uses tags to classify data by its security level. "Group resources by how critical their uptime is" goes to Operations management, where tags group resources by how critical their availability is, which helps you formulate service-level agreements. "Mark resources that fall under ISO 27001 requirements" goes to Governance and regulatory compliance, which identifies resources that align with requirements such as ISO 27001.

Resource management is not used: it covers locating and acting on resources tied to specific workloads, environments, teams and owners. A common mistake is to file cost and uptime goals under resource management, but Microsoft lists cost reporting and operational criticality as purposes of their own.

[Describe the purpose of tags](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/7-describe-purpose-of-tags)
</details>

## Question #387

Which two capabilities does Microsoft Purview provide to give you a unified view of your data estate? Each correct answer presents a complete solution.

- **A.** Backing up data to a vault
- **B.** Automated data discovery
- **C.** Copying data to a second region
- **D.** Sensitive data classification

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Microsoft Purview is a family of data security, data governance and data compliance solutions that brings insights about data held on-premises, in several clouds and in SaaS apps into a single, unified view. It keeps you up to date on your data landscape through automated data discovery and sensitive data classification, along with end-to-end data lineage.

Backing up data to a vault is the job of Azure Backup, which stores backups in a Recovery Services vault with built-in management of recovery points; it protects copies of data rather than mapping it. Copying data to a second region is a storage redundancy option, where a storage account copies its data to a secondary region hundreds of miles away for durability; it does not discover or classify data.

[Describe the purpose of Microsoft Purview](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/2-describe-purpose-microsoft-purview)
</details>

## Question #388

Your compliance team must restrict new regional resources in your subscriptions to Canadian Azure regions. Which service should you use?

- **A.** Azure role-based access control
- **B.** Microsoft Entra Conditional Access
- **C.** Azure Policy
- **D.** Azure Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure Policy enforces organizational standards by comparing resource properties to business rules. You can use it to ensure your team deploys Azure resources only to allowed regions, such as a built-in Allowed locations definition with a Deny effect for new regional resources outside Canadian regions, and you can assign the definition to any scope Azure supports, such as your subscriptions.

Azure role-based access control manages which actions users can take at different scopes, not where a resource may be created; even a user with access is blocked by Azure Policy when the result is a noncompliant resource. Microsoft Entra Conditional Access allows or denies sign-in access based on signals such as where the user is, not where resources are deployed. Azure Advisor evaluates your resources and makes recommendations, but it does not block deployments.

[Overview of Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
</details>

## Question #389

You hold the Owner role on a storage account that has a ReadOnly lock applied directly to it. Which action will allow you to change the account's configuration?

- **A.** Assign yourself the Contributor role
- **B.** Remove the lock
- **C.** Nothing beyond holding the Owner role
- **D.** Create an Azure Policy exemption

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A ReadOnly lock lets authorized users read a resource but blocks management-plane updates and deletion, which is similar to restricting every authorized user to the permissions of the Reader role. Resource locks apply regardless of Azure RBAC permissions, so holding the Owner role alone does not permit the change; removing the lock does. (Changing the lock to a Delete lock would also allow updates while keeping deletion protection.)

Assign yourself the Contributor role does not help, because resource locks apply regardless of RBAC permissions. Nothing beyond holding the Owner role is wrong because the Owner role does not override a lock. Create an Azure Policy exemption exempts resources from policy evaluation, which has no effect on a resource lock.

[Describe the purpose of resource locks](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/4-describe-purpose-resource-locks)
</details>

## Question #390

Select the answer that correctly completes the sentence. To govern and monitor Kubernetes clusters in your datacenter and in another cloud from Azure, you should use ____.

- **A.** Azure Kubernetes Service
- **B.** Azure Migrate
- **C.** Azure Arc
- **D.** Azure VMware Solution

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Azure Arc works with Azure Resource Manager to extend Azure compliance and monitoring to hybrid and multicloud configurations. It projects existing non-Azure resources into Azure Resource Manager, so you can manage multicloud and hybrid virtual machines, Kubernetes clusters and databases as if they were running in Azure, from one consistent management platform.

Azure Kubernetes Service is a managed Kubernetes service that creates clusters in Azure, where Azure manages the control plane, rather than extending management to clusters that already run elsewhere. Azure Migrate (now named Azure Catalyst) is a hub for assessing and migrating an on-premises datacenter to Azure, so it moves workloads instead of governing them where they run. Azure VMware Solution provides private clouds with VMware vSphere clusters built on dedicated Azure infrastructure, which runs VMware workloads inside Azure.

[Describe the purpose of Azure Arc](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/3-describe-purpose-of-azure-arc)
</details>

## Question #391

An ARM template defines a virtual network and two virtual machines that depend on it. How are they deployed?

- **A.** One by one, in listed order
- **B.** All at once, ignoring dependencies
- **C.** By dependency, in parallel where possible
- **D.** Through your step-by-step commands

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An ARM template describes the desired resources in declarative JSON. Azure validates the template before deployment, then Azure Resource Manager orchestrates resource creation in the right order and in parallel when possible, so the virtual network comes first and the two virtual machines that depend on it can then deploy at the same time.

One by one, in listed order is wrong because Resource Manager orders resources by the dependencies you define and deploys independent resources in parallel. All at once, ignoring dependencies is wrong because defined dependencies make sure resources are deployed in the correct order. Through your step-by-step commands describes a script; a template's declarative syntax defines what to deploy instead of step-by-step deployment commands.

[Describe Azure Resource Manager and Azure ARM templates](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/4-describe-azure-resource-manager-azure-arm-templates)
</details>

## Question #392

Your company runs its order system on Azure virtual machines in one region. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Azure Service Health can notify you about planned maintenance in the Azure regions you use.
2. Azure Service Health prevents an Azure service outage from affecting your virtual machines.
3. Azure Resource Health shows the health of one specific virtual machine instance.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"Azure Service Health can notify you about planned maintenance in the Azure regions you use." Yes: Service Health gives a personalized view of the Azure services and regions you use, with communications about outages, planned maintenance and health advisories, and Service Health alerts send notifications through your preferred channels. "Azure Resource Health shows the health of one specific virtual machine instance." Yes: Resource Health provides information about the health of individual cloud resources, such as a specific virtual machine instance.

"Azure Service Health prevents an Azure service outage from affecting your virtual machines." No: Azure Service Health informs you; it provides timely information about service health and potential issues so that you can take proactive steps to mitigate the effect, but it does not stop an outage from happening.

[What is Azure Service Health?](https://learn.microsoft.com/en-us/azure/service-health/overview)
</details>

## Question #393

An action group already sends email. You need an email whenever someone successfully deletes a resource in your production resource group. What should you create?

- **A.** A Service Health alert
- **B.** An activity log alert rule
- **C.** A metric alert rule
- **D.** An Azure Advisor recommendation

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Activity logs audit the actions that occur on resources, and an activity log alert rule fires when a specific event happens to a resource, such as a restart, a shutdown, or the creation or deletion of a resource, including an operation on resources in a specific resource group. When the alert fires, it starts the associated action group, and an action group can send a notification such as an email; the rule needs a condition for the delete operation.

A Service Health alert tells you about issues with the Azure services you use, such as outages and planned maintenance, not about an administrator's actions on your resources. A metric alert rule watches precomputed metric data such as performance counters, not individual management operations. An Azure Advisor recommendation suggests improvements to reliability, security, performance and cost, and does not report individual operations.

[Types of Azure Monitor alerts](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-types)
</details>

## Question #394

Your team detaches a Standard public IPv4 address, created from Azure's address pool, from a VM to reuse it later. How is it charged while unattached?

- **A.** It's free while unattached
- **B.** It's billed until deleted
- **C.** It's free for 30 days
- **D.** It's billed for traffic only

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A Standard public IPv4 address uses static allocation, and Azure charges for a static public IP address irrespective of the resource it's associated with. Its billing clock stops when you delete the IP address resource, so "It's billed until deleted" is right, and deleting addresses you no longer need is how you cut that cost.

"It's free while unattached" is wrong because the charge doesn't depend on an associated resource. "It's free for 30 days" is wrong because detaching the address does not start a free period; once billing has started, the clock stops only when you delete the IP address resource. "It's billed for traffic only" is wrong because public IPv4 addresses carry a charge for the address itself, whether or not traffic flows.

[Pricing - Virtual Machine IP Address Options](https://azure.microsoft.com/en-us/pricing/details/ip-addresses/)
</details>

## Question #395

Your production and test workloads share the same resource groups. You need Cost Management to report spending for each workload. What should you use?

- **A.** Azure Advisor
- **B.** Resource tags
- **C.** Azure RBAC roles
- **D.** Microsoft Entra groups

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Tags are metadata elements that you apply to your Azure resources, and Microsoft recommends using them to group your billing data. A tag that marks each resource as production or test lets Cost Management group costs by workload even though both workloads share resource groups, because tags appear in the Tags column of the usage data.

Azure Advisor gives personalized best practice recommendations, such as ways to cut cost, but it doesn't split spending by workload. Azure RBAC roles are sets of access permissions, so they control who can do what rather than how costs are reported. Microsoft Entra groups manage users who need the same access to resources; they group people, not the resources whose costs you report.

[Use tags to organize your Azure resources and management hierarchy](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)
</details>

## Question #396

Your company is choosing Microsoft Purview solutions to protect sensitive data. Match each requirement to the solution that meets it. Each value may be used once, more than once, or not at all.

1. Label and protect confidential files wherever they travel
2. Block sensitive information from being shared through apps
3. Prevent sensitive files from leaving through devices
4. Detect risky activity by people inside the organization

- **A.** Information Protection
- **B.** Data Loss Prevention
- **C.** Insider Risk Management
- **D.** Compliance Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B, 4-C

"Label and protect confidential files wherever they travel" goes to Information Protection, whose sensitivity labels protect data as it travels inside and outside your organization. "Block sensitive information from being shared through apps" and "Prevent sensitive files from leaving through devices" both go to Data Loss Prevention, one of the data security solutions that help you protect sensitive data across clouds, apps, and devices. "Detect risky activity by people inside the organization" goes to Insider Risk Management, which identifies potential malicious or inadvertent insider risks.

Compliance Manager is not used: it is a Purview compliance solution that helps you assess and manage compliance with regulations, so it does not protect data or detect insider risk. A common mistake is to send the devices requirement to Insider Risk Management, which detects risky activity, while preventing the copy itself is what Data Loss Prevention does.

[Describe the purpose of Microsoft Purview](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/2-describe-purpose-microsoft-purview)
</details>

## Question #397

Your development and QA teams deploy into the same Azure subscription. What can you achieve by assigning an Azure Policy definition that uses the Deny effect?

- **A.** Send each team its own invoice
- **B.** Limit deployments to set regions
- **C.** Grant each team Reader access
- **D.** Forecast each team's spending

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure Policy helps enforce organizational standards by checking resources against rules. The built-in Allowed Locations definition restricts the available locations for new resources, so assigning it lets you "Limit deployments to set regions" for both teams.

"Send each team its own invoice" is a billing matter: invoices follow your billing setup, such as one per billing profile under a Microsoft Customer Agreement, and a policy doesn't split one subscription's bill. "Grant each team Reader access" is a job for Azure role-based access control, which manages user actions at different scopes. "Forecast each team's spending" belongs to Microsoft Cost Management, whose cost analysis estimates monthly, quarterly, or yearly cost trends against a budget.

[Overview of Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
</details>

## Question #398

Your team wants to add a delete lock to a resource group from a deployment pipeline. Which two tools can you use? Each correct answer presents a complete solution.

- **A.** Azure CLI
- **B.** Azure Advisor
- **C.** An ARM template
- **D.** Azure Service Health

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

You can manage resource locks from the Azure portal, PowerShell, the Azure CLI or an Azure Resource Manager template, so a pipeline can add the lock with an Azure CLI command or declare it in an ARM template that it deploys; either one alone does the job. A Delete lock lets authorized users read and modify resources but blocks deletion, and the lock is inherited by the resources in the resource group.

Azure Advisor analyzes resource configuration and usage and recommends improvements, but it doesn't create locks. Azure Service Health shows outages, planned maintenance and health advisories for the Azure services and regions you use; it reports on Azure's health and doesn't change your resources.

[Describe the purpose of resource locks](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/4-describe-purpose-resource-locks)
</details>

## Question #399

A new administrator wants a web-based console for monitoring deployments, with custom dashboards of key resources. Which tool should they use?

- **A.** Azure Arc
- **B.** Azure Cloud Shell
- **C.** Azure portal
- **D.** Azure PowerShell

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The Azure portal is a web-based, unified console that provides an alternative to command-line tools. In the portal you can build, manage, and monitor everything from simple web apps to complex cloud deployments, and create custom dashboards for an organized view of resources.

Azure Arc works with Azure Resource Manager to extend Azure compliance and monitoring to hybrid and multicloud configurations; it brings resources outside Azure under Azure management but isn't a console with dashboards. Azure Cloud Shell is a browser-based shell where you manage resources by running commands, so it offers no dashboards. Azure PowerShell runs cmdlets that call the Azure REST API, which suits scripts rather than a dashboard.

[Describe tools for interacting with Azure](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/2-describe-interacting-azure)
</details>

## Question #400

Select the answer that correctly completes the sentence. Creating test and production environments from the same Bicep files, instead of by manual setup, is an example of ____.

- **A.** platform as a service
- **B.** infrastructure as code
- **C.** a hybrid cloud model
- **D.** the consumption-based model

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Infrastructure as code means managing infrastructure through code and templates instead of manual configuration. Creating both environments from the same Bicep files is an example: Bicep is a declarative language for deploying Azure resources through Azure Resource Manager, and its files are idempotent, which gives repeatable, consistent deployments.

Platform as a service is a cloud service type where the provider maintains the operating systems, middleware and development tools while you focus on your application. A hybrid cloud model connects public and private clouds so that they work together as one computing environment. The consumption-based model means you pay for the IT resources you use, and nothing more.

[Describe Azure Resource Manager and Azure ARM templates](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/4-describe-azure-resource-manager-azure-arm-templates)
</details>

## Question #401

Azure Advisor sorts its personalized recommendations into categories. Which of these is one of the categories?

- **A.** Identity governance
- **B.** Operational excellence
- **C.** Data residency
- **D.** Regulatory compliance

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure Advisor analyzes your resource configuration and usage telemetry and gives personalized recommendations divided into five categories: reliability, security, performance, cost and operational excellence. Operational excellence covers process and workflow efficiency, resource manageability and deployment best practices.

Identity governance isn't one of the five categories; controlling who can access applications and resources is a job for Microsoft Entra ID. Data residency, the question of where data is stored, isn't an Advisor category either. Regulatory compliance is a Microsoft Defender for Cloud capability that verifies compliance with security standards.

[Introduction to Azure Advisor](https://learn.microsoft.com/en-us/azure/advisor/advisor-overview)
</details>

## Question #402

Your company runs Linux servers in its own datacenter and several virtual machines with another cloud provider. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Azure Monitor can collect data from the virtual machines running with the other cloud provider.
2. The datacenter servers must move to Azure before Azure Monitor can collect data from them.
3. Application Insights requires a web application to be hosted in Azure before it can monitor it.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"Azure Monitor can collect data from the virtual machines running with the other cloud provider." Yes: Azure Monitor works with Azure, on-premises, and multicloud environments, and you use Azure Arc to connect resources in other clouds to monitor them alongside your Azure resources.

"The datacenter servers must move to Azure before Azure Monitor can collect data from them." No: Azure Arc connects on-premises resources so Azure Monitor can monitor them where they run. "Application Insights requires a web application to be hosted in Azure before it can monitor it." No: Application Insights monitors the performance and usage of web applications whether they run in Azure, on-premises, or in another cloud.

[Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/overview)
</details>

## Question #403

Which component can Azure Monitor, Service Health and Azure Advisor alerts all reuse to notify the same engineers?

- **A.** An alert rule
- **B.** An action group
- **C.** A Log Analytics workspace

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

In Azure Monitor, an alert rule specifies the condition, and an action group controls who gets notified and what happens next. Action groups are reusable across Azure Monitor, Service Health and Azure Advisor, so one action group that lists the engineers can serve all three kinds of alert.

An alert rule specifies the condition to watch for, such as a VM's CPU staying above 80 percent; the rule decides when an alert fires, while the action group decides who hears about it. A Log Analytics workspace collects log and trace data that you analyze with queries; it stores data and doesn't send notifications.

[Describe Azure Monitor](https://learn.microsoft.com/en-us/training/modules/describe-monitoring-tools-azure/4-describe-azure-monitor)
</details>

## Question #404

After you delete several virtual machines, some of their resources remain. Which leftover resource adds no cost by itself?

- **A.** Network interface
- **B.** Unattached data disk
- **C.** Static public IPv4 address from Azure's address pool
- **D.** Disk snapshot

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Microsoft's cost guidance for virtual machines says NICs don't incur any costs by themselves. A leftover network interface adds no cost by itself, so deleting it tidies the subscription but does not lower the bill.

An unattached data disk keeps accruing costs: disks other than the OS and local disks can remain after you delete a virtual machine and continue to accrue costs until you delete them. A static public IPv4 address from Azure's address pool keeps its charge after the virtual machine is gone, so leaving one behind still costs money (public IPv6 addresses and addresses from your own custom IP prefix are free). A disk snapshot is a copy of a managed disk that exists independently of the source disk and is stored as a managed disk, and snapshots are billed for the space they use, so it also adds cost while it exists.

[Plan to manage costs for virtual machines](https://learn.microsoft.com/en-us/azure/virtual-machines/plan-to-manage-costs)
</details>

## Question #405

Your analytics app in an Asia region pulls daily sales files from a storage account in a Europe region. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. The daily file transfers from Europe to Asia are free because both ends are Azure regions.
2. Moving data within Europe costs less than moving the same data from Europe to Asia.
3. A billing zone for data transfer pricing is the same thing as an availability zone.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-B

"Moving data within Europe costs less than moving the same data from Europe to Asia." Yes: data transfer pricing is based on billing zones, and Microsoft says it's less expensive to move information within Europe than from Europe to Asia or South America.

"The daily file transfers from Europe to Asia are free because both ends are Azure regions." No: bandwidth covers data moving in and out of Azure datacenters as well as data moving between them, and outbound transfers are priced by zone, so the daily pulls from Europe to Asia are charged. "A billing zone for data transfer pricing is the same thing as an availability zone." No: billing zones are different from availability zones; a billing zone is a geographical grouping of Azure regions used for data transfer pricing.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #406

Your team plans a Compliance tag on payment systems but not on test machines. What applies to this plan?

- **A.** It is a valid tagging approach
- **B.** Test machines need the tag too
- **C.** The tag must go on the subscription
- **D.** Untagged resources fail deployment

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Microsoft says you don't need to enforce that a specific tag is present on all of your resources. Its own example puts an Impact tag on mission-critical resources only, so a Compliance tag on payment systems alone is a valid tagging approach.

Test machines need the tag too is wrong because a tag can be on some resources and not on others. The tag must go on the subscription is wrong because resources don't inherit tags from subscriptions and resource groups, and you can apply tags at the resource level. Untagged resources fail deployment is wrong because Azure doesn't require tags by default; only a rule you set up, for example with Azure Policy, can require certain tags on new resources.

[Describe the purpose of tags](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/7-describe-purpose-of-tags)
</details>

## Question #407

Your governance team is drafting its first Azure Policy assignments. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A policy assignment can be applied to a management group, a subscription, a resource group, or an individual resource.
2. Azure Policy evaluates a resource only at the moment it is created.
3. Once a policy is assigned to a scope, no subscope inside it can be excluded.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"A policy assignment can be applied to a management group, a subscription, a resource group, or an individual resource." Yes: after the business rules are formed, the policy definition or initiative is assigned to any scope of resources that Azure supports, for example management groups, subscriptions, resource groups, or individual resources. "Azure Policy evaluates a resource only at the moment it is created." No: a resource is also evaluated when a scope gets a new assignment, when an assigned policy or initiative is updated, and in the standard compliance evaluation cycle that occurs once every 24 hours.

"Once a policy is assigned to a scope, no subscope inside it can be excluded." No: the assignment applies to all resources within the Resource Manager scope of that assignment, but subscopes can be excluded, if necessary.

[Overview of Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
</details>

## Question #408

Your subscription already runs resources of a type that a newly assigned Not allowed resource types policy blocks. Where are those resources reported?

- **A.** Delete events in the activity log
- **B.** Azure Policy compliance results
- **C.** Azure Advisor recommendations
- **D.** Azure Service Health alerts

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Not allowed resource types uses the deny effect, which acts when a resource is created or updated. During evaluation of existing resources, resources that match a deny policy definition are marked as non-compliant, and the Azure Policy compliance dashboard gives an aggregated view you can drill down to each resource and policy. The existing resources keep running, because the deny effect marks them as non-compliant and does not remove them. Remediation is a separate feature: in some cases, Azure Policy can automatically remediate non-compliant resources.

Delete events in the activity log is wrong because the policy doesn't delete or change the existing resources, so there is no deletion to record. Azure Advisor recommendations come from Advisor evaluating your resources to improve reliability, security, performance, and cost efficiency, not from your policy assignments. Azure Service Health alerts cover outages, planned maintenance, and health advisories for the Azure services you use, not compliance with your own rules.

[Overview of Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
</details>

## Question #409

Resources in your production subscription carry different resource locks. Match each action by an authorized user to its outcome. Each value may be used once, more than once, or not at all.

1. Resizing a VM that has a Delete lock
2. Deleting a disk that has a Delete lock
3. Changing a setting on a ReadOnly-locked app
4. Viewing a ReadOnly-locked storage account

- **A.** Allowed
- **B.** Blocked
- **C.** Allowed for Owners only

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B, 4-A

A Delete lock lets authorized users read and modify a resource but not delete it, so "Resizing a VM that has a Delete lock" is allowed and "Deleting a disk that has a Delete lock" is blocked. A ReadOnly lock lets them read a resource but not update or delete it, so "Viewing a ReadOnly-locked storage account" is allowed and "Changing a setting on a ReadOnly-locked app" is blocked.

The common mistake is to pick "Allowed for Owners only". Resource locks apply regardless of RBAC permissions: even an owner of the resource must first remove the lock before performing the blocked action, so ownership never lets a user bypass a lock.

[Describe the purpose of resource locks](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/4-describe-purpose-resource-locks)
</details>

## Question #410

A support engineer must resize an Azure virtual machine from a shared computer that blocks software installs. Which two tools can the engineer use? Each correct answer presents a complete solution.

- **A.** Azure Storage Explorer
- **B.** Azure Cloud Shell
- **C.** Azure pricing calculator
- **D.** Azure portal

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Azure Cloud Shell is a browser-based shell tool that lets you create, configure, and manage Azure resources, with no local installation or configuration required. The Azure portal is a web-based, unified console where you can build, manage, and monitor your cloud deployments through a graphical user interface. Either one lets the engineer resize the virtual machine from a browser without installing anything.

Azure Storage Explorer is a standalone app that you install on Windows, macOS, or Linux to work with Azure Storage data, so it can't be installed on this computer and doesn't manage virtual machines. The Azure pricing calculator estimates the cost of provisioning resources, and nothing is provisioned or changed when you add resources to it.

[Describe tools for interacting with Azure](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/2-describe-interacting-azure)
</details>

## Question #411

Why does the failure of one Azure datacenter not take the Azure portal offline for your administrators?

- **A.** It has a presence in every datacenter
- **B.** It fails over to your paired region
- **C.** It runs inside your own subscription
- **D.** It is cached on admin devices

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The Azure portal is designed for resiliency and continuous availability: it has a presence in every Azure datacenter, which makes it resilient to individual datacenter failures and keeps it close to users. It also updates continuously and needs no downtime for maintenance.

It fails over to your paired region is wrong because the portal isn't tied to your region at all; its resilience comes from being present in every datacenter. It runs inside your own subscription is wrong because the portal is a Microsoft web console that you use to manage your subscription, not a resource deployed in it. It is cached on admin devices is wrong because the portal is a web-based console reached through a supported browser, not a local copy.

[Describe tools for interacting with Azure](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/2-describe-interacting-azure)
</details>

## Question #412

Select the answer that correctly completes the sentence. Bicep is a ____ language for deploying Azure resources through Azure Resource Manager.

- **A.** declarative
- **B.** imperative
- **C.** graphical
- **D.** query

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Bicep is a declarative language for deploying Azure resources through Azure Resource Manager: you describe the resources you want in a Bicep file, and Resource Manager deploys them, and Bicep files are idempotent, so the same file deploys consistently.

Imperative would describe a script that runs commands step by step, as Azure CLI and Azure PowerShell scripts do, rather than a file that declares the desired resources. Graphical and query do not describe Bicep: it is a language written in files and compared with JSON ARM templates as simpler and more concise.

[Describe Azure Resource Manager and Azure ARM templates](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/4-describe-azure-resource-manager-azure-arm-templates)
</details>

## Question #413

Which Azure service gives best-practice recommendations you can act on, postpone, or dismiss, and can notify you when new ones appear?

- **A.** Azure Advisor
- **B.** Azure Service Health
- **C.** Azure Policy
- **D.** Azure Resource Health

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Azure Advisor evaluates your Azure resources and recommends ways to improve reliability, security, performance, operational excellence, and cost. Each recommendation includes a suggested action you can take right away, postpone, or dismiss, and you can set up notifications so Advisor alerts you when new recommendations appear.

Azure Service Health reports outages, planned maintenance, and health advisories for the Azure services and regions you use, not best-practice recommendations for your resources. Azure Policy evaluates resources against the rules you define and highlights those that aren't compliant, rather than suggesting improvements you can postpone. Azure Resource Health tells you whether an individual resource, such as a virtual machine, is running normally or has a problem.

[Describe the purpose of Azure Advisor](https://learn.microsoft.com/en-us/training/modules/describe-monitoring-tools-azure/2-describe-purpose-of-azure-advisor)
</details>

## Question #414

Your operations team is setting up Azure Monitor alerts for a payments API. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. An alert rule specifies the condition, and an action group controls who gets notified and what happens next.
2. Two alert rules that notify the same people need two separate action groups.
3. A metric alert can send an email when a VM's CPU stays above a threshold that you define.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"An alert rule specifies the condition, and an action group controls who gets notified and what happens next." Yes: you create an alert rule that specifies the condition and an action group that controls who gets notified and what happens next. "A metric alert can send an email when a VM's CPU stays above a threshold that you define." Yes: a metric alert can send you an email when a VM's CPU stays above 80%, and you choose the threshold.

"Two alert rules that notify the same people need two separate action groups." No: multiple alert rules can use the same action group, so one action group can serve both rules.

[Describe Azure Monitor](https://learn.microsoft.com/en-us/training/modules/describe-monitoring-tools-azure/4-describe-azure-monitor)
</details>

## Question #415

A new user signs up for an Azure free trial subscription. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. The starting credit expires 30 days after sign-up.
2. Products that are free for 12 months stay free for the life of the subscription.
3. Some products remain always free, based on resource and region availability.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

Yes, "The starting credit expires 30 days after sign-up.": the subscription includes credit for the first 30 days, and unused credit expires after that. Yes, "Some products remain always free, based on resource and region availability.": always-free products are not tied to the time limits.

No, "Products that are free for 12 months stay free for the life of the subscription.": those products are free for 12 months only, after which they are charged like any other resource.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #416

You delete an Azure virtual machine to reduce spending. What should you also do to stop related charges?

- **A.** Remove leftover storage and networking resources you no longer need
- **B.** Add a delete lock to its resource group
- **C.** Move the resource group to another region
- **D.** Buy a reservation for the subscription

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

When you provision a virtual machine, additional resources such as storage and networking are provisioned with it. If you deprovision the virtual machine, those resources may not be removed at the same time, so any billable ones that stay behind keep costing money until you remove them.

Adding a delete lock to its resource group does the opposite, because a lock blocks deletion and keeps the leftovers in place. Moving the resource group to another region does not cut cost: it deletes nothing, and the resources in a group can sit in other regions than the group's own. Buying a reservation commits you to spend on resources over one or three years, which does not remove charges for resources you no longer need.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #417

Select the answer that correctly completes the sentence. A billing zone is a geographical grouping of Azure regions used to set ____.

- **A.** data-transfer prices
- **B.** virtual machine sizes
- **C.** availability targets
- **D.** compliance boundaries

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A billing zone is a geographical grouping of Azure regions used specifically for data-transfer pricing. Outbound data transfer, meaning data leaving Azure datacenters, is priced based on zones.

Virtual machine sizes are chosen per workload and are not grouped by billing zone. Availability targets come from features such as availability zones, which are different from billing zones. Compliance boundaries are about where data may reside and have nothing to do with how bandwidth is billed.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #418

You need to assign several related Azure Policy definitions, such as tagging rules, as a single unit. What should you create?

- **A.** A policy initiative
- **B.** A resource lock
- **C.** A custom role
- **D.** A resource group

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An initiative groups several related policy definitions so you work with the group as a single item. Instead of assigning each policy individually, you apply the initiative, which simplifies assignment and management.

A resource lock blocks deletion or modification of a resource and does not bundle policies. A custom role groups permissions for Azure role-based access control. It cannot group policy definitions. A resource group organizes resources and is a place where an assignment applies. It cannot group policy definitions.

[Details of the initiative definition structure](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/initiative-definition-structure)
</details>

## Question #419

Your team protects Azure resources with delete locks. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A resource can have its own lock and also inherit a lock from its resource group.
2. A lock applied to a resource group also covers resources added to the group later.
3. A CanNotDelete lock stops authorized users from modifying a resource.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

Yes, "A resource can have its own lock and also inherit a lock from its resource group.": locks at a parent scope are inherited, and when more than one lock applies the most restrictive one in the inheritance chain takes precedence. Yes, "A lock applied to a resource group also covers resources added to the group later.": even resources you add later inherit the same parent lock.

No, "A CanNotDelete lock stops authorized users from modifying a resource.": CanNotDelete lets authorized users read and modify the resource but not delete it, and only a ReadOnly lock also blocks updates.

[Lock your Azure resources to protect your infrastructure](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
</details>

## Question #420

An administrator asks Azure Copilot to draft an Azure CLI command that changes a production deployment. What should the administrator do before running it?

- **A.** Validate and review the change first
- **B.** Run it in production, then confirm the result
- **C.** Ask Azure Copilot whether the command is safe, then run it
- **D.** Request broader permissions so the command cannot fail

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Azure Copilot is an AI assistant that gives guidance in natural language, but it is an operational assistant. You should still validate its recommendations, confirm permissions and review deployment changes before applying them in production.

"Run it in production, then confirm the result" checks only after the change has already been made. "Ask Azure Copilot whether the command is safe, then run it" relies on the same assistant that drafted the command instead of your own validation. "Request broader permissions so the command cannot fail" skips confirming the permissions you actually need before the change.

[Describe tools for interacting with Azure](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/2-describe-interacting-azure)
</details>

## Question #421

Your team works on Linux laptops and wants to install tools to manage Azure resources locally. Which two tools should you choose? Each correct answer presents a complete solution.

- **A.** Azure CLI
- **B.** Azure PowerShell
- **C.** Azure Cloud Shell
- **D.** Microsoft Entra Connect

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

Azure PowerShell can be installed and configured on Windows, Linux and Mac, and the Azure CLI is likewise installable on Windows, Linux and Mac. Both manage Azure resources from a local machine.

Azure Cloud Shell is a browser-based shell with no local installation or configuration required, so there is nothing to install on the laptops. Microsoft Entra Connect synchronizes user identities between on-premises Active Directory and Microsoft Entra ID and is not a tool for managing Azure resources.

[Describe tools for interacting with Azure](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/2-describe-interacting-azure)
</details>

## Question #422

Match each need to the Azure management tool that fits it. Each value may be used once, more than once, or not at all.

1. A locally installed tool that runs PowerShell cmdlets
2. A locally installed tool that uses az commands
3. A graphical console with custom dashboards
4. A browser-based shell that supports both scripting tools

- **A.** Azure CLI
- **B.** Azure PowerShell
- **C.** Azure portal
- **D.** Azure Cloud Shell
- **E.** Azure Storage Explorer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-C, 4-D

"A locally installed tool that runs PowerShell cmdlets" describes Azure PowerShell, which you can install on Windows, Linux, and Mac, and "A locally installed tool that uses az commands" describes Azure CLI, which uses az commands and runs in shells such as Bash, PowerShell or cmd.exe. The two are functionally equivalent and differ mainly in syntax, so the choice comes down to the language the team knows. "A graphical console with custom dashboards" describes the Azure portal. "A browser-based shell that supports both scripting tools" describes Azure Cloud Shell, which needs no local installation.

Azure Storage Explorer is a tool for browsing storage data, not a way to manage Azure resources with a shell or dashboards, so it matches no row.

[Describe tools for interacting with Azure](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/2-describe-interacting-azure)
</details>

## Question #423

Select the answer that correctly completes the sentence. To repeat the same Azure deployment with a consistent result, you declare the resources in an ____.

- **A.** ARM template
- **B.** Azure Policy initiative
- **C.** Azure Advisor recommendation
- **D.** Azure Monitor alert rule

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An ARM template is a JSON file that declares the resources to deploy and their properties. Azure Resource Manager processes it, and because templates are idempotent you can deploy the same template many times and get the same resource types in the same state.

An Azure Policy initiative groups policy definitions to govern resources, and although a deployIfNotExists policy can run a template deployment, an initiative is not a template that declares the resources to deploy. An Azure Advisor recommendation suggests improvements for reliability, security, performance and cost. An Azure Monitor alert rule detects a condition and can trigger notifications; it is not a template that declares resources.

[Templates overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview)
</details>

## Question #424

You need one place to view recommendations across all your subscriptions and narrow them to a single resource group. Which Azure tool should you use?

- **A.** Azure Advisor
- **B.** Azure Service Health
- **C.** Azure Resource Health
- **D.** Azure Policy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The Azure Advisor dashboard displays recommendations for all your subscriptions, and you can filter by subscription, resource group, or service. The recommendations cover reliability, security, performance, operational excellence and cost.

Azure Service Health reports on Azure service issues and planned maintenance that can affect you, and Azure Resource Health reports on the health of an individual resource. Azure Policy evaluates resources against rules for compliance and does not offer filtered best-practice recommendations.

[Describe the purpose of Azure Advisor](https://learn.microsoft.com/en-us/training/modules/describe-monitoring-tools-azure/2-describe-purpose-of-azure-advisor)
</details>

## Question #425

Your operations team uses Azure Monitor alert rules. For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A log search alert rule can use a Log Analytics query to evaluate resource logs.
2. A log search alert rule cannot monitor resources from more than one region.
3. An activity log alert is triggered when a new activity log event matches defined conditions.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

Yes, "A log search alert rule can use a Log Analytics query to evaluate resource logs.": log search alerts run a Log Analytics query at a predefined frequency over data in a Log Analytics workspace. Yes, "An activity log alert is triggered when a new activity log event matches defined conditions.": that is how activity log alerts work.

No, "A log search alert rule cannot monitor resources from more than one region.": log search alert rules can monitor all resources that send data to the Log Analytics workspace, from any subscription or region.

[Overview of Azure Monitor alerts](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)
</details>

## Question #426

Your team is reviewing what affects the cost of Azure resources.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Using resource groups can help keep all of your resources organized.
2. With pay-as-you-go pricing, Azure charges you based on how much of each resource you use.
3. When you deprovision a VM, its storage and networking resources always deprovision at the same time.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"Using resource groups can help keep all of your resources organized." Yes: Microsoft lists resource groups as a way to keep resources organized, which helps you control cloud costs. "With pay-as-you-go pricing, Azure charges you based on how much of each resource you use." Yes: pay-as-you-go is the payment model where you pay for the resources that you use during a billing cycle, so Azure tracks how much of each resource you use and charges you based on that usage. Reservations and savings plans are separate commitment-based options.

"When you deprovision a VM, its storage and networking resources always deprovision at the same time." No: if you deprovision the VM, the additional resources provisioned with it may not deprovision at the same time, so any billable ones keep generating charges until you remove them.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #427

A branch office uploads sensor readings to Azure through a site-to-site connection using Azure VPN Gateway.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Doubling the size of the uploads increases the inbound data transfer charge.
2. The gateway incurs hourly charges while it remains provisioned and available between uploads.
3. Sending reports back to the branch is covered by the gateway's hourly charge.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-B

"The gateway incurs hourly charges while it remains provisioned and available between uploads." Yes. The gateway has a compute cost that continues even while the branch is idle.

"Doubling the size of the uploads increases the inbound data transfer charge." No. Azure does not charge for inbound data transfer from the branch over this connection. "Sending reports back to the branch is covered by the gateway's hourly charge." No. Traffic leaving Azure for the branch is subject to outbound data transfer pricing, which is separate from the gateway's compute cost.

[VPN Gateway Pricing](https://azure.microsoft.com/en-us/pricing/details/vpn-gateway/)
</details>

## Question #428

Under standard Azure inter-region bandwidth pricing, which destination region has the lowest charge for transferring the same volume of data from France Central?

- **A.** North Europe
- **B.** Southeast Asia
- **C.** Brazil South

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

North Europe keeps the transfer between two Azure regions in Europe. France Central is in Paris, and North Europe is in Ireland. The standard bandwidth rate for moving data between European regions is lower than the rate for moving the same amount of data from Europe to another continent.

Southeast Asia is in Singapore, so the transfer crosses from Europe to Asia. Brazil South is in Brazil, so the transfer crosses from Europe to South America. Both routes incur the higher intercontinental transfer rate for data leaving Europe.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #429

Select the answer that correctly completes the sentence.
In Microsoft Cost Management, a ____ can email you when monthly subscription spending reaches a threshold you set.

- **A.** credit alert
- **B.** budget alert
- **C.** department spending quota alert

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A budget alert lets you specify a spending threshold and identify the people who should receive an email when the threshold is reached. For example, you can configure a monthly subscription budget and request notification when actual spending reaches a chosen percentage of that budget.

A credit alert tracks consumption of an organization's Azure Prepayment balance. A department spending quota alert tracks spending against a quota assigned to a department. Neither uses the monthly subscription spending threshold that you define in a budget.

[Monitor usage and spending with cost alerts in Cost Management - Microsoft Cost Management](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/cost-mgt-alerts-monitor-usage-spending)
</details>

## Question #430

Which Azure service provides built-in compliance rules and groups them into initiatives for storage, networking, and compute?

- **A.** Azure Monitor
- **B.** Azure Resource Manager
- **C.** Azure Advisor
- **D.** Azure Policy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Azure Policy includes built-in policy definitions that describe rules for Azure resources. It also provides initiative definitions that group related rules around a common compliance goal. You can use these definitions to assess existing resources and govern new deployments across several resource categories.

Azure Monitor collects and analyzes operational data such as logs and metrics. Azure Resource Manager provides the management layer for deploying and updating resources. Azure Advisor analyzes resource configurations and usage to recommend improvements. Its recommendations serve a different purpose from assigning compliance rules.

[Describe the purpose of Azure Policy](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/3-describe-purpose-azure-policy)
</details>

## Question #431

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Resources already in a resource group inherit a lock applied to that group.
2. Resources added later to a resource group with a Delete lock inherit that lock.
3. A resource's Delete lock overrides a ReadOnly lock inherited from its resource group.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"Resources already in a resource group inherit a lock applied to that group." Yes. The resource group is their parent scope. "Resources added later to a resource group with a Delete lock inherit that lock." Yes. Even resources added after the lock was set inherit it, and a Delete lock still permits changes such as adding resources, while a ReadOnly lock blocks control plane create requests.

"A resource's Delete lock overrides a ReadOnly lock inherited from its resource group." No. The most restrictive lock takes precedence. The inherited ReadOnly lock prevents updates and deletions, so adding a Delete lock directly to the resource does not permit updates.

[Lock your Azure resources to protect your infrastructure](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
</details>

## Question #432

Your workstation has Azure CLI installed. An existing provisioning script calls New-AzStorageAccount, but the command is unavailable. Which package supplies that command?

- **A.** The Az PowerShell module
- **B.** An Azure CLI extension
- **C.** The Microsoft Graph PowerShell SDK
- **D.** The AzCopy utility

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The Az PowerShell module supplies the resource management cmdlets used by the script. Its Az.Storage component includes New-AzStorageAccount, which creates a storage account. Installing Azure CLI alone leaves those cmdlets unavailable.

An Azure CLI extension adds commands to the CLI. The Microsoft Graph PowerShell SDK provides cmdlets for Microsoft Graph APIs, including identity management operations. The AzCopy utility transfers data to, from, or between storage accounts. Each serves a different purpose from supplying the provisioning cmdlet.

[What is Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/what-is-azure-powershell)
</details>

## Question #433

You install Azure CLI on a workstation. Which two environments can run its commands directly? Select two answers.

- **A.** Windows PowerShell
- **B.** Azure SQL query editor
- **C.** Log Analytics
- **D.** Windows Command Prompt

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Windows PowerShell and Windows Command Prompt can both run Azure CLI commands after you install the tool on Windows. Azure CLI is a command-line tool that runs within a shell. Using it from PowerShell does not require you to convert its commands into Azure PowerShell cmdlets.

Azure SQL query editor runs Transact-SQL queries against a database through the Azure portal. Log Analytics provides an interface for querying monitoring data. Both accept queries in their respective languages, so neither provides a shell for executing Azure CLI commands directly.

[Install the Azure CLI on Windows](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows)
</details>

## Question #434

Match each example of Azure resource deployment to the appropriate approach. Each value may be used once, more than once, or not at all.

1. A Bicep file describes the required storage accounts.
2. A script lists commands to create a network and then a subnet.
3. An ARM template leaves resource deployment order to Azure.
4. An Azure CLI script creates a resource group and then a storage account, in that order.

- **A.** Imperative
- **B.** Azure Policy
- **C.** Declarative

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-C, 2-A, 3-C, 4-A

"A Bicep file describes the required storage accounts." and "An ARM template leaves resource deployment order to Azure." match Declarative because both describe a desired result. "A script lists commands to create a network and then a subnet." and "An Azure CLI script creates a resource group and then a storage account, in that order." match Imperative because the author specifies the sequence of actions.

With declarative code, Azure Resource Manager determines how to deploy the resources and handles dependency order. An imperative script supplies the commands to execute. Azure Policy is a governance service that controls or audits resources, so it is neither a declarative nor an imperative way to write a deployment and matches no row.

[Describe Azure Resource Manager and Azure ARM templates](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/4-describe-azure-resource-manager-azure-arm-templates)
</details>

## Question #435

Which Azure service provides personalized alerts about outages and planned maintenance affecting the services in a subscription?

- **A.** Azure Status
- **B.** Azure Service Health
- **C.** Azure Resource Health
- **D.** Azure Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Azure Service Health provides personalized information about incidents, planned maintenance, and advisories affecting the Azure services and regions that a subscription uses. Administrators can set up alerts that warn them about relevant events, so they can prepare for possible disruptions.

Azure Status provides a global view of Azure service availability across regions. Azure Resource Health reports the health of individual resources, such as a particular virtual machine. Azure Advisor analyzes deployments and recommends improvements to areas such as reliability and cost. Its recommendations do not provide the requested maintenance notifications.

[What is Azure Service Health?](https://learn.microsoft.com/en-us/azure/service-health/overview)
</details>

## Question #436

Your team is learning what Azure Monitor offers for logs, alerts, and applications.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Log Analytics is the tool in the Azure portal where you write and run queries against the data Azure Monitor collects.
2. Azure Monitor alerts can only be metric-based.
3. Application Insights monitors only web applications that run in Azure.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-B

"Log Analytics is the tool in the Azure portal where you write and run queries against the data Azure Monitor collects." Yes. You can do simple filtering, such as finding all errors in the last hour, or run advanced analytics to visualize trends over time.

"Azure Monitor alerts can only be metric-based." No: alerts can be metric-based or log-based, and a log alert can watch for a specific error pattern across multiple resources. "Application Insights monitors only web applications that run in Azure." No: it monitors web applications whether they run in Azure, on-premises, or in another cloud.

[Describe Azure Monitor](https://learn.microsoft.com/en-us/training/modules/describe-monitoring-tools-azure/4-describe-azure-monitor)
</details>

## Question #437

Select the answer that correctly completes the sentence.
In the Azure portal, you can use ____ to write and run queries that reveal trends in Azure Monitor logs.

- **A.** Metrics explorer
- **B.** Azure Advisor
- **C.** Log Analytics
- **D.** Resource Graph Explorer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Log Analytics provides a query interface in the Azure portal for exploring data collected by Azure Monitor. You can filter log records to find specific errors or use more advanced queries to compare activity across time periods and identify trends.

Metrics explorer analyzes numerical measurements such as CPU usage. Azure Advisor evaluates your resources and makes recommendations; it does not run your queries. Resource Graph Explorer queries the types and properties of Azure resources, which helps you examine your resource inventory.

[Describe Azure Monitor](https://learn.microsoft.com/en-us/training/modules/describe-monitoring-tools-azure/4-describe-azure-monitor)
</details>

## Question #438

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Using the last of your Azure free account credit automatically starts pay-as-you-go billing.
2. The credit card you provide during Azure free account signup helps verify your identity.
3. The Azure free account includes a credit to use for the first 30 days.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-B, 2-A, 3-A

"The credit card you provide during Azure free account signup helps verify your identity." Yes. The card information is used for identity verification only. "The Azure free account includes a credit to use for the first 30 days." Yes. The credit is one of the things the free account includes, alongside 12 months of free access to popular products and always-free services.

"Using the last of your Azure free account credit automatically starts pay-as-you-go billing." No. You are not charged for any services until you upgrade to a paid subscription, so billing starts only after you choose to upgrade.

[Get started with Azure accounts](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/3-get-started-azure-accounts)
</details>

## Question #439

You deploy a virtual machine from a Microsoft Marketplace image that includes a third-party vendor's paid premium software, billed through Microsoft Marketplace. What are you charged for?

- **A.** Only the Azure resources it uses
- **B.** Only the vendor's software charges
- **C.** Azure resources plus vendor-set charges
- **D.** Azure resources plus Microsoft-set charges

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

When you purchase products through Microsoft Marketplace, you may pay for not only the Azure services that you use, but also the services or expertise of the third-party vendor, and the vendor sets the billing structure. Paid premium software from Microsoft Marketplace comes with its own billing meters next to the virtual machine's own meters, so "Azure resources plus vendor-set charges" is right.

"Only the Azure resources it uses" is wrong because the vendor's premium software adds its own charges. "Only the vendor's software charges" is wrong because the virtual machine still runs on Azure and is charged for meters such as the number of hours per VM. "Azure resources plus Microsoft-set charges" is wrong because billing structures for Microsoft Marketplace products are set by the vendor.

[Describe factors that can affect costs in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure)
</details>

## Question #440

Select the answer that correctly completes the sentence.
____ in the Azure portal can show how spending changed over the past quarter for individual resource groups.

- **A.** Cost analysis
- **B.** Cost alerts
- **C.** Budgets
- **D.** The Azure pricing calculator

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Cost analysis is a feature of Microsoft Cost Management that lets you explore recorded spending. You can select the previous quarter, group costs by resource group, and view how spending changed over that period. This helps identify which resource groups contributed to an increase.

Cost alerts notify you when specified spending conditions occur. Budgets let you establish spending targets and track progress toward them. The Azure pricing calculator estimates the potential cost of a planned resource configuration. It does not retrieve the historical charges incurred by your resource groups.

[Describe the Microsoft Cost Management tool](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/6-describe-azure-tool)
</details>

## Question #441

Which set of solution areas makes up Microsoft Purview?

- **A.** Data security, data governance, and data compliance
- **B.** Identity, networking, and storage
- **C.** Virtual machines, containers, and serverless

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Microsoft Purview is a family of data security, data governance, and data compliance solutions that helps you get a single, unified view into your data. Data security helps protect sensitive data, data governance helps manage your data estate, and data compliance helps manage compliance risks and regulatory requirements.

Identity, networking, and storage are Azure service categories, and Microsoft Purview is not made up of them. Virtual machines, containers, and serverless are compute options for running workloads, and they are not Microsoft Purview solution areas.

[Describe the purpose of Microsoft Purview](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/2-describe-purpose-microsoft-purview)
</details>

## Question #442

Which Azure service can add missing department tags automatically during resource creation and allow exceptions for specific resources?

- **A.** Azure Advisor
- **B.** Resource locks
- **C.** Azure role-based access control
- **D.** Azure Policy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Azure Policy can enforce tagging standards and automatically add a required department tag when a resource is created without one. Administrators can also create exemptions for resources that have a legitimate reason to follow different tagging requirements.

Azure Advisor provides recommendations for improving deployed resources, but it does not enforce the required tagging rule. Resource locks restrict changes or deletions to protect resources against accidental actions. Azure role-based access control determines which operations users can perform at a given scope. It does not evaluate whether a resource contains the required department tag.

[Describe the purpose of Azure Policy](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/3-describe-purpose-azure-policy)
</details>

## Question #443

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. A resource with a Delete lock can also inherit a Read-only lock from its resource group.
2. An authorized user can update resource settings while both of these locks apply.
3. A Delete lock by itself permits authorized users to modify resource settings.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-B, 3-A

"A resource with a Delete lock can also inherit a Read-only lock from its resource group." Yes. A lock applied to a resource group extends to its resources, including resources with their own locks. "A Delete lock by itself permits authorized users to modify resource settings." Yes. It prevents deletion while allowing permitted configuration changes.

"An authorized user can update resource settings while both of these locks apply." No. The most restrictive lock takes precedence. The inherited Read-only lock prevents management operations that modify the resource, even though the Delete lock by itself would permit them.

[Lock your Azure resources to protect your infrastructure](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
</details>

## Question #444

You need to run an Azure CLI command to list resource groups from your browser without installing software. Which two shell environments can you select in Azure Cloud Shell to run the command? Each correct answer presents a complete solution.

- **A.** PowerShell
- **B.** Command Prompt
- **C.** Zsh
- **D.** Bash

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

PowerShell and Bash are the two environments available in Azure Cloud Shell. Both include Azure CLI, so you can run an Azure CLI command to list resource groups from either environment. Cloud Shell authenticates your Azure account, and the command uses the selected subscription and your assigned permissions.

Command Prompt is a Windows command interpreter that can run Azure CLI on a suitably configured computer, but Cloud Shell does not offer it as a selectable environment. Zsh is another command interpreter available on some systems. It is also absent from the Cloud Shell environment selector.

[Azure Cloud Shell features](https://learn.microsoft.com/en-us/azure/cloud-shell/features)
</details>

## Question #445

Match each description to a benefit of Azure Resource Manager (ARM) templates. Each benefit may be used once, more than once, or not at all.

1. Specify the desired resources without listing deployment steps
2. Create dependent resources in the required order
3. Organize a deployment into reusable nested templates
4. Run a script to perform additional setup

- **A.** Orchestration
- **B.** Repeatable results
- **C.** Extensibility
- **D.** Declarative syntax
- **E.** Modularity

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-D, 2-A, 3-E, 4-C

Declarative syntax lets you "Specify the desired resources without listing deployment steps" by describing the intended configuration. Orchestration lets Azure Resource Manager "Create dependent resources in the required order" by evaluating dependencies. Modularity lets you "Organize a deployment into reusable nested templates" by dividing a larger definition into components. Extensibility lets you "Run a script to perform additional setup" during deployment.

Repeatable results describes the consistency you get when deploying the same template again. Modularity concerns how you organize the template, while orchestration concerns how Azure coordinates resource creation during deployment.

[Describe Azure Resource Manager and Azure ARM templates](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/4-describe-azure-resource-manager-azure-arm-templates)
</details>

## Question #446

Which task can you do by creating an Azure Service Health alert?

- **A.** Get an email when a VM's CPU stays high
- **B.** Get an email about an Azure incident in a region you use
- **C.** Get an email when someone deletes a resource
- **D.** Get an email when spending passes a budget

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A Service Health alert notifies you about Azure platform issues, such as incidents and planned maintenance, that can affect the services and regions you use. By setting up Service Health alerts, you can receive notifications through your preferred communication channels, such as email, about issues or changes that might affect your Azure resources.

"Get an email when a VM's CPU stays high" can use an Azure Monitor metric alert, which fits when the data you want to watch is available as metric data. "Get an email when someone deletes a resource" can use an activity log alert on that event, because activity log alerts tell you when a specific event, such as the creation or deletion of a resource, happens. "Get an email when spending passes a budget" can use a Cost Management budget, whose notifications are triggered when the budget thresholds are exceeded.

[Create Service Health alerts for Azure service notifications](https://learn.microsoft.com/en-us/azure/service-health/alerts-activity-log-service-notifications-portal)
</details>

## Question #447

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

1. Azure Monitor collects logs and metrics from the resources across the Azure services you use.
2. Alerts in Azure Monitor can proactively notify you when issues are identified in collected data.
3. Azure Monitor can monitor only resources that run in Azure.

- **A.** Yes
- **B.** No

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** 1-A, 2-A, 3-B

"Azure Monitor collects logs and metrics from the resources across the Azure services you use." Yes. This monitoring data helps you understand the health and performance of your resources. "Alerts in Azure Monitor can proactively notify you when issues are identified in collected data." Yes. This lets you respond to problems before they affect your customers.

"Azure Monitor can monitor only resources that run in Azure." No. Azure Monitor can act as a centralized monitoring solution for hybrid environments, and Azure Arc connects resources in other clouds and on-premises so you can monitor them alongside Azure resources.

[Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/overview)
</details>
