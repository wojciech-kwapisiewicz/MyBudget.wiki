Welcome to the Piggy (MyBudget) wiki!

This application aims in helping managing a personal budget. Nowadays, when everyone have multiple accounts, tracking spending is becoming difficult. The application provides an ability to load operations in various formats (with possibility to easily add support for more formats in the future), apply an automatic categorization and display a summary report for each category for chosen period of time. The application is available in 2 languages (English and Polish).

And it keeps evolving in an iterative agile way since I use it as a customer myself :)

![](https://github.com/kwapisiewicz/MyBudget/blob/master/Piggy_Screenshot_20220120_212318.png)

Apart from being functional, it is a playground for me to:
- keep practising my WPF skills 
- learn WPF PRISM in practice
- learn how to build multilingual applications in WPF
- experiment with architecture and technologies
- learn how to efficiently use Git

In the future I hope to implement EF Model First approach for persisting data and/or integrate it with Azure Cloud.

Also, it shows my style of software development in areas of:
- Work tracking & backlog management
- Analysis and requirements management (TBD)
- Architecture (modular approach using DI/IoC & loose coupling)
- Coding (Style)
- Testing (TDD)
- DevOps (CI/CD)

Tech stack used (I generally prefer completely free versions over community versions):
- WPF + Prism (v5 - last free version) + Service Locator (v1.2 - dependency of Prism Composition)
- Unity DI Container (v3.5 as Prism v5 do not support newer)
- WPFToolkit (v2.2.1, potentially can be upgraded to v3.8.2 - last free version)
- Xml storage of data 
- EF Model First (in future)
- Various libraries for dealing with XML/JSON/XLSX data format files such as 
EPPlus for XLSX (v4.5.3.2 - last free version)

CI/CD online service is configured to generate automated artefacts on 
https://app.circleci.com/pipelines/github/wojciech-kwapisiewicz/MyBudget

CI/CD results are also visible during Pull requests.
