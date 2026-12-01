# Pre-class brief

![hero-pic](./assets/unit-2-8-out-of-core-computation.png)

### Where are we?

FreshCart's data science team asks you to process the full 3-year order history — 50 million rows. You try loading it into pandas and your laptop kernel crashes. The data simply doesn't fit in RAM. You need tools that can process datasets larger than your machine's memory without requiring a distributed cluster.

### Why this matters

This is the bridge between single-machine processing (**Module 1**'s pandas) and distributed processing (**Lesson 2.9**'s Spark). Not every problem needs a Spark cluster — many "big" datasets (1–50 GB) can be handled on a single machine with the right tools. Polars and DuckDB are increasingly the tools of choice for this "medium data" sweet spot, and they're dramatically faster than pandas even for datasets that *do* fit in memory. Understanding lazy evaluation here also prepares you conceptually for Spark.

### Key concepts

**Lazy Evaluation** — Instead of loading the entire dataset into memory and then processing it, lazy evaluation builds a *query plan* first and executes it only when you call `.collect()`. With `streaming=True`, Polars processes the data in chunks that fit in memory. This is the same concept Spark uses at distributed scale.

**Polars vs Pandas** — Polars leverages Apache Arrow's columnar memory format and multi-threaded execution. The hands-on timing comparisons make the performance difference concrete. For FreshCart, switching a daily report from pandas to Polars might reduce runtime from 20 minutes to 2 minutes — with zero infrastructure changes.

**DuckDB as an Embedded Analytical Database** — DuckDB lets you write SQL queries directly against CSV and Parquet files without loading them into a separate database. It's "SQLite for analytics." An analyst can query a 10 GB Parquet file on their laptop using familiar SQL, without needing access to BigQuery.


**Watch [Out of Core Computation Intro Video](https://youtu.be/RSE6P7yh71M)**

📄 [View lesson 2.8 interactive page](https://su-ntu-ctp.github.io/5m-data-2.8-out-of-core-computation/)


<img width="761" height="295" alt="image" src="https://github.com/user-attachments/assets/4572844a-9ce4-4510-ab02-36e6021e83f7" />


<img width="753" height="236" alt="image" src="https://github.com/user-attachments/assets/e7a71c1b-8da4-4d53-9c36-0dd1b374867c" />

<img width="761" height="296" alt="image" src="https://github.com/user-attachments/assets/ad79969a-e1ef-41e8-8c0e-dcbf04b0ff87" />

<img width="698" height="388" alt="image" src="https://github.com/user-attachments/assets/e5e9d421-ac54-4552-8d97-89cc3cf20bd2" />

<img width="674" height="359" alt="image" src="https://github.com/user-attachments/assets/1301dcbd-19a4-44cb-8029-effbaa48ad9b" />

<img width="667" height="332" alt="image" src="https://github.com/user-attachments/assets/c1af5f12-cc94-4112-ad35-e16ba39435dd" />

<img width="642" height="359" alt="image" src="https://github.com/user-attachments/assets/286e4669-2a5e-4300-adea-747bfb74cafd" />

<img width="656" height="350" alt="image" src="https://github.com/user-attachments/assets/8c96a17e-308f-4cd3-8ec2-9d99d3d51a9f" />





