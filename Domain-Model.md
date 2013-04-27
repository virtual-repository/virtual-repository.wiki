
# Core Concepts

A **repository** is a service that ingests, hosts, and disseminates assets of one or more types. Typically, it is a network service.

An **asset** is a dataset that can be exchanged between repositories and their clients. 

Assets that move from clients to repositories are **published** by clients and **ingested** by repositories. 
Assets that move from repositories to clients are **disseminated** by repositories and **imported** by clients.

An **asset type** is a data model for assets used for exchange purposes. 

**Import types** and **publication types** are types with which assets are, respectively, imported and published by clients. 

**Publication types** and **dissemination types** are types with which assets are, respectively, ingested and disseminated by repositories. 

In a loosely-coupled architecture, these types may differ. 