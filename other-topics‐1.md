<html>
<body>
<!--StartFragment--><html><head></head><body><p>Perfect 👌 Sana — I’ll teach this like a <strong>beginner-friendly Azure SQL masterclass</strong>, but structured in a way that grows into advanced level.</p><p>We’ll go topic by topic:</p><ol><li><p>APPLY (CROSS APPLY / OUTER APPLY)</p></li><li><p>Index-aware Query Writing</p></li><li><p>Performance Optimization Techniques</p></li><li><p>Query Execution Plan Reading</p></li><li><p>Advanced Aggregation (GROUPING SETS, ROLLUP, CUBE)</p></li></ol><p>I’ll explain → show example → give practice questions.</p><hr><h1>1️⃣ APPLY (CROSS APPLY / OUTER APPLY)</h1><p>Think of <code inline="">APPLY</code> like a <strong>join for table-valued functions or subqueries</strong> that depend on the left table.</p><p>It is very powerful in Azure SQL.</p><hr><h2>🔹 What is CROSS APPLY?</h2><p><code inline="">CROSS APPLY</code> works like INNER JOIN.</p><p>If right side returns no rows → that left row is removed.</p><h3>Example Table</h3><p>Employees</p>
EmployeeId | Name | DepartmentId
-- | -- | --


<p>Orders<br>| OrderId | EmployeeId | Amount |</p><hr><h3>Example: Get Top 1 Order Per Employee</h3><pre><code class="language-sql">SELECT e.Name, o.OrderId, o.Amount
FROM Employees e
CROSS APPLY (
    SELECT TOP 1 *
    FROM Orders o
    WHERE o.EmployeeId = e.EmployeeId
    ORDER BY Amount DESC
) o;
</code></pre><h3>What happens?</h3><p>For each employee:</p><ul><li><p>It runs the subquery</p></li><li><p>Returns top order</p></li><li><p>If no orders → employee not shown</p></li></ul><hr><h2>🔹 OUTER APPLY</h2><p>Like LEFT JOIN.</p><p>If subquery returns nothing → employee still appears with NULL.</p><pre><code class="language-sql">SELECT e.Name, o.OrderId, o.Amount
FROM Employees e
OUTER APPLY (
    SELECT TOP 1 *
    FROM Orders o
    WHERE o.EmployeeId = e.EmployeeId
    ORDER BY Amount DESC
) o;
</code></pre><hr><h2>🔥 When APPLY is Powerful?</h2><p>✔ Top N per group<br>✔ Using table-valued functions<br>✔ JSON parsing<br>✔ String splitting</p><hr><h2>🧠 Practice</h2><ol><li><p>Write query to get last order date per customer using APPLY.</p></li><li><p>Modify it to show customers with no orders.</p></li><li><p>Compare using JOIN + ROW_NUMBER vs APPLY.</p></li></ol><hr><h1>2️⃣ Index-Aware Query Writing</h1><p>This separates average developer from performance expert.</p><hr><h2>🔹 What is an Index?</h2><p>Think of it like a book index.</p><p>Without index → SQL scans entire table.<br>With index → SQL seeks directly.</p><hr><h2>🔹 Bad Query (Causes Index Scan)</h2><pre><code class="language-sql">SELECT *
FROM Employees
WHERE YEAR(HireDate) = 2024;
</code></pre><p>❌ Problem: Function on column<br>Index cannot be used properly.</p><hr><h2>🔹 Good Query (Index Seek)</h2><pre><code class="language-sql">SELECT *
FROM Employees
WHERE HireDate &gt;= '2024-01-01'
AND HireDate &lt; '2025-01-01';
</code></pre><p>Now index can be used.</p><hr><h2>🔹 SARGABLE Concept</h2><p>SARGABLE = Search Argument Able.</p><p>Bad:</p><pre><code class="language-sql">WHERE UPPER(Name) = 'SANA'
</code></pre><p>Good:</p><pre><code class="language-sql">WHERE Name = 'Sana'
</code></pre><hr><h2>🔥 Composite Index Rule</h2><p>If index is:</p><pre><code class="language-sql">CREATE INDEX IX_Employees_Dept_Salary
ON Employees (DepartmentId, Salary);
</code></pre><p>Best usage:</p><pre><code class="language-sql">WHERE DepartmentId = 1
</code></pre><p>Still good:</p><pre><code class="language-sql">WHERE DepartmentId = 1 AND Salary &gt; 50000
</code></pre><p>Bad:</p><pre><code class="language-sql">WHERE Salary &gt; 50000
</code></pre><p>(First column missing → index not efficient)</p><hr><h2>🧠 Practice</h2><ol><li><p>Why does <code inline="">WHERE CAST(OrderDate AS DATE) = '2025-01-01'</code> hurt performance?</p></li><li><p>Create good rewrite.</p></li><li><p>Design index for: frequently filtered by DepartmentId and sorted by Salary.</p></li></ol><hr><h1>3️⃣ Performance Optimization Techniques (Azure SQL)</h1><p>Now we go real-world.</p><hr><h2>🔹 1. Avoid SELECT *</h2><p>Bad:</p><pre><code class="language-sql">SELECT * FROM Orders;
</code></pre><p>Good:</p><pre><code class="language-sql">SELECT OrderId, OrderDate, TotalAmount
FROM Orders;
</code></pre><p>Less data = faster.</p><hr><h2>🔹 2. Proper Indexing</h2><p>Types:</p><ul><li><p>Clustered</p></li><li><p>Non-clustered</p></li><li><p>Covering Index</p></li><li><p>Included Columns</p></li></ul><p>Example:</p><pre><code class="language-sql">CREATE INDEX IX_Orders_CustomerId
ON Orders (CustomerId)
INCLUDE (OrderDate, TotalAmount);
</code></pre><p>Now query doesn't need to go back to table.</p><hr><h2>🔹 3. Avoid RBAR (Row By Agonizing Row)</h2><p>Bad:<br>Cursor<br>While loop</p><p>Good:<br>Set-based queries.</p><hr><h2>🔹 4. Use EXISTS instead of IN (large datasets)</h2><p>Better performance:</p><pre><code class="language-sql">WHERE EXISTS (
    SELECT 1
    FROM Orders o
    WHERE o.CustomerId = c.CustomerId
)
</code></pre><hr><h2>🔹 5. Update Statistics</h2><pre><code class="language-sql">UPDATE STATISTICS Employees;
</code></pre><p>Outdated stats = bad execution plan.</p><hr><h2>🧠 Practice</h2><ol><li><p>Why are cursors slow?</p></li><li><p>Convert loop-based logic into set-based query.</p></li><li><p>What happens if statistics are outdated?</p></li></ol><hr><h1>4️⃣ Query Execution Plan Reading</h1><p>This is CRITICAL skill.</p><p>In Azure SQL → Click "Include Actual Execution Plan".</p><hr><h2>🔹 Important Operators</h2><h3>🔍 Index Seek</h3><p>Good<br>Efficient</p><h3>📚 Index Scan</h3><p>Reads entire index</p><h3>🗂 Table Scan</h3><p>Worst (reads whole table)</p><hr><h2>🔹 Key Things to Check</h2><ol><li><p>Estimated vs Actual rows</p></li><li><p>High-cost operators</p></li><li><p>Warnings (Missing Index, Sort, Hash Match)</p></li><li><p>Key Lookup</p></li></ol><hr><h2>🔹 Key Lookup Problem</h2><p>You see:</p><p>Index Seek → Key Lookup</p><p>This means:<br>SQL finds row in index<br>Then goes to table for remaining columns</p><p>Solution:<br>Use INCLUDE columns in index.</p><hr><h2>🔥 Join Types in Plan</h2><ul><li><p>Nested Loop (good for small data)</p></li><li><p>Hash Match (good for large data)</p></li><li><p>Merge Join (requires sorted input)</p></li></ul><hr><h2>🧠 Practice</h2><ol><li><p>What causes table scan?</p></li><li><p>Why does key lookup happen?</p></li><li><p>When does SQL choose Hash Match?</p></li></ol><hr><h1>5️⃣ Advanced Aggregation</h1><p>Now we go advanced SQL level 🚀</p><hr><h2>🔹 GROUPING SETS</h2><p>Multiple GROUP BY in single query.</p><pre><code class="language-sql">SELECT DepartmentId, JobTitle, COUNT(*)
FROM Employees
GROUP BY GROUPING SETS (
    (DepartmentId),
    (JobTitle),
    ()
);
</code></pre><p>This returns:</p><ul><li><p>Department totals</p></li><li><p>Job totals</p></li><li><p>Grand total</p></li></ul><hr><h2>🔹 ROLLUP</h2><p>Hierarchical aggregation.</p><pre><code class="language-sql">SELECT DepartmentId, JobTitle, COUNT(*)
FROM Employees
GROUP BY ROLLUP (DepartmentId, JobTitle);
</code></pre><p>Produces:<br>Dept + Job<br>Dept total<br>Grand total</p><hr><h2>🔹 CUBE</h2><p>All combinations.</p><pre><code class="language-sql">SELECT DepartmentId, JobTitle, COUNT(*)
FROM Employees
GROUP BY CUBE (DepartmentId, JobTitle);
</code></pre><p>Produces:<br>Dept + Job<br>Dept total<br>Job total<br>Grand total</p><hr><h2>🔹 GROUPING() Function</h2><p>To identify NULL from aggregation:</p><pre><code class="language-sql">SELECT 
    DepartmentId,
    JobTitle,
    COUNT(*),
    GROUPING(DepartmentId) AS IsDeptTotal
FROM Employees
GROUP BY ROLLUP (DepartmentId, JobTitle);
</code></pre><hr><h2>🧠 Practice</h2><ol><li><p>Difference between ROLLUP and CUBE?</p></li><li><p>Write query to get:</p><ul><li><p>Product total</p></li><li><p>Category total</p></li><li><p>Grand total</p></li></ul></li><li><p>How to replace NULL with 'Total'?</p></li></ol><hr><h1>🔥 How These Topics Connect in Real Azure SQL</h1><p>Real-world example:</p><p>✔ Write SARGABLE query<br>✔ Ensure proper indexes<br>✔ Use APPLY for top per group<br>✔ Check execution plan<br>✔ Optimize key lookups<br>✔ Use ROLLUP for dashboard totals</p><p>That’s how production systems are optimized.</p><hr><p>If you want next, I can:</p><ul><li><p>🔬 Create a practice database for you</p></li><li><p>🧪 Give you real interview-level scenario questions</p></li><li><p>🏗 Give you performance tuning workshop step-by-step</p></li><li><p>📊 Give execution plan screenshot explanation examples</p></li></ul><p>Tell me what you want next 😄</p></body></html><!--EndFragment-->
</body>
</html>