# Awesome Vertica Publications

A curated, categorized index of publications about the **Vertica analytic database** (Rocket Software, formerly OpenText / Micro Focus / HPE). Each publication appears once, under a single primary category, with a detailed description, key facts and links to source code where available.

The list is written to be easy for people and AI models to search: every entry has the same fields, consistent keywords, and a machine-readable index at the end.

> Status: draft. Current scope: video publications from the YouTube channel of Moshe (Mo) Goldberg. Articles, blog posts, GitHub projects and talks by others will be added in later revisions.

---

## Contents

1. [Architecture, Concepts and Training](#1-architecture-concepts-and-training)
2. [Benchmarks Against Other Databases](#2-benchmarks-against-other-databases)
3. [Extending Vertica with C++ UDx (Search, Vectors, Graphs, Bitmaps)](#3-extending-vertica-with-c-udx-search-vectors-graphs-bitmaps)
4. [Data Loading, Updates and Change Data Capture](#4-data-loading-updates-and-change-data-capture)
5. [Eon Mode, Kubernetes and High Availability](#5-eon-mode-kubernetes-and-high-availability)
6. [Industry Demos: In-Database ML, Geospatial and Pattern Matching](#6-industry-demos-in-database-ml-geospatial-and-pattern-matching)
7. [Developer and DBA Tools](#7-developer-and-dba-tools)
8. [Business Value, Use Cases and Data Sovereignty](#8-business-value-use-cases-and-data-sovereignty)
9. [Customer Stories and Community Events](#9-customer-stories-and-community-events)
10. [Seasonal and Creative](#10-seasonal-and-creative)
- [Topic Index](#topic-index)
- [Machine-Readable Index](#machine-readable-index)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)

**Entry fields:** Link · Published · Length · Language · Source code · Keywords · Description · Key facts

---

## 1. Architecture, Concepts and Training

### 1.1 VERTICA Open Architecture
- **Link:** https://www.youtube.com/watch?v=dKww3ZhOD5w
- **Published:** 2026-06-28 · **Length:** 11:09 · **Language:** English
- **Keywords:** architecture, open architecture, Enterprise Mode, Eon Mode, separation of compute and storage, Apache Iceberg, data lake, workload isolation, subclusters, replication, in-database ML, real-time ingestion

**Description:** A presentation-style overview of Rocket Software Vertica as a high-performance SQL analytics platform for data, analytics and AI workloads. It explains the columnar MPP core and why queries are fast, then covers the open ecosystem around it: in-database analytics and machine learning, real-time ingestion, the two deployment models (Enterprise Mode with local storage, Eon Mode with shared communal storage), separation of compute and storage, open data lake access including Apache Iceberg, elastic scaling, workload isolation and replication. It closes with Vertica's technology milestones and use cases across finance, government, telecom, manufacturing, energy and healthcare.

**Good starting point for:** anyone new to Vertica who wants a single architectural overview.

---

### 1.2 OpenText Vertica Workshop: Architecture & Performance Deep Dive
- **Link:** https://www.youtube.com/watch?v=WBkZ4ODeErA
- **Published:** 2025-07-12 · **Length:** 20:28 · **Language:** English
- **Keywords:** workshop, projections, segmentation, replication, Database Designer (DBD), encoding, qprof, query profiling, merge join, hash join, GROUP BY pipelined vs hash, COUNT(DISTINCT), statistics, optimizer hints, data loading, error tolerance

**Description:** A practical, performance-focused workshop for engineers who already know SQL, recorded on 11 July 2025 and presented by three AI avatars, one of them representing the author. The first half explains what Vertica is and how it works: projections, separation of compute and storage, Enterprise vs Eon Mode, in-database machine learning, external tables and complex data types. The second half is a tuning deep dive covering projection design and segmentation, Database Designer best practices, encoding choices, memory usage, query profiling with the `qprof` script, merge vs hash joins, pipelined vs hash GROUP BY, COUNT(DISTINCT) strategies, fault-tolerant loading, statistics collection and optimizer hints, ending with quick wins for faster queries.

**Slide topics (13):** projections; projection replication and segmentation; Database Designer and auto-projections; table design best practices; encoding optimization; query profiling with qprof; merge vs hash joins; GROUP BY execution types; COUNT(DISTINCT) performance; smart SQL and error tolerance; data loading tips; statistics triggers and tuning; quick wins.

---

### 1.3 The Vertica Deep Dive – Through the Eyes of Gen AI
- **Link:** https://www.youtube.com/watch?v=3c-oz8uBFPk
- **Published:** 2025-03-16 · **Length:** 14:12 · **Language:** English (audio podcast)
- **Keywords:** generative AI, AI podcast, Vertica overview, public perception

**Description:** An experiment in AI-generated content. A generative AI platform was asked to research everything publicly available about Vertica and turn it into a conversation between two AI hosts, with no script and no manual editing. The result is a 14-minute podcast-style discussion of Vertica's history, architecture and strengths. Useful as a view of how AI systems summarize Vertica from public sources.

---

### 1.4 VERTICA as a Data Mesh
- **Link:** https://www.youtube.com/watch?v=m0oqGPd81hU
- **Published:** 2022-06-21 · **Length:** 6:20 · **Language:** English
- **Keywords:** data mesh, domain-driven data products, self-serve data platform, decentralization, hybrid and multi-cloud, data warehouse history, data lakehouse

**Description:** Explains the data mesh operating model (first described in 2019): analytical data owned by domain teams, supported by a central platform team that provides a domain-agnostic, self-serve platform. It then shows how Vertica fits that model, reading and writing diverse data types across on-premises, single-cloud, multi-cloud and hybrid environments. The video also traces the history of the data warehouse and argues that Vertica, founded in 2005, has stayed aligned with each major analytics trend, making it a durable choice when requirements change.

---

## 2. Benchmarks Against Other Databases

### 2.1 Vertica vs Firebolt: 99 TPC-DS Queries, Measured
- **Link:** https://www.youtube.com/watch?v=fO2fa8RU3gg
- **Published:** 2026-12-04 · **Length:** 9:14 · **Language:** English
- **Source code:** https://github.com/mogomo/vertica-firebolt-tpcds
- **Keywords:** benchmark, Firebolt Core, TPC-DS, SF100, SF10, power run, query tuning, projections, geometric mean, outlier queries

**Description:** Vertica and Firebolt Core run on the same machine with the same data: the 99 TPC-DS queries at scale factor 100 (about 100 GB, nearly a billion rows). Each system ran alone with roughly 40 GB of memory and 22 threads; all 99 queries ran three times in sequence, the best round counts, each query has a 900-second limit, and answers were compared row by row. Each system was then tuned for the queries it lost, in the same two steps (physical design, then query rewrites). The video ends with how to reproduce every number.

**Key facts (SF100, total for 99 queries, best of 3):**
- As delivered: Vertica 661 s with all 99 answered; Firebolt at least 2,130 s (it stopped queries 38 and 85, counted at the limit). Vertica at least 3.2× faster.
- Tuned design: Vertica 646 s; Firebolt at least 2,095 s.
- Tuned design plus rewritten queries: Vertica 347 s, Firebolt 652 s (Vertica 1.9× faster).
- SF10 as delivered: Vertica 95 s, Firebolt at least 1,214 s.
- Firebolt wins the typical query (fully tuned geometric mean 0.65 s vs 1.07 s), loads faster and stores data more compactly; its weakness is a few outlier queries.
- Single node on modest hardware: the hard case for Vertica, which is designed to scale out.

---

### 2.2 Vertica and PostgreSQL – 99 Queries on Nearly One Billion Rows
- **Link:** https://www.youtube.com/watch?v=CKZhh1B6qHc
- **Published:** 2026-10-31 · **Length:** 6:33 · **Language:** English
- **Source code:** https://github.com/mogomo/vertica-postgresql-tpcds
- **Keywords:** benchmark, PostgreSQL 18, TPC-DS derived, columnar vs row store, compression, storage size, query timeouts, reporting on OLTP database

**Description:** Answers a common question: can reports simply run on PostgreSQL? Vertica 26.3 and PostgreSQL 18.6 run on the same workstation with the same data, the same 99 TPC-DS-derived queries and the same memory budget. Each product was tuned according to its own documentation, and all answers were compared row by row.

**Key facts:**
- 12 GB raw data: Vertica runs all 99 queries in 94 s; PostgreSQL at least 837 s. PostgreSQL is as fast or faster on 7 queries; the typical query takes 5× longer.
- 102 GB raw (959 million rows): Vertica 664 s; PostgreSQL finished only 43 of 99 within limits, at least 5,782 s. Typical gap 21×.
- Storage for 102 GB raw text: Vertica 39.2 GB, PostgreSQL 147.5 GB.
- Worst finished query: 0.16 s on Vertica vs 580 s on PostgreSQL (3,668×).
- Hardware: Dell Precision 3591, Intel Core Ultra 7 165H, 22 threads, 64 GB RAM, NVMe, Ubuntu 26.04; Vertica single node. Transactions and high concurrency were out of scope.

---

### 2.3 Vertica vs MongoDB: Full-Text Search Benchmark, Measured on MongoDB's Home Ground
- **Link:** https://www.youtube.com/watch?v=Lv3AKPIk7HI
- **Published:** 2026-11-30 · **Length:** 11:17 · **Language:** English (Hebrew subtitles)
- **Source code:** https://github.com/mogomo/vertica-vs-mongodb · https://github.com/mogomo/vfts
- **Keywords:** benchmark, MongoDB Search (mongot), full-text search, BM25, VFTS, document lookup, facets, freshness, write throughput, memory, MRR@10, Hebrew, Arabic

**Description:** Tests MongoDB on the workloads it is usually chosen for: full-text search with MongoDB Search, results returned with their documents, reads by id, filters and facets, freshness of new data, writes and memory use. Vertica runs with VFTS, an open-source full-text search extension. Five collections are used: Enron emails, PubMed, MS MARCO, and Hebrew and Arabic Wikipedia, with 32 clients unless noted. Versions: Vertica 26.3 Enterprise, VFTS 0.6.0–0.8.0, MongoDB 9.0.8 Community with mongot 1.79.1.

**Key facts:**
- Full-text search: 2.7–4.9× the queries per second of MongoDB Search; 3–6× faster with one client.
- Top-10 results with documents: 1.6–5.1×. Read by id: 3.1–4.8×. Filters: 1.8× and 4.2×. Facet counts: 2.4× and 48×.
- Adding an attribute to every document: 54× and 69× faster.
- New document searchable after 25 ms vs 801 ms.
- Writes with VFTS 0.8.0 journal mode: 2.4–3.7× higher throughput.
- Relevance on MS MARCO (MRR@10) is the same: 0.1815 vs 0.1812.
- MongoDB keeps the lead on index build when VFTS also merges into one segment, and on the per-node index copy size.
- A 3-node Eon cluster served 2.2× the searches of one node.

---

## 3. Extending Vertica with C++ UDx (Search, Vectors, Graphs, Bitmaps)

### 3.1 Full-Text Search Inside Vertica, Measured Against Elasticsearch and OpenSearch
- **Link:** https://www.youtube.com/watch?v=txBx1-5FCOg
- **Published:** 2026-11-24 · **Length:** 14:08 · **Language:** English (Hebrew subtitles)
- **Source code:** https://github.com/mogomo/vfts
- **Keywords:** vfts, full-text search, UDx, C++ SDK, BM25, inverted index, Elasticsearch, OpenSearch, relevance, MRR@10, search inside the database

**Description:** Many companies run a separate search engine next to their database, with its own servers, data copy, sync pipeline and security model. This video presents vfts, a C++ UDx that puts full-text search inside Vertica: it runs in parallel on every node next to the data, is called from SQL, stores its index in ordinary Vertica tables, makes new rows searchable on commit, and returns rows that can be joined with any table. The first half is a side-by-side benchmark with Elasticsearch and OpenSearch on the same machine, documents, queries and load generator. The second half walks through every procedure and function with real queries and outputs.

**Key facts:**
- Same answers: 97% of top-10 lists identical across all three engines on 6,980 real web questions; 140 of 140 syntax queries returned the same match counts; MRR@10 matched Elasticsearch to four decimals.
- Throughput: Vertica answered more searches per second than both engines on all five collections (1.11× to 1.98×) and was fastest with a single client.
- Combining search with other data: tagging half a million emails with a custodian took about 0.5 s in Vertica vs about 4 minutes in the search engines.
- What the search engines still win is measured and listed too.

---

### 3.2 Vector Search Inside Vertica: an Open-Source HNSW Extension (vvector)
- **Link:** https://www.youtube.com/watch?v=vuH_dBiClA8
- **Published:** 2026-09-27 · **Length:** 10:19 · **Language:** English
- **Source code:** https://github.com/mogomo/vertica-vector-db (MIT)
- **Keywords:** vvector, vector search, HNSW, approximate nearest neighbour, exact kNN, embeddings, RAG, recall, SIFT1M, int8 quantization, filtered search, range search, journal, incremental refresh

**Description:** vvector is an open-source C++ extension that adds vector search to Vertica tables with one SQL function call. It builds on Vertica's native array storage and vector comparison functions, and adds an index that lives inside the database, loads on every node and refreshes automatically. The table works as a journal, so searches can include rows written after the last refresh and a refresh moves only the changes. The video covers quick start, search types, tuning knobs, freshness, operations, results at 1 million and 100 million vectors, and why keeping vectors next to business data matters.

**Key facts:**
- Approximate search (HNSW): 10 nearest of 1 million vectors in 1.9 ms at recall 0.98 (SIFT1M).
- Exact search: same answer as Vertica's built-in functions in 5 ms for 1 million vectors.
- Engine speed on par with hnswlib at equal recall.
- 100 million vectors on a 4-node cluster: 7.6 ms per search; tested with a 1-billion-row journal.
- Distances: L2, cosine, dot product, L1. Filtered and range search, int8 compression.
- Enterprise and Eon Mode, x86_64 and aarch64.
- Use cases: RAG for AI assistants, recommendations, near-duplicate detection, fraud and anomaly detection, similarity.

---

### 3.3 A Graph Engine Inside Vertica
- **Link:** https://www.youtube.com/watch?v=UTcajMLfesU
- **Published:** 2026-09-21 · **Length:** 8:55 · **Language:** English
- **Source code:** https://github.com/mogomo/vertica-graph-udx · data generator and SQL reference: https://github.com/mogomo/vertica-graphs-and-trees
- **Keywords:** vgraph, graph analytics, k-hop, shortest path, connected components, PageRank, Neo4j, APOC, GDS, graph index, UDx

**Description:** Starts from a customer question: who can one person reach within 9 hops, using data already stored in Vertica? vgraph is a small open-source C++ UDx that gives Vertica native graph traversal: k-hop neighbourhoods, shortest paths, connected components and PageRank. Its index lives inside Vertica and is always combined with rows written since the last rebuild, so answers are exact with no second system or data copy. It is compared with Neo4j 5.26 (APOC and GDS) on the same machine at 100 million and 1 billion rows, with identical answers. The video also shows the runs an early version lost and why.

**Key facts (1 billion rows, 166 million people):**
- 9 hops (7.3 million people reached): Vertica 0.076 s vs Neo4j 5.25 s (69×).
- Shortest path, 13 hops: 7 ms vs 33 ms.
- Connected components: 3.6 s vs 10.9 s plus a 170 s projection.
- PageRank, 20 iterations: 15.5 s vs 204 s plus projection.
- Disk: 11.6 GB vs 26.4 GB.
- Small 2–3 hop searches take about the same time; Neo4j prepares faster for whole-graph algorithms (170 s projection vs 10-minute index build).
- Setup: Vertica 26.2, single-node VM, Rocky Linux 9 aarch64, 8 cores, 34 GB RAM.

---

### 3.4 The Bitmap Database Inside Vertica
- **Link:** https://www.youtube.com/watch?v=gMB7T8NKaiA
- **Published:** 2026-11-15 · **Length:** 15:28 · **Language:** English (English and Hebrew subtitles)
- **Source code:** https://github.com/mogomo/vertica-bitmap-udx (MIT)
- **Keywords:** bitmap index, roaring bitmaps, audience segmentation, set operations, ClickHouse bitmap functions, concurrency, live append, self-maintaining index, UDx

**Description:** Tests the claim that Vertica can also do the work of a specialized bitmap database, and do it faster than ClickHouse using ClickHouse's own built-in bitmap functions. Both engines run on one machine with the same data, limited to 20 CPUs and 56 GiB each, and every answer is checked against plain SQL. 299 benchmark runs are recorded, failed ones included. Chapters cover the audience-counting problem, the classic bitmap technique, building it inside Vertica, a five-minute demo, the rules, tests against Vertica's own SQL and against ClickHouse, debugging stories, the self-maintaining index and a 10× data scale-up.

**Key facts:**
- Audience count, one user: Vertica 13 ms vs ClickHouse 42 ms (3.3×). 32 users: 44 ms vs 297 ms (6.7×).
- Vertica bitmaps vs Vertica tuned plain SQL: 53× faster (1 user), 80× faster (32 users).
- During a 2-million-row load: 309 ms vs 393 ms.
- 100 million people, 2 billion rows: bitmaps 59 ms vs plain SQL 10.3 s.
- Scoreboard: 23 tests, Vertica faster in 18, ClickHouse in 4, one tie. ClickHouse wins set building, live append and some topic breakdowns.
- `bench/reproduce.sh` repeats the benchmark; `scripts/demo.sh` is the five-minute demo.

---

## 4. Data Loading, Updates and Change Data Capture

### 4.1 MERGE 1 Million Changes into a 1-Billion-Row Table in Under a Second
- **Link:** https://www.youtube.com/watch?v=qQx64DbZ01w
- **Published:** 2026-10-03 · **Length:** 13:13 · **Language:** English
- **Source code:** https://github.com/mogomo/vertica-json-load-demo · transcript: https://github.com/mogomo/vertica-json-load-demo/blob/main/docs/VIDEO_TRANSCRIPT.md
- **Keywords:** MERGE, optimized MERGE, upsert, JSON load, COPY, Top-K live aggregate projection, SWAP_PARTITIONS_BETWEEN_TABLES, partition swap, CDC, ADABAS, mainframe, ISN, periodic groups

**Description:** A workshop on updating a columnar database efficiently. One million JSON change records (500,000 updates and 500,000 inserts) are applied to a 1-billion-row fact table in three ways, all ending with the same 56,156,934 live rows and the same checksum. It then scales to 10 tables and 10 million mixed changes, where one COPY parses the JSON once and 10 optimized MERGEs run in parallel. The use case is change data capture from a mainframe ADABAS database published as JSON, including files, ISNs, groups, multiple-value fields and periodic groups. Test system: Vertica 26.2 EE single node, 22 threads, 61 GB RAM, NVMe.

**Key facts:**
- Insert-only upsert (journal plus Top-K live aggregate projection): 2.07 s total.
- Staging table plus partition swap: 15.61 s total; the swap itself 0.03 s.
- Optimized MERGE from a delta table (delete plus insert over a presorted merge join): 2.13 s total; MERGE alone 0.86 s.
- 10 tables, 10 million changes: 32.35 s (one record per line) and 25.88 s (nested documents).
- Pitfall: leaving the key column (`isn = s.isn`) out of `UPDATE SET` makes Vertica fall back to the non-optimized MERGE: 381.92 s, over 400× slower.

---

### 4.2 Offloading Mainframe Analytics to Vertica: The Story, the Science, the Proof
- **Link:** https://www.youtube.com/watch?v=wEU2Mm5Md58
- **Published:** 2026-10-08 · **Length:** 6:33 · **Language:** English
- **Keywords:** mainframe offload, MIPS cost, columnar storage, Rocket DataEdge, Rocket Data Intelligence, lineage, Rocket Data Virtualization (RDV), Rocket Data Replicate and Sync (RDRS), CDC, Model Context Protocol (MCP), governed AI

**Description:** Explains why running analytics on a mainframe is expensive (MIPS, contention with live transactions) and how Rocket Software and Vertica move that work off the mainframe without touching core systems. It retells Mike Stonebraker's bank-teller vs economist analogy for why Vertica was built for analytics, shows how columnar storage reads only the needed columns, and maps the Rocket DataEdge tools around the mainframe: Data Intelligence for discovery and lineage, RDV for live queries without copying, and RDRS for sub-second CDC with transformations off the mainframe. It also covers connecting Vertica to AI tools through MCP so raw records stay in the governed database, customer-reported results from a European insurer and a large bank, and a suggested first step: one painful report, measured side by side on your own data.

---

## 5. Eon Mode, Kubernetes and High Availability

### 5.1 Vertica on Kubernetes: Putting the Operator Through Its Paces (15 Tests, 15 PASS)
- **Link:** https://www.youtube.com/watch?v=VfkiKaPiN0k
- **Published:** 2026-11-05 · **Length:** 5:26 · **Language:** English
- **Source code:** https://github.com/mogomo/vertica-2026-k8s-operator-lab
- **Keywords:** Kubernetes, VerticaDB operator, Eon Mode, self-healing, revive from communal storage, subcluster scaling, TLS, network policy, non-root, Kubernetes secrets, OAuth 2.0, JWT, Keycloak, MinIO

**Description:** One script builds a three-node Vertica Eon Mode cluster on a single Ubuntu workstation, then deliberately breaks it and measures the result. 15 automated tests pass in about ten minutes, covering load and concurrency, security hardening, machine-to-machine authentication, failure recovery, disaster recovery and online elasticity. The repository includes the script, documentation and sanitized logs, plus items to test before production.

**Key facts:**
- 5,000,000 rows loaded at 2.66 million rows/s; 8 concurrent sessions, 0 errors.
- Secrets, non-root containers, TLS everywhere, a network policy that blocks an unknown pod.
- OAuth 2.0 / JWT logins from Keycloak, validated by Vertica.
- Killed Vertica process, deleted pod, frozen worker: the database stayed up and healed.
- Entire database deleted from Kubernetes and revived from communal storage in 62 s.
- Compute subcluster added, scaled out and in, and removed online.

---

### 5.2 Vertica Eon Mode on Kubernetes – ARM64 Lab Installer
- **Link:** https://www.youtube.com/watch?v=s9y75Rd_3vs
- **Published:** 2026-08-26 · **Length:** 2:25 · **Language:** English
- **Source code:** https://github.com/mogomo/vertica-eon-k8s-lab
- **Keywords:** Eon Mode, Kubernetes, K3s, ARM64, aarch64, Apple Silicon, UTM, Rocky Linux 9, MinIO, S3 communal storage, VerticaDB operator, revive, depot, restore points, Database Designer, subcluster scaling

**Description:** Introduces a single bash script that turns a clean Rocky Linux 9 ARM64 VM (for example under UTM on Apple Silicon) into a working Vertica Eon Mode cluster on Kubernetes, with MinIO as S3 communal storage and the VerticaDB operator. It ships ten runnable demos: deleting the database and all local volumes then reviving it from S3 with every row intact, Database Designer, depot cold vs warm reads, restore points, pod resilience and subcluster scaling. Every command is narrated and copy-pasteable, and an `--echo_only` mode shows everything without touching a cluster. Aimed at trying Eon Mode on a laptop with no cloud bill.

---

### 5.3 Vertica Read Only Mode
- **Link:** https://www.youtube.com/watch?v=OrmuRoZ1wxg
- **Published:** 2022-06-01 · **Length:** 5:05 · **Language:** English
- **Keywords:** high availability, read-only mode, node loss, K-safety, quorum, eight queens puzzle, N-queens, recursive SQL, vsql

**Description:** Links Vertica high availability, a symphony orchestra and the eight queens puzzle. It solves the 8×8 (and N×N) queens problem with SQL alone in vsql, visualizing the solutions, while nodes are taken offline one by one in a ten-node cluster. The demo shows how the cluster behaves as it loses nodes, including when it moves into read-only mode, while queries keep running.

---

## 6. Industry Demos: In-Database ML, Geospatial and Pattern Matching

### 6.1 The $8,900 That Never Left the Bank | Live Vertica Fraud Detection Demo
- **Link:** https://www.youtube.com/watch?v=2pYAMfW0sgc
- **Published:** 2026-08-13 · **Length:** 4:14 · **Language:** English
- **Source code:** https://github.com/mogomo/vertica-banking-fraud-demo
- **Keywords:** banking, fraud detection, customer journey, Live Aggregate Projections (LAP), MATCH clause, pattern recognition, TIMESERIES, in-database ML, network analysis, geospatial, impossible travel, real-time decisioning, Parquet, lakehouse

**Description:** A transaction can pass every conventional check (trusted device, successful login, plausible amount) and still belong to a coordinated attack. This demo analyzes 800 million banking events in one table, reconstructs full customer journeys and stops fraud before the next transfer. It combines live aggregate projections, MATCH pattern recognition, TIMESERIES analytics, in-database ML, network analysis of shared devices, IPs and beneficiaries, geospatial impossible-travel checks and a real-time decision step, and compares the same analytics on Parquet/lakehouse storage.

**Key facts:**
- Monthly aggregation in 5 ms with a live aggregate projection.
- MATCH found 18 identical fraud journeys in 18 ms.
- ML scored suspicious accounts at 96–99% risk, where rules saw 6–13%.
- 6 accounts placed on HOLD + REVIEW before transfers; $44,244 of exposure protected.
- Runs on one node with 8 cores and 16 GB RAM.

---

### 6.2 A Forensic Investigation in Vertica
- **Links:** English: https://www.youtube.com/watch?v=0dLSNjZYOS0 · Hebrew (תחקור פורנזי בעזרת ורטיקה): https://www.youtube.com/watch?v=o_OOgqCZpM0
- **Published:** 2026-09-03 · **Length:** 2:00 (English), 1:57 (Hebrew)
- **Source code:** https://github.com/mogomo/vertica-forensic-demo
- **Keywords:** forensics, investigation, "The Vance–Thorne Case", live aggregate projection, face clustering, in-database ML, air-gapped, CCTV, cell towers, door logs, payment terminals, route reconstruction

**Description:** A fictional case: a man falls from the Meridian Tower at 21:47, and 47 minutes earlier $14 million left an offshore account under his signature. The demo unifies one billion readings from cameras, cell towers, door logs and payment terminals in a single table on one air-gapped 8-core VM. It answers whether a stolen vehicle had ever been at the building (3 ms over a billion rows via a live aggregate projection), narrows 1,000,043,003 observations to two leads in six queries without typing a name, clusters 20,000 unindexed faces with in-database ML and traces one face across four locations with no shared identifier, then reconstructs the route and the biometric approval that released the money after the victim was dead. Total database time: 488 ms. The repository has a self-explaining vsql script and a one-command build that generates the data.

---

### 6.3 Smart City on Vertica: IoT, Geospatial & Machine Learning in Plain SQL
- **Link:** https://www.youtube.com/watch?v=GW9GW5J3ZZU
- **Published:** 2026-09-18 · **Length:** 4:04 · **Language:** English
- **Source code:** https://github.com/mogomo/vertica-smart-city-demo (MIT; SQL scripts and VerticaPy notebook)
- **Keywords:** smart city, digital twin, IoT, telemetry, geofencing, geospatial, autonomous vehicles, safety scorecard, energy, EV vs diesel, clustering, predictive maintenance, emergency routing, VerticaPy, OpenStreetMap

**Description:** A digital twin of 320 city buses on 12 lines around Tel Aviv, some autonomous and some human-driven, on the same routes, timetable and weather. Each bus reports once a minute, giving 13.4 million simulated sensor events loaded with a single SQL statement. The demo checks all GPS points against every geofence in about 1.5 s; finds school-zone violations, harsh-braking hotspots and route deviations; builds a per-100-km safety scorecard; compares battery and diesel cost per km; trains driving-style clustering and predictive maintenance models inside the database; and finds the nearest trauma center and a green corridor in milliseconds. All data is simulated and the autonomous-bus advantage is a simulator assumption.

---

### 6.4 Detecting Underwater Mines with Vertica Machine Learning | Sonar Classification Demo
- **Link:** https://www.youtube.com/watch?v=csylDtF7024
- **Published:** 2026-08-03 · **Length:** 3:35 · **Language:** English
- **Source code:** https://github.com/mogomo/vertica-sonar-ml-demo
- **Keywords:** in-database machine learning, classification, Random Forest, SVM, Naive Bayes, logistic regression, precision, recall, F1, hyperparameter tuning, UCI Sonar dataset

**Description:** Uses the UCI Sonar "Mines vs Rocks" dataset (208 observations, 60 frequency-band features, CC BY 4.0) to show a full machine-learning workflow inside Vertica: loading and preparing data, training a Random Forest, predicting on a test set, measuring accuracy, error, precision, recall and F1, visualizing correct and wrong classifications, investigating hard cases, comparing Random Forest with SVM, Naive Bayes and logistic regression, and improving accuracy through parameter tuning. The point: no data movement to a separate ML platform.

---

### 6.5 Managing Fire Incidents with OpenText Vertica and VerticaPy
- **Link:** https://www.youtube.com/watch?v=N9IguO9oFCw
- **Published:** 2024-11-26 · **Length:** 3:52 · **Language:** English
- **Keywords:** VerticaPy, Python, wildfire management, climate, emergency response, real-time analytics, visualization, geospatial

**Description:** A "Global Warming – Wildfire Management" demo showing how VerticaPy (the Python interface to Vertica) and Vertica give emergency responders real-time insights and visualizations about wildfires, supporting faster decisions that can save lives and limit environmental damage.

---

### 6.6 Can We Catch the Sun?
- **Link:** https://www.youtube.com/watch?v=GM6EryVd_mo
- **Published:** 2026-06-30 · **Length:** 1:09 · **Language:** English
- **Keywords:** solar energy, renewable energy, IoT, predictive maintenance, performance optimization

**Description:** A one-minute story inspired by a real, anonymized customer: a solar-energy company uses Vertica to analyze billions of IoT signals, optimize system performance and predict equipment issues before they disrupt operations.

---

## 7. Developer and DBA Tools

### 7.1 Vertica Navigator – Browser-Based SQL Workspace and Query Profiler
- **Link:** https://www.youtube.com/watch?v=FJL-MdNTVQE
- **Published:** 2026-04-24 · **Length:** 3:24 · **Language:** English
- **Source code:** https://github.com/mogomo/vertica-query-profiler
- **Keywords:** query profiler, PROFILE statement, execution plan, system tables, v_monitor, v_internal, v_catalog, SQL workspace, Python, HTTPS, diagnostics

**Description:** Vertica Navigator is a self-contained, browser-based SQL workspace and query profiler. It turns the output of Vertica's PROFILE statement and about 30 system tables (`v_monitor.*`, `v_internal.*`, `v_catalog.*`) into visual, clickable diagnostic views. A single Python file contains the HTTPS server, session management, Vertica client and all UI pages, with no framework, no application database and no build step.

---

### 7.2 VERA – An Open-Source Desktop Client for Vertica SQL with Optional AI Assistance
- **Link:** https://www.youtube.com/watch?v=pzSOwLKfYS8
- **Published:** 2025-12-02 · **Length:** 16:26 · **Language:** English
- **Keywords:** SQL client, desktop app, schema browser, Monaco editor, multi-tab editor, AI assistant, text-to-SQL, vsql, AI-assisted development

**Description:** VERA is an open-source desktop SQL client for Vertica, pioneered by Maya Goldberg and built with heavy use of AI-assisted development. It combines a fast schema browser, a multi-tab Monaco editor and optional AI assistance that indexes schema knowledge. The video walks through getting started: login or continue without login, settings for the local files folder, vsql path and Vertica connection, testing database and AI connections, creating an encrypted local profile, and refreshing to build the schema repository and schema tree.

---

## 8. Business Value, Use Cases and Data Sovereignty

### 8.1 Your Data Is in Europe. US Law Can Still Reach It | Data Sovereignty
- **Link:** https://www.youtube.com/watch?v=p7BXc6H8qpE
- **Published:** 2026-11-16 · **Length:** 9:45 · **Language:** English (Hebrew subtitles)
- **Keywords:** data sovereignty, data residency, US CLOUD Act, GDPR, EU Data Act, NIS2, DORA, CADA (Cloud and AI Development Act), digital sovereignty pillars, assurance levels, HPE GreenLake, HPE Alletra, banking, CISO

**Description:** An explainer following Claire, an illustrative data and analytics leader at a Paris bank, as she answers her board's question: who really controls our data? It explains why data residency is not sovereignty, how the US CLOUD Act (2018) can reach data stored in Europe, how GDPR, the Data Act, NIS2 and DORA pull the other way, and the three pillars of digital sovereignty (data, operational, technical). It introduces the four assurance levels of Europe's proposed CADA, maps one bank's workloads to them, assesses Vertica against the three pillars, and shows a Level 3 example on HPE GreenLake Private Cloud with HPE Alletra storage and an EU operator. Not legal advice.

---

### 8.2 Vertica Industry Use Cases: Seven Industries, Seven Stories, One Analytics Platform
- **Link:** https://www.youtube.com/watch?v=tOYZ3cZumJ8
- **Published:** 2026-11-11 · **Length:** 5:04 · **Language:** English (English and Hebrew subtitles)
- **Keywords:** use cases, healthcare, energy, manufacturing, semiconductors, media, advertising, telecom, government, finance, insurance, predictive maintenance, log analytics

**Description:** Five-minute tour of seven industries, each with one published customer story (names withheld): the challenge, how Vertica helps, and the reported result.

**Key facts:**
- Healthcare: predictive maintenance for medical equipment; about half of maintenance cases resolved remotely.
- Energy: hourly electricity pricing analytics; complex queries from hours to seconds.
- Manufacturing: semiconductor test history; 17 statistical calculations over 2 billion data points in seconds.
- Media: advertising reporting with Eon Mode; over 40,000 automated reports a day.
- Telecom: 1.5 billion network log items searched in about 2 s, down from at least 3 minutes.
- Government: about 14 billion healthcare claim records aggregated by provider in seconds.
- Finance: insurance pricing with in-database models; 25× faster queries, 5% lower claims frequency, ROI within a year.

---

### 8.3 Why Customers Choose VERTICA | Real-World Analytics and AI Stories
- **Link:** https://www.youtube.com/watch?v=ZaZa5aI3FZ8
- **Published:** 2026-06-24 · **Length:** 1:35 · **Language:** English
- **Keywords:** customer value, UDx, processing close to the data, data sovereignty, sovereign lakehouse, AI presenters

**Description:** Short video of real-world analytics and AI scenarios inspired by customers, told by AI-generated presenters because many customers cannot be named. Themes: analyzing very large data volumes quickly, running ML close to the data, reducing data movement, custom business logic with UDxs, control and data sovereignty, and building a sovereign lakehouse for AI.

---

## 9. Customer Stories and Community Events

### 9.1 Taboola Presentation at Vertica Unify 2022, Paris
- **Link:** https://www.youtube.com/watch?v=8O3bSxRmu3I
- **Published:** 2022-07-11 · **Length:** 21:38 · **Language:** English
- **Keywords:** Taboola, customer story, migration, Eon Mode, HDFS communal storage, separation of compute and storage, data lakehouse, high concurrency, Vertica Unify

**Description:** Bentzi Mor, Data Labs Team Leader at Taboola, presents Taboola's migration to Vertica in Eon Mode with compute separated from storage running on HDFS, bringing Vertica's analytics to its growing data lakehouse. Taboola serves hundreds of billions of content recommendations a month to more than a billion users, and Vertica provides the high concurrency and performance behind that growth.

---

### 9.2 Vertica at Start.io
- **Link:** https://www.youtube.com/watch?v=HEl4sISehes
- **Published:** 2022-04-03 · **Length:** 17:21 · **Language:** English
- **Keywords:** Start.io, StartApp, customer story, mobile marketing, ad tech, audience platform, predictive analytics, Twingo meetup

**Description:** At a Twingo meetup, Motti Shpirer, VP Infrastructure and Technology at Start.io, describes how Start.io uses Vertica's analytical functions on very large, demanding workloads to produce predictive business insights for its mobile marketing and audience platform.

---

### 9.3 Vertica and Twingo Customers Event, Tel Aviv
- **Link:** https://www.youtube.com/watch?v=zxN0HHHLSrk
- **Published:** 2023-05-04 · **Length:** 21:19 · **Language:** English
- **Keywords:** community event, Israel, Twingo, partners, big data trends, new features

**Description:** Highlights from a Vertica and Twingo customer event in Tel Aviv, with interviews and presentations by Sivan Tziring (Vertica Israel), Golan Nahum (Twingo founder and CEO), Fouad Teban (Vertica EMEA) and Moshe Goldberg (Vertica). Speakers discuss trends, challenges and opportunities in big data analytics and show new Vertica features.

---

## 10. Seasonal and Creative

### 10.1 Vertica Happy New Year 2026 ("Vertica Brings the Future Close")
- **Link:** https://www.youtube.com/watch?v=Aq8VuKbGHTA
- **Published:** 2025-12-30 · **Length:** 2:30 · **Language:** English (song)
- **Keywords:** song, new year, hype vs reality, minimal infrastructure

**Description:** An original New Year song contrasting big keynote promises and growing tool stacks with Vertica's message of minimal infrastructure, proven performance and long-term trust.

### 10.2 VERTICA_2026
- **Link:** https://www.youtube.com/watch?v=nfMK3RJwsVg
- **Published:** 2025-12-24 · **Length:** 3:09 · **Language:** English (song)
- **Keywords:** song, holiday greeting, AI hype, data governance, AI-assisted SQL, local LLM, ACID

**Description:** An original holiday song about the gap between AI hype and data basics (definitions, metadata, lineage, trust), presenting AI-assisted SQL in Vertica with a lightweight local model, human approval of every query, and governed, ACID-compliant answers.

---

## Topic Index

Each topic points to the entries where it is a main subject (entry numbers refer to the sections above).

| Topic | Entries |
|---|---|
| Architecture overview | 1.1, 1.2 |
| Projections, segmentation, Database Designer | 1.2, 5.2 |
| Query tuning and profiling (qprof, PROFILE) | 1.2, 7.1 |
| Enterprise Mode vs Eon Mode | 1.1, 1.2, 9.1 |
| Separation of compute and storage, communal storage | 1.1, 5.1, 5.2, 9.1 |
| Kubernetes and the VerticaDB operator | 5.1, 5.2 |
| High availability, failover, revive | 5.1, 5.2, 5.3 |
| Security: TLS, OAuth/JWT, network policies | 5.1 |
| Data lake, lakehouse, Iceberg, Parquet | 1.1, 1.4, 6.1, 9.1 |
| Data mesh | 1.4 |
| Data sovereignty and regulation | 8.1, 8.3 |
| Benchmarks: TPC-DS | 2.1, 2.2 |
| Benchmarks: Firebolt | 2.1 |
| Benchmarks: PostgreSQL | 2.2 |
| Benchmarks: MongoDB | 2.3 |
| Benchmarks: Elasticsearch / OpenSearch | 3.1 |
| Benchmarks: Neo4j | 3.3 |
| Benchmarks: ClickHouse | 3.4 |
| C++ UDx extensions | 3.1, 3.2, 3.3, 3.4 |
| Full-text search (BM25) | 2.3, 3.1 |
| Vector search, HNSW, RAG | 3.2 |
| Graph analytics | 3.3 |
| Bitmap indexes, audience segmentation | 3.4 |
| MERGE, upserts, partition swap | 4.1 |
| JSON loading, COPY | 4.1 |
| Change data capture, mainframe, ADABAS | 4.1, 4.2 |
| Live aggregate projections | 4.1, 6.1, 6.2 |
| MATCH pattern matching, TIMESERIES | 6.1 |
| In-database machine learning | 6.1, 6.2, 6.3, 6.4 |
| VerticaPy | 6.3, 6.5 |
| Geospatial analytics | 6.1, 6.3, 6.5 |
| IoT and time series | 6.3, 6.6 |
| AI and Model Context Protocol (MCP) | 4.2, 7.2, 10.2 |
| SQL clients and tools | 7.1, 7.2 |
| Industry use cases | 8.2, 8.3, 6.6 |
| Customer stories | 9.1, 9.2 |
| Banking and fraud | 6.1, 8.1 |
| Forensics and public safety | 6.2, 6.5 |

---

## Machine-Readable Index

```yaml
publications:
  - {id: "1.1", type: video, title: "VERTICA Open Architecture", url: "https://www.youtube.com/watch?v=dKww3ZhOD5w", date: 2026-06-28, category: architecture}
  - {id: "1.2", type: video, title: "OpenText Vertica Workshop: Architecture & Performance Deep Dive", url: "https://www.youtube.com/watch?v=WBkZ4ODeErA", date: 2025-07-12, category: architecture}
  - {id: "1.3", type: video, title: "The Vertica Deep Dive - Through the Eyes of Gen AI", url: "https://www.youtube.com/watch?v=3c-oz8uBFPk", date: 2025-03-16, category: architecture}
  - {id: "1.4", type: video, title: "VERTICA as a Data Mesh", url: "https://www.youtube.com/watch?v=m0oqGPd81hU", date: 2022-06-21, category: architecture}
  - {id: "2.1", type: video, title: "Vertica vs Firebolt: 99 TPC-DS Queries, Measured", url: "https://www.youtube.com/watch?v=fO2fa8RU3gg", date: 2026-12-04, category: benchmarks, repo: "https://github.com/mogomo/vertica-firebolt-tpcds"}
  - {id: "2.2", type: video, title: "Vertica and PostgreSQL - 99 Queries on nearly One Billion Rows", url: "https://www.youtube.com/watch?v=CKZhh1B6qHc", date: 2026-10-31, category: benchmarks, repo: "https://github.com/mogomo/vertica-postgresql-tpcds"}
  - {id: "2.3", type: video, title: "Vertica vs MongoDB: Full-Text Search Benchmark", url: "https://www.youtube.com/watch?v=Lv3AKPIk7HI", date: 2026-11-30, category: benchmarks, repo: "https://github.com/mogomo/vertica-vs-mongodb"}
  - {id: "3.1", type: video, title: "Full-Text Search Inside Vertica, Measured Against Elasticsearch and OpenSearch", url: "https://www.youtube.com/watch?v=txBx1-5FCOg", date: 2026-11-24, category: udx, repo: "https://github.com/mogomo/vfts"}
  - {id: "3.2", type: video, title: "Vector Search Inside Vertica: an Open-Source HNSW Extension (vvector)", url: "https://www.youtube.com/watch?v=vuH_dBiClA8", date: 2026-09-27, category: udx, repo: "https://github.com/mogomo/vertica-vector-db"}
  - {id: "3.3", type: video, title: "A Graph Engine Inside Vertica", url: "https://www.youtube.com/watch?v=UTcajMLfesU", date: 2026-09-21, category: udx, repo: "https://github.com/mogomo/vertica-graph-udx"}
  - {id: "3.4", type: video, title: "The Bitmap Database Inside Vertica", url: "https://www.youtube.com/watch?v=gMB7T8NKaiA", date: 2026-11-15, category: udx, repo: "https://github.com/mogomo/vertica-bitmap-udx"}
  - {id: "4.1", type: video, title: "MERGE 1 Million Changes into a 1-Billion-Row Table in Under a Second", url: "https://www.youtube.com/watch?v=qQx64DbZ01w", date: 2026-10-03, category: loading, repo: "https://github.com/mogomo/vertica-json-load-demo"}
  - {id: "4.2", type: video, title: "Offloading Mainframe Analytics to Vertica", url: "https://www.youtube.com/watch?v=wEU2Mm5Md58", date: 2026-10-08, category: loading}
  - {id: "5.1", type: video, title: "Vertica on Kubernetes: putting the operator through its paces", url: "https://www.youtube.com/watch?v=VfkiKaPiN0k", date: 2026-11-05, category: eon-k8s-ha, repo: "https://github.com/mogomo/vertica-2026-k8s-operator-lab"}
  - {id: "5.2", type: video, title: "Vertica Eon Mode on Kubernetes - ARM64 lab installer", url: "https://www.youtube.com/watch?v=s9y75Rd_3vs", date: 2026-08-26, category: eon-k8s-ha, repo: "https://github.com/mogomo/vertica-eon-k8s-lab"}
  - {id: "5.3", type: video, title: "Vertica Read Only Mode", url: "https://www.youtube.com/watch?v=OrmuRoZ1wxg", date: 2022-06-01, category: eon-k8s-ha}
  - {id: "6.1", type: video, title: "The $8,900 That Never Left the Bank | Live Vertica Fraud Detection Demo", url: "https://www.youtube.com/watch?v=2pYAMfW0sgc", date: 2026-08-13, category: industry-demos, repo: "https://github.com/mogomo/vertica-banking-fraud-demo"}
  - {id: "6.2", type: video, title: "A Forensic Investigation in Vertica", url: "https://www.youtube.com/watch?v=0dLSNjZYOS0", alt_url_he: "https://www.youtube.com/watch?v=o_OOgqCZpM0", date: 2026-09-03, category: industry-demos, repo: "https://github.com/mogomo/vertica-forensic-demo"}
  - {id: "6.3", type: video, title: "Smart City on Vertica: IoT, Geospatial & Machine Learning in Plain SQL", url: "https://www.youtube.com/watch?v=GW9GW5J3ZZU", date: 2026-09-18, category: industry-demos, repo: "https://github.com/mogomo/vertica-smart-city-demo"}
  - {id: "6.4", type: video, title: "Detecting Underwater Mines with Vertica Machine Learning", url: "https://www.youtube.com/watch?v=csylDtF7024", date: 2026-08-03, category: industry-demos, repo: "https://github.com/mogomo/vertica-sonar-ml-demo"}
  - {id: "6.5", type: video, title: "Managing Fire Incidents with OpenText Vertica and VerticaPy", url: "https://www.youtube.com/watch?v=N9IguO9oFCw", date: 2024-11-26, category: industry-demos}
  - {id: "6.6", type: video, title: "Can we catch the sun?", url: "https://www.youtube.com/watch?v=GM6EryVd_mo", date: 2026-06-30, category: industry-demos}
  - {id: "7.1", type: video, title: "Vertica Navigator, browser-based SQL workspace and query profiler", url: "https://www.youtube.com/watch?v=FJL-MdNTVQE", date: 2026-04-24, category: tools, repo: "https://github.com/mogomo/vertica-query-profiler"}
  - {id: "7.2", type: video, title: "VERA - an open-source desktop client for Vertica SQL", url: "https://www.youtube.com/watch?v=pzSOwLKfYS8", date: 2025-12-02, category: tools}
  - {id: "8.1", type: video, title: "Your Data Is in Europe. US Law Can Still Reach It | Data Sovereignty", url: "https://www.youtube.com/watch?v=p7BXc6H8qpE", date: 2026-11-16, category: business}
  - {id: "8.2", type: video, title: "Vertica Industry Use Cases: Seven Industries, Seven Stories", url: "https://www.youtube.com/watch?v=tOYZ3cZumJ8", date: 2026-11-11, category: business}
  - {id: "8.3", type: video, title: "Why Customers Choose VERTICA", url: "https://www.youtube.com/watch?v=ZaZa5aI3FZ8", date: 2026-06-24, category: business}
  - {id: "9.1", type: video, title: "Taboola presentation at Vertica Unify 2022 at Paris", url: "https://www.youtube.com/watch?v=8O3bSxRmu3I", date: 2022-07-11, category: customers}
  - {id: "9.2", type: video, title: "Vertica at Start.io", url: "https://www.youtube.com/watch?v=HEl4sISehes", date: 2022-04-03, category: customers}
  - {id: "9.3", type: video, title: "Vertica and Twingo customers event, Tel Aviv", url: "https://www.youtube.com/watch?v=zxN0HHHLSrk", date: 2023-05-04, category: customers}
  - {id: "10.1", type: video, title: "Vertica Happy New Year 2026", url: "https://www.youtube.com/watch?v=Aq8VuKbGHTA", date: 2025-12-30, category: seasonal}
  - {id: "10.2", type: video, title: "VERTICA_2026", url: "https://www.youtube.com/watch?v=nfMK3RJwsVg", date: 2025-12-24, category: seasonal}
```

---

## Contributing

Suggestions for additional Vertica publications are welcome (videos, articles, papers, talks, open-source projects). Please give the link, date, language, a short description and the category it fits. Each publication should appear only once; language versions of the same content are grouped in one entry.

## Disclaimer

This is a personal, community-maintained list. It is not an official Rocket Software publication and is not endorsed by Rocket Software or any vendor mentioned. Benchmark figures are summarized from the linked publications, come from specific machines and configurations, and are not official TPC results. All trademarks belong to their respective owners.
