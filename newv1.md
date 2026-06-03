<h4>1. You have a table in Azure SQL Database that stores sales transactions. The application requires fast query performance for filtering transactions by date and product ID. Which indexing strategy should you implement to optimize these queries?</h4>
<ol type="a">
  <li>Create a clustered index on the sales transaction ID.</li> 
  <li>Create non-clustered indexes on the date and product ID columns.</li> 
  <li>Create a full-text index on the transaction details column.</li> 
  <li>Create a columnstore index on the date and product ID columns.</li> 
</ol>
<details>
  <summary>Show Answer</summary>
  <p><b>Correct Answer:</b> b</p>
  <p>Non-clustered indexes on columns frequently used in queries (date and product ID) improve query performance by enabling quick lookups. Clustered index on sales transaction ID may not benefit queries filtering on date/product ID. Full-text index is for string searches and not applicable here. Columnstore indexes are optimized for analytics, not high transactional queries filtering by specific columns.</p> 
</details>

<h4>2. You want to restrict a user's ability to execute SELECT queries on sensitive data columns in a SQL Server database. Which feature allows you to secure data at column-level without denying access to the entire table?</h4>
<ol type="a">
  <li>Row-Level Security</li>
  <li>Dynamic Data Masking</li>
  <li>Transparent Data Encryption</li>
  <li>Always Encrypted</li>
</ol>
<details>
  <summary>Show Answer</summary>
  <p><b>Correct Answer:</b> b</p>
  <p>Dynamic Data Masking restricts sensitive data exposure by masking data in query results based on user privileges. It provides column-level security. Row-Level Security limits access at the row level. Transparent Data Encryption encrypts data at rest, not during querying. Always Encrypted protects data in transit and at rest but requires client-side changes.</p> 
</details>

<h4>3. You need to write a stored procedure that retrieves all customers who placed orders after a specific date. Which of the following should you use to implement this?</h4>
<ol type="a">
  <li>Scalar function</li>
  <li>Table-valued function</li>
  <li>Stored procedure with input parameter</li>
  <li>Trigger</li>
</ol>
<details>
  <summary>Show Answer</summary>
  <p><b>Correct Answer:</b> c</p>
  <p>A stored procedure with input parameters suits querying with dynamic values like dates. Scalar functions return single values, not result sets. Table-valued functions can return sets but are less flexible than stored procedures for this use case. Triggers execute on data modifications and are not designed for ad hoc querying.</p>
</details>

<h4>4. You need to ingest data from multiple on-premises SQL Server databases into an Azure Synapse Analytics dedicated SQL pool. Which service should you use to orchestrate and automate this data movement?</h4>
<ol type="a">
  <li>Azure Data Factory</li>
  <li>Azure Logic Apps</li>
  <li>Azure Event Grid</li>
  <li>Azure Stream Analytics</li>
</ol>
<details>
  <summary>Show Answer</summary>
  <p><b>Correct Answer:</b> a</p>
  <p>Azure Data Factory is designed to create data pipelines for ETL/ELT processes, supporting ingestion from on-premises databases to Azure analytics services. Logic Apps automate workflows but are not specialized for bulk data ingestion. Event Grid is for event-based messaging. Stream Analytics processes real-time streaming data, not batch ingestion.</p>
</details>

<h4>5. Your company requires a high availability solution for an Azure SQL Database with automatic failover and minimal data loss. Which technology should you use?</h4>
<ol type="a">
  <li>Active geo-replication</li>
  <li>Azure Backup</li>
  <li>SQL Server Always On Failover Cluster Instances</li>
  <li>Transaction log shipping</li>
</ol>
<details>
  <summary>Show Answer</summary>
  <p><b>Correct Answer:</b> a</p>
  <p>Active geo-replication for Azure SQL Database provides readable secondary databases across regions with automatic failover and near real-time replication. Azure Backup cannot provide automatic failover. Failover cluster instances require VMs and are mainly for on-premises or IaaS. Log shipping involves manual failover and is not supported in Azure SQL Database.</p>
</details>
