A few domain concepts first.

# Core Concepts

A **repository** is a service that ingests and disseminates assets of one or more types. Typically, it is a network service.

An **asset** is a dataset that can be exchanged between repositories and their clients. 

Assets that move from clients to repositories are **published** by clients and **ingested** by repositories. Publication reflects the perspective of clients, who initiate the exchange. Ingestion reflects the perspective of repositories. Publication requires ingestion.

Assets that move from repositories to clients are **disseminated** by repositories and **imported** by clients. Import reflects the perspective of clients, who initiate the exchange. Dissemination reflects the perspective of repositories. Import requires dissemination.

An **asset type** is an exchange format for assets. 

An **import type** or a **publication type** is a type with which assets are imported or published by clients. An **ingestion type** or a **dissemination type** is a type with which assets are ingested or disseminated by repositories. In loosely-coupled architectures, these types may differ. 