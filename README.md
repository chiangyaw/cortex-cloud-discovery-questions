# Cortex Cloud Discovery Questions
## Introduction
This is a general guideline to help partners/customers to run through a discovery, to determine whether a customer has a need for Cortex Cloud, or whether there is any particular pain point that Cortex Cloud can help customer to solve.

## License Sizing Discovery
1. What are the key capabilities that are required? (Posture Security, Runtime Security, AppSec)
2. What are the Cloud Service Providers (CSP) currently in use? (AWS, Azure, GCP, OCI)
3. How many VMs in the cloud environment that are not running containers? 
4. How many VMs in the cloud environment that are running containers (AWS EKS, Azure AKS, etc, count by worker nodes)? 
5. How many Containers as a Service are running in the cloud environment (AWS Fargate, etc, count by service)? 
6. How many serverless functions in the cloud environment (AWS Lambda, Azure Functions, etc)? 
7. How many container images are stored in the registry (AWS ECR, Azure Container Registry, Google Artifact Registry, etc)? 
8. How many storage buckets in the cloud (AWS S3, Azure Blob Storage, Google Storage Bucket, etc)? 
9. How many managed cloud databases in the cloud environment (AWS RDS, DynamoDB, Aurora)? 
10. How many developers (git committers) that you have in your environment?
11. Is there any expectation on growth over the next few years? (multi-year contract)

## Business & Cloud Discovery
1. How much of your business is currently running in the cloud (IaaS, PaaS, SaaS) and what drives your cloud usage?
2. What type of applications is running in the cloud? What do these apps do for the business? E.g. e-commerce app that processes $10M daily transactions.
3. Do you write your own applications or deploy third party applications? What types of applications are you developing/deploying?
4. Do these apps process customer data, sensitive data, business transactions etc.?
5. What is the business / financial impact to the company if these apps/workloads were compromised (Data exfil, DoS, cryptomining, ransomware, etc)? Whose jobs would be impacted?
6. What are the cloud security problems you want to solve? Why? How do you prioritize these problems?
7. What security tools are currently in use? How are they working? Are there gaps?
8. Are there any preventive security capabilities that have been implemented? (EDR, NGFW, WAF, etc)

## Organization Discovery
1. Who is responsible for building, deploying, and securing these apps in the cloud? In house? Contractors? Outsourced?
2. Walk me through how apps are built. What teams? How many developers are responsible for building these apps? How many security people are responsible for these apps?
3. How do developers & security working together to solve security problems?

## Environment Discovery
1. What % of customer cloud apps are "lift & shift" vs. "cloud native"?
2. What's the release cadence of applications? How often are they moving new code to production
3. What is the workload portfolio (questions below)? 
    - What % of workloads run on VMs, containers, or serverless?   
    - What type of workloads run on these (e.g., e-commerce, web content serving, money transfer, stock trading, analytics)?
    - For VMs, Linux vs. Windows.
    - For containers, which orchestrators (e.g., Managed Kube like AKS, ECS, EKS, GKE, or Self-managed Kube like OpenShift)?
4. Which programming languages are cloud applications written in?  (e.g. Java, JavaScript, Python, Go etc.)
5. Which data services are in use? Do they contain sensitive data like PII, financial information, health care, and other proprietary data like source code etc?
    - Cloud-native ones like AWS S3, RDS, Azure SQL, GCP Cloud Storage, etc
    - Snowflake, Databricks, etc.?
    - Databases installed on cloud-hosted VMs?
6. Which development tools are in use?
    - IDE (e.g Visual Studio, IntelliJ)
    - Git (e.g. GitHub, GitLab, Bitbucket)
    - CICD (e.g., Jenkins, Azure DevOps, Bamboo, CircleCI)
    - Registry for container images (e.g. ACR, GCR, ECR, JFrog) 
7. What % of Cloud Infrastructure is IAC? How does the customer deploy infrastructure in the cloud?
    - Click-Ops - Manual click-click-click on management consoles
    - Infrastructure-as-Code (IAC) (e.g., Terraform, AWS CFT, Azure Resource Management templates/Bicep)
8. Which existing systems/tools do we need to integrate with?  How are they used?
    - IDP / SSO
    - Notification systems (e.g. Jira, Email, PagerDuty, Slack)
    - Ticketing systems (e.g. ServiceNow)
    - SOAR (e.g. XSOAR)
    - SIEM
  
## Use Case Discovery
1. Is there any specific problem do you need to solve?
2. Why do you want to solve these problems now?
3. Who in your organization cares about solving these problems?
4. What tools do you have at the moment to solve these problems? How well are they serving you?
5. What type of reporting do you need in a daily/weekly basis?
6. How's your developer productivity affected by your current security tools/processes?
