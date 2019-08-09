# Topics to be covered:
* Global Distribution
* Horizontal Partitioning
* Provisioning Throughput
* Multiple APIs and Data Models


## Overview
**What is NoSQL?**
* A database that can handle Volume, Variety, and Velocity.  A way to sift through big data.  At some point scaling up is no longer feasible; and thus a NoSQL DB is created to scale out.
* By providing a low latency and high throughput data processing, NoSQL can handle the big data consumption problem.

**What is a NoSQL DB?**
* It is designed distributed, replicas ensure this high availability and low latency.
* Contains horizontal partitioning to enable virtually limitless storage and throughput.
* Schema-free management.  Allows one to modify the schema of a Doc/Table/etc without having to take the DB offline.

**What is Azure Cosmos DB?**
* Has virtually unlimited scale, scales instantly by Azure.
* Turnkey global distribution with simple point and click replication.
* Expands just JSON models as seen in DocumentDB but also allows for graph, table, JSON and columnar.

**Types Of APIs and Data Models:**
* Document: 
      SQL API (JSON): Special SQL Query tool to query DocumentDB JSONs.
      MongoDB API (BSON): Wire level support for existing MongoDB users.
* Key-Value:
      Table API: Will replace Azure Table Storage.
* Graph:
      Gremlin API: Graph traversal language
* Columnar:
      Cassandra API
Internally however, CosmosDB always stores your data as Atom Record Sequence.

## Performance and Throughput
**Request Units**
* Throughput as a currency.  Blended measure of the computation cost (CPU, memory, disk I/O, network I/O)
* All Requests are different in RUs. (e.g. Writes are going to cost more then reads, index vs nonindexed data)
* Request Units are Deterministic: The same request will always require the same number of RUs provided the data scheme does not change between calls.

**Throttling Usage**
* If an application exceeds the RU limit then Cosmos will throw a 429 including the time to wait.  This allows for easy retry logic.
* Based on amount of 429s being thrown an alternative would simply be to raise the limit of RUs Consumed.


## Horizontal Partitioning
**Partition Keys**
* CosmosDB automatically will create partitions as data fills up in a container.  This is done behind the scenes to a caller. The only reason to understand how this works is due to the choosing of a partition key.
* How to choose a property to scale?  Each key value is hashed.  Hashed values determine the physical partition for storing each item.  Cosmos has the ability to host many keys within one partition so long as their is free space, in essence lowers amount of partitions.
* Queries are most efficient if it is within the same partition. Transactions also should be done in a single partition to update many at the same time.
* Examples: 
    - User Profile Data: Key to be a UserId
    - IoT Data: Key is the DeviceId [Cars would be the VIN]
    - Multi-tenant Architecture: TenantId 

## SQL API For a Document Model
* Relational VS Document:
    - Documents are stores as JSONs with properties
    - Schema-Free in a Document Store but in a Relational it is a strongly-types schema.  Easy to add properties.
    - Data normalization is highly normalized in Relational (e.g. User Table and then a Holding Table joined on a userId). Documents are typically de-normalized.  Everything should be contained in the same document, this reduces the ORM layer overhead.

* Resource Properties, Self-Links, and URIs
     id: User-defined unique ID (can be set by you if you would like, default GUID)
     _rid: resource Id
     _ts: Timestamp of last updated epoch value
     _etag: GUID used for optimistic concurrency
     _self: URI path to the resource
     _attachments: URI path suffix to the resource attachments


