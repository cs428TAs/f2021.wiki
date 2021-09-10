# Windows Ceph Integration
## Problem Description
Ceph Is a filesystem created to efficiently manage redundant storage. Ceph native only communicates well with linux machines There is not easy way to connect windows clients to the ceph storage in a distributed system that hosts MACOs, linux and windows.
## Project Description.
Create an application to be run on Windows that has access to the ceph storage. This will need to provide an easy to use UI for people who are non-technical. Based on the problem there will likely be a need for a client and a server that serves as a backend to communicate with and manage ceph storage.
## Status
I am in the process of validating the business need and acquiring more customers, but for now the BYU chemistry department has agreed to supply a minimal testing environment where we can experiment with a test ceph cluster on virtual machines. 

I am not set on any particular language, but this solution may be useful on Mac and Linux as well so it might be useful to build it in a way where we would only need minor adjustments for each platform.
## Interested
* Jared Jacob