<html>
<body>
<!--StartFragment--><html><head></head><body><p>Let’s break <strong>Subqueries</strong> down clearly and practically, with a strong focus on <strong>Non-correlated vs Correlated subqueries</strong>, exactly how an Azure SQL / SQL Server expert would explain it.</p><hr><h1>🔹 What is a Subquery?</h1><p>A <strong>subquery</strong> is a query written <strong>inside another SQL query</strong>.<br>It is enclosed in parentheses <code inline="">( )</code> and is used to supply data to the outer (main) query.</p><pre><code class="language-sql">SELECT *
FROM Employees
WHERE Salary &gt; (
    SELECT AVG(Salary)
    FROM Employees
);
</code></pre><hr><h1>🔹 Types of Subqueries (by behavior)</h1><h2>1️⃣ Non-Correlated Subquery</h2><h2>2️⃣ Correlated Subquery</h2><hr><h1>1️⃣ Non-Correlated Subquery</h1><h3>📌 Definition</h3><p>A <strong>non-correlated subquery</strong>:</p><ul><li><p><strong>Does NOT depend on the outer query</strong></p></li><li><p>Executes <strong>once</strong></p></li><li><p>Its result is passed to the outer query</p></li></ul><p>Think of it as:</p><blockquote><p>“Run this inner query first, then use its result.”</p></blockquote><hr><h3>✅ Example 1: Employees earning more than average salary</h3><pre><code class="language-sql">SELECT Name, Salary
FROM Employees
WHERE Salary &gt; (
    SELECT AVG(Salary)
    FROM Employees
);
</code></pre><h3>🔍 Execution Flow</h3><ol><li><p>Subquery runs <strong>once</strong></p><pre><code class="language-sql">SELECT AVG(Salary) FROM Employees;
</code></pre></li><li><p>Result (say <code inline="">60000</code>) is passed to outer query</p></li><li><p>Outer query filters employees with <code inline="">Salary &gt; 60000</code></p></li></ol><hr><h3>✅ Example 2: Employees in IT Department</h3><pre><code class="language-sql">SELECT Name
FROM Employees
WHERE DepartmentID = (
    SELECT DepartmentID
    FROM Departments
    WHERE DepartmentName = 'IT'
);
</code></pre><p>✔ Subquery runs once<br>✔ Simple and efficient</p><hr><h3>📌 Common Operators Used</h3><ul><li><p><code inline="">=</code></p></li><li><p><code inline="">IN</code></p></li><li><p><code inline="">ANY</code></p></li><li><p><code inline="">ALL</code></p></li></ul><p>Example:</p><pre><code class="language-sql">SELECT *
FROM Employees
WHERE DepartmentID IN (
    SELECT DepartmentID
    FROM Departments
    WHERE Location = 'Hyderabad'
);
</code></pre><hr><h3>✔ When to Use Non-Correlated Subqueries</h3><ul><li><p>When inner query result is <strong>constant</strong></p></li><li><p>When no row-by-row dependency is needed</p></li><li><p>When performance matters</p></li></ul><hr><h1>2️⃣ Correlated Subquery</h1><h3>📌 Definition</h3><p>A <strong>correlated subquery</strong>:</p><ul><li><p><strong>Depends on the outer query</strong></p></li><li><p>Executes <strong>once per row</strong></p></li><li><p>Uses values from the outer query</p></li></ul><p>Think of it as:</p><blockquote><p>“For each row, run the subquery again.”</p></blockquote><hr><h3>✅ Example 1: Employees earning more than their department’s average</h3><pre><code class="language-sql">SELECT Name, Salary, DepartmentID
FROM Employees e
WHERE Salary &gt; (
    SELECT AVG(Salary)
    FROM Employees
    WHERE DepartmentID = e.DepartmentID
);
</code></pre><h3>🔍 Execution Flow</h3><ol><li><p>Outer query picks <strong>one employee</strong></p></li><li><p>Subquery runs using that employee’s <code inline="">DepartmentID</code></p></li><li><p>Compare salary</p></li><li><p>Repeat for every row</p></li></ol><p>⚠ This can be <strong>slow on large tables</strong></p><hr><h3>✅ Example 2: Highest paid employee per department</h3><pre><code class="language-sql">SELECT *
FROM Employees e
WHERE Salary = (
    SELECT MAX(Salary)
    FROM Employees
    WHERE DepartmentID = e.DepartmentID
);
</code></pre><hr><h3>📌 Common Keywords</h3><ul><li><p><code inline="">EXISTS</code></p></li><li><p><code inline="">NOT EXISTS</code></p></li></ul><hr><h3>✅ Example 3: Departments with at least one employee</h3><pre><code class="language-sql">SELECT d.DepartmentName
FROM Departments d
WHERE EXISTS (
    SELECT 1
    FROM Employees e
    WHERE e.DepartmentID = d.DepartmentID
);
</code></pre><p>✔ Stops searching once a match is found<br>✔ Faster than <code inline="">IN</code> in many cases</p><hr><h1>🔹 Correlated vs Non-Correlated (Side-by-Side)</h1>

Feature | Non-Correlated | Correlated
-- | -- | --
Dependency | Independent | Depends on outer query
Execution | Once | Once per row
Performance | Faster | Slower on large data
Complexity | Simple | Complex
Common Keywords | IN, ANY, ALL | EXISTS

<hr><h1>🔹 Performance Tip (Azure SQL / SQL Server)</h1><p>🚀 <strong>Avoid correlated subqueries when possible</strong><br>Use <strong>JOINs or Window Functions</strong> instead.</p><h3>❌ Correlated Subquery</h3><pre><code class="language-sql">SELECT *
FROM Employees e
WHERE Salary &gt; (
    SELECT AVG(Salary)
    FROM Employees
    WHERE DepartmentID = e.DepartmentID
);
</code></pre><h3>✅ Better Using Window Function</h3><pre><code class="language-sql">SELECT *
FROM (
    SELECT *,
           AVG(Salary) OVER (PARTITION BY DepartmentID) AS AvgDeptSalary
    FROM Employees
) t
WHERE Salary &gt; AvgDeptSalary;
</code></pre><p>✔ Faster<br>✔ Cleaner<br>✔ Scales better in Azure SQL</p><hr><h1>🔹 Interview-Ready One-Line Answer</h1><blockquote><p><strong>Non-correlated subqueries execute once and are independent, while correlated subqueries depend on the outer query and execute once per row.</strong></p></blockquote><hr><h1>🔹 Practice Questions for You</h1><ol><li><p>Find employees earning <strong>less than company average</strong></p></li><li><p>Find employees earning <strong>more than department average</strong></p></li><li><p>List departments <strong>without employees</strong></p></li><li><p>Rewrite a correlated subquery using a <strong>JOIN</strong></p></li><li><p>Rewrite using a <strong>window function</strong></p></li></ol><p>If you want, next I can:</p><ul><li><p>Explain <strong>EXISTS vs IN</strong> in depth</p></li><li><p>Convert <strong>subqueries → joins</strong></p></li><li><p>Show <strong>real Azure SQL execution plan differences</strong></p></li></ul><p>Just tell me 👍</p></body></html><!--EndFragment-->
</body>
</html>