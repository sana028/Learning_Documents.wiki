<html>
<body>
<!--StartFragment--><html><head></head><body><p>Excellent 👍 Let’s learn this properly like you are starting from zero but moving toward expert level in <strong>Azure SQL</strong>.</p><p>We will cover:</p><ol><li><p>APPLY (CROSS APPLY / OUTER APPLY)</p></li><li><p>Index-Aware Query Writing</p></li><li><p>Performance Optimization Techniques</p></li><li><p>Query Execution Plan Reading</p></li><li><p>Advanced Aggregation (GROUPING SETS, ROLLUP, CUBE)</p></li></ol><p>I will explain every query step-by-step — not in one line.</p><hr><h1>1️⃣ APPLY (CROSS APPLY / OUTER APPLY)</h1><p>Think of APPLY like a JOIN — but more powerful.</p><p>It is mainly used when:</p><ul><li><p>You want to join a table with a <strong>table-valued function</strong></p></li><li><p>Or you want to use a subquery that depends on outer table values</p></li></ul><hr><h2>🔹 CROSS APPLY</h2><p>👉 Works like INNER JOIN<br>If the right side returns no rows → left row disappears.</p><hr><h3>Example Tables</h3><p>Employees</p>
EmployeeId | Name | DepartmentId
-- | -- | --


<p>Orders</p><p>| OrderId | EmployeeId | Amount |</p><hr><h3>🔹 Scenario:</h3><p>Get each employee’s <strong>top 1 highest order</strong></p><hr><h2>❌ Traditional Way (Harder)</h2><p>Using subquery:</p><pre><code class="language-sql">SELECT *
FROM Employees e
WHERE EXISTS (
    SELECT 1
    FROM Orders o
    WHERE o.EmployeeId = e.EmployeeId
)
</code></pre><p>This only checks existence — not top order.</p><hr><h2>✅ Using CROSS APPLY</h2><pre><code class="language-sql">SELECT 
    e.EmployeeId,
    e.Name,
    topOrder.OrderId,
    topOrder.Amount
FROM Employees e
CROSS APPLY (
    SELECT TOP 1 
        o.OrderId,
        o.Amount
    FROM Orders o
    WHERE o.EmployeeId = e.EmployeeId
    ORDER BY o.Amount DESC
) AS topOrder;
</code></pre><hr><h3>🔎 Line-by-line Explanation</h3><pre><code class="language-sql">FROM Employees e
</code></pre><p>We start with Employees table.</p><pre><code class="language-sql">CROSS APPLY (
</code></pre><p>For EACH employee row — run the below query.</p><pre><code class="language-sql">SELECT TOP 1
</code></pre><p>Only highest order.</p><pre><code class="language-sql">FROM Orders o
</code></pre><p>Looking inside Orders table.</p><pre><code class="language-sql">WHERE o.EmployeeId = e.EmployeeId
</code></pre><p>This is important.</p><p>It references outer table <code inline="">e</code>.</p><p>This makes it a <strong>correlated subquery</strong>.</p><pre><code class="language-sql">ORDER BY o.Amount DESC
</code></pre><p>Highest amount first.</p><pre><code class="language-sql">) AS topOrder
</code></pre><p>Result behaves like a table.</p><hr><h3>🔥 Why APPLY is powerful?</h3><p>Because JOIN cannot easily do:</p><ul><li><p>TOP 1 per group</p></li><li><p>Correlated dynamic filtering</p></li><li><p>Table-valued function joins</p></li></ul><hr><h2>🔹 OUTER APPLY</h2><p>👉 Works like LEFT JOIN</p><p>If right side returns nothing → still show employee, but NULL values.</p><hr><pre><code class="language-sql">SELECT 
    e.EmployeeId,
    e.Name,
    topOrder.OrderId,
    topOrder.Amount
FROM Employees e
OUTER APPLY (
    SELECT TOP 1 
        o.OrderId,
        o.Amount
    FROM Orders o
    WHERE o.EmployeeId = e.EmployeeId
    ORDER BY o.Amount DESC
) AS topOrder;
</code></pre><p>Now even employees without orders will appear.</p><hr><h2>🧠 Practice Questions (APPLY)</h2><ol><li><p>Get each department’s highest paid employee using CROSS APPLY.</p></li><li><p>Get each employee’s last 2 orders.</p></li><li><p>Show all employees and their most recent order (even if no order).</p></li></ol><hr><h1>2️⃣ Index-Aware Query Writing</h1><p>This is where beginners become professionals.</p><hr><h2>🔹 What is Index-Aware Query?</h2><p>Writing queries in a way that allows SQL Server to use:</p><ul><li><p>Index Seek (fast)<br>instead of</p></li><li><p>Index Scan (slow)</p></li></ul><hr><h2>❌ Bad Query (Breaks Index Usage)</h2><pre><code class="language-sql">SELECT *
FROM Employees
WHERE YEAR(HireDate) = 2024;
</code></pre><p>Why bad?</p><p>Because:</p><pre><code class="language-sql">YEAR(HireDate)
</code></pre><p>This applies function on column.</p><p>SQL cannot use index on HireDate.</p><p>It must scan entire table.</p><hr><h2>✅ Correct Version</h2><pre><code class="language-sql">SELECT *
FROM Employees
WHERE HireDate &gt;= '2024-01-01'
AND HireDate &lt; '2025-01-01';
</code></pre><p>Now SQL can use:</p><p>👉 Index Seek</p><hr><h2>🔥 Rules for Index-Aware Writing</h2><h3>1️⃣ Do NOT use functions on indexed columns</h3><p>Bad:</p><pre><code class="language-sql">WHERE UPPER(Name) = 'SANA'
</code></pre><p>Good:</p><pre><code class="language-sql">WHERE Name = 'SANA'
</code></pre><hr><h3>2️⃣ Avoid leading wildcard</h3><p>Bad:</p><pre><code class="language-sql">WHERE Name LIKE '%ana'
</code></pre><p>Good:</p><pre><code class="language-sql">WHERE Name LIKE 'Sana%'
</code></pre><hr><h3>3️⃣ Match data types</h3><p>Bad:</p><pre><code class="language-sql">WHERE EmployeeId = '101'
</code></pre><p>If EmployeeId is INT → this causes implicit conversion.</p><p>Good:</p><pre><code class="language-sql">WHERE EmployeeId = 101
</code></pre><hr><h2>🧠 Practice</h2><ol><li><p>Why does <code inline="">WHERE CAST(Salary AS VARCHAR) = '50000'</code> break index?</p></li><li><p>Rewrite query using date range instead of MONTH().</p></li></ol><hr><h1>3️⃣ Performance Optimization Techniques</h1><p>Now we think like Azure SQL performance engineer.</p><hr><h2>🔹 1. Use Proper Indexes</h2><pre><code class="language-sql">CREATE INDEX IX_Employees_DepartmentId
ON Employees(DepartmentId);
</code></pre><p>Now this query becomes fast:</p><pre><code class="language-sql">SELECT *
FROM Employees
WHERE DepartmentId = 3;
</code></pre><hr><h2>🔹 2. Avoid SELECT *</h2><p>Bad:</p><pre><code class="language-sql">SELECT *
FROM Orders;
</code></pre><p>Better:</p><pre><code class="language-sql">SELECT OrderId, Amount
FROM Orders;
</code></pre><p>Less data = faster network + memory usage.</p><hr><h2>🔹 3. Use EXISTS instead of IN (for large data)</h2><p>Better performance:</p><pre><code class="language-sql">WHERE EXISTS (
    SELECT 1
    FROM Orders o
    WHERE o.EmployeeId = e.EmployeeId
)
</code></pre><hr><h2>🔹 4. Avoid RBAR (Row By Row)</h2><p>Bad:</p><p>Using cursor.</p><p>Good:</p><p>Use set-based queries.</p><hr><h2>🔹 5. Update Statistics (Azure SQL)</h2><pre><code class="language-sql">UPDATE STATISTICS Employees;
</code></pre><p>Outdated statistics = bad execution plan.</p><hr><h2>🧠 Practice</h2><ol><li><p>Why SELECT * is bad in Azure SQL?</p></li><li><p>When should we create composite index?</p></li><li><p>What causes key lookup?</p></li></ol><hr><h1>4️⃣ Query Execution Plan Reading</h1><p>Execution plan shows:</p><p>👉 How SQL Server actually runs your query.</p><hr><h2>🔹 Important Operators</h2><h3>🟢 Index Seek (Good)</h3><p>Fast lookup using index.</p><h3>🔴 Index Scan (Slow)</h3><p>Reads entire index.</p><h3>🔴 Table Scan (Very Slow)</h3><p>Reads full table.</p><h3>🟡 Key Lookup</h3><p>Extra lookup to get missing columns.</p><hr><h2>Example Query</h2><pre><code class="language-sql">SELECT Name
FROM Employees
WHERE DepartmentId = 3;
</code></pre><p>If DepartmentId has index → Index Seek.</p><p>If no index → Table Scan.</p><hr><h2>🔥 How to Enable Execution Plan</h2><p>In Azure Data Studio or SSMS:</p><p>Press:<br>Ctrl + M</p><p>Then execute query.</p><hr><h2>🔎 What to Check?</h2><ol><li><p>Highest cost operator</p></li><li><p>Scan vs Seek</p></li><li><p>Warnings (yellow triangle)</p></li><li><p>Missing index suggestion</p></li></ol><hr><h2>🧠 Practice</h2><ol><li><p>What causes Hash Match?</p></li><li><p>Why Nested Loop join used for small dataset?</p></li><li><p>When does SQL use Merge Join?</p></li></ol><hr><h1>5️⃣ Advanced Aggregation</h1><p>Now advanced reporting level.</p><hr><h1>🔹 GROUPING SETS</h1><p>Instead of writing multiple GROUP BY queries.</p><hr><h2>Example</h2><pre><code class="language-sql">SELECT 
    DepartmentId,
    JobTitle,
    SUM(Salary) AS TotalSalary
FROM Employees
GROUP BY GROUPING SETS (
    (DepartmentId, JobTitle),
    (DepartmentId),
    (JobTitle)
);
</code></pre><hr><h3>What it does:</h3><ol><li><p>Group by Department + JobTitle</p></li><li><p>Group by Department only</p></li><li><p>Group by JobTitle only</p></li></ol><p>All in one query.</p><hr><h1>🔹 ROLLUP</h1><p>Hierarchical grouping.</p><pre><code class="language-sql">SELECT 
    DepartmentId,
    JobTitle,
    SUM(Salary) AS TotalSalary
FROM Employees
GROUP BY ROLLUP (DepartmentId, JobTitle);
</code></pre><hr><p>Result:</p><ol><li><p>Dept + Job</p></li><li><p>Dept total</p></li><li><p>Grand total</p></li></ol><hr><h1>🔹 CUBE</h1><p>All combinations.</p><pre><code class="language-sql">SELECT 
    DepartmentId,
    JobTitle,
    SUM(Salary) AS TotalSalary
FROM Employees
GROUP BY CUBE (DepartmentId, JobTitle);
</code></pre><hr><p>CUBE gives:</p><ol><li><p>Dept + Job</p></li><li><p>Dept</p></li><li><p>Job</p></li><li><p>Grand total</p></li></ol><hr><h2>🔎 Detect Total Rows</h2><p>Use:</p><pre><code class="language-sql">GROUPING(DepartmentId)
</code></pre><p>If returns 1 → It is total row.</p><hr><h2>🧠 Practice</h2><ol><li><p>Difference between ROLLUP and CUBE?</p></li><li><p>When to use GROUPING SETS?</p></li><li><p>How to remove grand total row?</p></li></ol><hr><h1>🎯 Final Beginner → Expert Roadmap</h1><p>If you master:</p><ul><li><p>APPLY</p></li><li><p>Index-aware queries</p></li><li><p>Execution plans</p></li><li><p>Aggregations</p></li></ul><p>You are no longer beginner.</p><p>You are intermediate Azure SQL developer.</p><hr><p>If you want next:</p><p>👉 I can create a full hands-on workshop with:</p><ul><li><p>Dummy database</p></li><li><p>Data scripts</p></li><li><p>Real performance tuning scenarios</p></li><li><p>Execution plan analysis exercises</p></li></ul><p>Tell me and we’ll build it step by step 🚀</p></body></html><!--EndFragment-->
</body>
</html>