<html>
<body>
<!--StartFragment--><html><head></head><body><p>Perfect 👌 Sana — I’ll teach you <strong>Advanced SQL Querying in Azure SQL Database</strong> like a real production DBA + performance tuning expert.</p><p>Since you're already learning performance tuning and Azure SQL topics, I’ll go deep and practical — not just theory.</p><hr><h1>🚀 Advanced SQL Querying in Azure SQL Database</h1><p>We’ll cover:</p><ol><li><p>Advanced JOINs</p></li><li><p>Window Functions (MOST IMPORTANT 🔥)</p></li><li><p>CTEs (Recursive + Non-recursive)</p></li><li><p>Subqueries (Correlated vs Non-correlated)</p></li><li><p>APPLY (CROSS APPLY / OUTER APPLY)</p></li><li><p>Index-aware Query Writing</p></li><li><p>Performance Optimization Techniques</p></li><li><p>Query Execution Plan Reading</p></li><li><p>Advanced Aggregation (GROUPING SETS, ROLLUP, CUBE)</p></li><li><p>Real-world Practice Scenarios</p></li></ol><hr><h1>1️⃣ Advanced JOIN Techniques</h1><h2>Types of JOINs</h2><ul><li><p>INNER JOIN</p></li><li><p>LEFT JOIN</p></li><li><p>RIGHT JOIN</p></li><li><p>FULL JOIN</p></li><li><p>SELF JOIN</p></li><li><p>CROSS JOIN</p></li></ul><h2>🔥 Advanced Concept: Anti Join</h2><h3>Find customers who NEVER placed an order</h3><pre><code class="language-sql">SELECT c.CustomerId, c.Name
FROM Customers c
LEFT JOIN Orders o ON c.CustomerId = o.CustomerId
WHERE o.CustomerId IS NULL;
</code></pre><p>Better performance method:</p><pre><code class="language-sql">SELECT CustomerId, Name
FROM Customers c
WHERE NOT EXISTS (
    SELECT 1 
    FROM Orders o
    WHERE o.CustomerId = c.CustomerId
);
</code></pre><p>👉 <code inline="">NOT EXISTS</code> is usually faster than <code inline="">NOT IN</code>.</p><hr><h1>2️⃣ Window Functions (VERY IMPORTANT IN REAL PROJECTS)</h1><p>These do calculations without collapsing rows.</p><h2>ROW_NUMBER()</h2><pre><code class="language-sql">SELECT 
    EmployeeId,
    DepartmentId,
    Salary,
    ROW_NUMBER() OVER(PARTITION BY DepartmentId ORDER BY Salary DESC) AS RankInDept
FROM Employees;
</code></pre><h3>Use Case:</h3><p>Top 3 highest salaries per department:</p><pre><code class="language-sql">WITH RankedEmployees AS (
    SELECT *,
           ROW_NUMBER() OVER(PARTITION BY DepartmentId ORDER BY Salary DESC) AS rn
    FROM Employees
)
SELECT *
FROM RankedEmployees
WHERE rn &lt;= 3;
</code></pre><hr><h2>RANK() vs DENSE_RANK()</h2>
Function | Skips Rank?
-- | --
RANK() | Yes
DENSE_RANK() | No

<hr><h2>Running Total</h2><pre><code class="language-sql">SELECT 
    OrderDate,
    SUM(Amount) OVER(ORDER BY OrderDate ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS RunningTotal
FROM Orders;
</code></pre><p>🔥 This is heavily used in finance dashboards.</p><hr><h1>3️⃣ CTE (Common Table Expression)</h1><h2>Basic CTE</h2><pre><code class="language-sql">WITH HighSalary AS (
    SELECT * FROM Employees WHERE Salary &gt; 80000
)
SELECT * FROM HighSalary;
</code></pre><hr><h2>Recursive CTE (Hierarchy)</h2><p>Example: Employee Manager hierarchy</p><pre><code class="language-sql">WITH EmployeeHierarchy AS (
    SELECT EmployeeId, ManagerId, Name, 0 AS Level
    FROM Employees
    WHERE ManagerId IS NULL

    UNION ALL

    SELECT e.EmployeeId, e.ManagerId, e.Name, Level + 1
    FROM Employees e
    INNER JOIN EmployeeHierarchy eh
        ON e.ManagerId = eh.EmployeeId
)
SELECT * FROM EmployeeHierarchy;
</code></pre><p>🔥 Used for:</p><ul><li><p>Org charts</p></li><li><p>Category trees</p></li><li><p>Bill of materials</p></li></ul><hr><h1>4️⃣ Correlated Subquery (Advanced)</h1><pre><code class="language-sql">SELECT e.EmployeeId, e.Salary
FROM Employees e
WHERE Salary &gt; (
    SELECT AVG(Salary)
    FROM Employees
    WHERE DepartmentId = e.DepartmentId
);
</code></pre><p>👉 Runs per row. Can be expensive.</p><p>Better version using Window Function:</p><pre><code class="language-sql">SELECT *
FROM (
    SELECT *,
           AVG(Salary) OVER(PARTITION BY DepartmentId) AS DeptAvg
    FROM Employees
) t
WHERE Salary &gt; DeptAvg;
</code></pre><p>⚡ Window functions often perform better.</p><hr><h1>5️⃣ CROSS APPLY &amp; OUTER APPLY (Advanced Level 🔥)</h1><p>Used to join table with table-valued function or subquery.</p><h2>Example: Get Top 1 order per customer</h2><pre><code class="language-sql">SELECT c.CustomerId, o.OrderId, o.OrderDate
FROM Customers c
CROSS APPLY (
    SELECT TOP 1 *
    FROM Orders o
    WHERE o.CustomerId = c.CustomerId
    ORDER BY OrderDate DESC
) o;
</code></pre><p>👉 Very powerful and often faster than subqueries.</p><hr><h1>6️⃣ Advanced Aggregation</h1><h2>GROUPING SETS</h2><pre><code class="language-sql">SELECT DepartmentId, JobTitle, SUM(Salary)
FROM Employees
GROUP BY GROUPING SETS (
    (DepartmentId),
    (JobTitle),
    ()
);
</code></pre><hr><h2>ROLLUP</h2><pre><code class="language-sql">SELECT DepartmentId, SUM(Salary)
FROM Employees
GROUP BY ROLLUP(DepartmentId);
</code></pre><p>Used for:</p><ul><li><p>Power BI totals</p></li><li><p>Financial reporting</p></li></ul><hr><h1>7️⃣ Performance-Aware Query Writing in Azure SQL</h1><p>Since you're learning Azure SQL, this is critical:</p><h3>❌ Bad</h3><pre><code class="language-sql">WHERE YEAR(OrderDate) = 2025
</code></pre><p>👉 Causes index scan.</p><h3>✅ Good</h3><pre><code class="language-sql">WHERE OrderDate &gt;= '2025-01-01'
  AND OrderDate &lt; '2026-01-01'
</code></pre><p>👉 Allows index seek.</p><hr><h2>Avoid SELECT *</h2><p>Bad for:</p><ul><li><p>Performance</p></li><li><p>Network usage</p></li><li><p>Covering indexes</p></li></ul><hr><h1>8️⃣ Reading Execution Plans (Azure SQL)</h1><p>In:</p><ul><li><p>SQL Server Management Studio</p></li><li><p>Azure Data Studio</p></li><li><p>Azure Portal Query Editor</p></li></ul><p>Look for:</p><ul><li><p>Index Scan ❌</p></li><li><p>Index Seek ✅</p></li><li><p>Key Lookup ⚠</p></li><li><p>Hash Match</p></li><li><p>Sort (expensive)</p></li></ul><hr><h1>9️⃣ Index Optimization for Queries</h1><h2>Covering Index Example</h2><pre><code class="language-sql">CREATE INDEX IX_Orders_CustomerId_OrderDate
ON Orders(CustomerId, OrderDate)
INCLUDE (Amount);
</code></pre><p>Now this query becomes fast:</p><pre><code class="language-sql">SELECT CustomerId, OrderDate, Amount
FROM Orders
WHERE CustomerId = 100;
</code></pre><hr><h1>🔥 REAL-WORLD PRACTICE QUESTIONS</h1><p>Assume tables:</p><p>Customers(CustomerId, Name, City)<br>Orders(OrderId, CustomerId, OrderDate, Amount)<br>Employees(EmployeeId, DepartmentId, Salary)</p><hr><h2>🧠 Practice 1 (Intermediate)</h2><p>Find customers who placed more than 5 orders in last 6 months.</p><hr><h2>🧠 Practice 2 (Advanced)</h2><p>Find second highest salary per department.</p><hr><h2>🧠 Practice 3 (Performance)</h2><p>Rewrite this query efficiently:</p><pre><code class="language-sql">SELECT *
FROM Orders
WHERE MONTH(OrderDate) = 1;
</code></pre><hr><h2>🧠 Practice 4 (Window Function)</h2><p>Find running total of sales per customer ordered by date.</p><hr><h2>🧠 Practice 5 (Real Azure Scenario)</h2><p>Your query is slow. Execution plan shows:</p><ul><li><p>Clustered Index Scan</p></li><li><p>High CPU</p></li></ul><p>What steps will you take?</p><hr><h1>💎 Azure SQL-Specific Advanced Topics</h1><p>In Azure SQL Database:</p><ul><li><p>Automatic tuning</p></li><li><p>Query Store</p></li><li><p>Intelligent Insights</p></li><li><p>Parameter Sniffing issues</p></li><li><p>DTU vs vCore performance</p></li><li><p>Resource governance</p></li></ul><hr><h1>🎯 Want Next Level?</h1><p>I can next teach you:</p><ul><li><p>Advanced Query Tuning Lab (step-by-step)</p></li><li><p>Parameter Sniffing deep dive</p></li><li><p>Query Store analysis</p></li><li><p>Deadlock troubleshooting</p></li><li><p>Real-time blocking analysis</p></li><li><p>Advanced indexing strategies</p></li><li><p>Interview-level scenario questions</p></li></ul><hr><p>Since you're serious about Azure SQL performance, tell me:</p><p>👉 Do you want:</p><ol><li><p>Advanced Query Tuning Workshop</p></li><li><p>Interview Preparation (Scenario-based)</p></li><li><p>Azure SQL Performance Deep Dive</p></li><li><p>Hands-on Practice Lab with Solutions</p></li></ol><p>I'll build it like real enterprise training 🚀</p></body></html><!--EndFragment-->
</body>
</html>