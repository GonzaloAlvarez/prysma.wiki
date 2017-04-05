# Motivation
Managing files and metadata using redundant storage in an automated fashion can be surprisingly difficult to do with the existing tools out there. There are several tools out there that have the ability to understand files and extract their metadata, and there are also tools that are able to handle some data redundancy with simplicity, but nothing works in both directions. What if I want to organize my image library and store it using a redundant model? Commercial solutions with vendor lock-in exist, such as Google Photos or Amazon Prime Photos, but they are expensive and work by exposing yourself to a single provider.

# Abstract
The following document describes an approach as to what pieces are needed to provide both metadata extraction using open source and commercial solutions, and how to create a redundant library of stored objects.

# Requirements
## Functional Requirements
* As a user, I want to be able to define the storage locations where my data is contained
* As a user, I want to be able to define the storage locations where my data should get duplicated
* As a user, I want to be able to extract all meaningful information about the data in all locations
* As a storage customer, I want to be able to smartly minimize the information stored, as it is usually expensive, along with the access to the information, so that I don't store any duplicated information.


