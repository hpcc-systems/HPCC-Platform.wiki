This is a work in progress...

# Themes for 2020 include:
## Cloud
Version 7.10.x is now available for download for users who want to test drive our new cloud native version. It is still very much under development and we don't recommend using it in production ready environments, but it is available for anyone who wants to look at what has been achieved so far, test it out and provide feedback using our [Community Issue Tracker](https://track.hpccsystems.com).

There are a number of blogs and interviews with developers that may help with testing our cloud native version. The full list of available resources can be found [on this wiki page](https://wiki.hpccsystems.com/pages/viewpage.action?pageId=83132437).

**Already included:**
* Cloud native platform foundations
* Kubernetes integration
* Thor-on-demand
* Container per process

**Coming in versions later this year:**
* Autoscale ROXIE
* HPCC Systems component fully qualified name DNS support
* Read from S3/Azure Blobs and other locations
* Security support including the integration of key vaults (HASHICORP, AZURE) for storing credentials
* ROXIE cache warming support
* Data ingress support (landing zone support)
* Cost tracking
* Refactoring of DFS to an Esp service

# Roadmap items that are relevant to both our bare metal and cloud platforms 
## Security
* Encryption in transit (within clusters)
* PKI
* HPCC Systems component fully qualified name DNS support
* Remote read
* Secrets management
* Improved authentication
* Improved ECL Standard Library Cryptographic Module
## Machine Learning
The following are scheduled to be completed this year:
* Generalised Neural Networks Bundle (Version 2)
* Latent Dirichlet Allocation (LDA) Bundle
* Graph Analysis Toolkit
* Logistic Regression (Version 2) including Mulitnomial Classification
## Usability
The following will provide an improved user experience:
* ECL Watch improvements to user preferences, navigation and the search facility
* More stats available via the Workunit Analysis Tool
* New monitoring capabilities
* Self service
* Improved data patterns support
* Executing workflow items in parallel
## Connectivity
* More data ingestion projects (i.e Parquet, etc) 
* Simplified JSON/REST access (simplify URLs and root object formatting)
* SOAPCALL/HTTPCALL Improvements including persistent connections and the use of secrets as credentials
## Visualizations
* AVCC upgrading to version 2.x visualisations
* MiniApps and Dashy support
## VS Code ECL Plugin
* Improvements to bring it in line with our ECL IDE feature set
## Dynamic ESDL
* Enterprise integration framework support for database calls
* Dynamic Integration Support (PROMISES)
* Front end database integration (Query context/account data etc)
* Scriptable logging control
* Productionalize Sybase security and other plugins as needed
* New, decoupled transaction logging
