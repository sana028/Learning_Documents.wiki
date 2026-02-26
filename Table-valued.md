<html>
<body>
<!--StartFragment--><html><head></head><body><p>Excellent 👍 This is a very important concept in <strong>SQL Server / Azure SQL</strong>.</p><p>Let’s understand <strong>Table-Valued Function (TVF)</strong> clearly from beginner to advanced level.</p><hr><h1>🔹 What is a Table-Valued Function (TVF)?</h1><p>A <strong>Table-Valued Function (TVF)</strong> is a user-defined function that:</p><blockquote><p>✅ Returns a TABLE instead of a single value.</p></blockquote><p>Unlike scalar functions (which return one value), TVFs return multiple rows and columns — just like a table.</p><hr><h1>🔹 Why Do We Need It?</h1><p>Imagine you frequently write this query:</p><pre><code class="language-sql">SELECT *
FROM Employees
WHERE DepartmentID = 1;
</code></pre><p>Instead of rewriting it everywhere, you can wrap it inside a function and reuse it.</p><hr><h1>🔹 Types of Table-Valued Functions</h1><p>In SQL Server / Azure SQL, there are 2 main types:</p><p>1️⃣ Inline Table-Valued Function (Inline TVF)<br>2️⃣ Multi-Statement Table-Valued Function (Multi-Statement TVF)</p><hr><h1>🔹 1️⃣ Inline Table-Valued Function (Most Important)</h1><h2>📌 Definition</h2><ul><li><p>Contains <strong>only one SELECT statement</strong></p></li><li><p>No BEGIN/END block</p></li><li><p>No table variable inside</p></li><li><p>Performs like a VIEW with parameters</p></li><li><p>Very fast (optimizer-friendly)</p></li></ul><hr><h2>✅ Example</h2><h3>Create Function</h3><pre><code class="language-sql">CREATE FUNCTION GetEmployeesByDept (@DeptId INT)
RETURNS TABLE
AS
RETURN
(
    SELECT EmployeeID, Name, Salary
    FROM Employees
    WHERE DepartmentID = @DeptId
);
</code></pre><hr><h3>Use It Like a Table</h3><pre><code class="language-sql">SELECT *
FROM dbo.GetEmployeesByDept(1);
</code></pre><p>✔ Looks like selecting from a table<br>✔ Returns multiple rows<br>✔ Very efficient</p><hr><h1>🔹 2️⃣ Multi-Statement Table-Valued Function</h1><h2>📌 Definition</h2><ul><li><p>Uses BEGIN/END</p></li><li><p>Declares a table variable</p></li><li><p>Can contain multiple statements</p></li><li><p>Slower than Inline TVF</p></li></ul><hr><h2>✅ Example</h2><pre><code class="language-sql">CREATE FUNCTION GetHighSalaryEmployees (@DeptId INT)
RETURNS @Result TABLE
(
    EmployeeID INT,
    Name VARCHAR(100),
    Salary DECIMAL(10,2)
)
AS
BEGIN
    INSERT INTO @Result
    SELECT EmployeeID, Name, Salary
    FROM Employees
    WHERE DepartmentID = @DeptId
      AND Salary &gt; 50000;

    RETURN;
END;
</code></pre><hr><h3>Use It</h3><pre><code class="language-sql">SELECT *
FROM dbo.GetHighSalaryEmployees(1);
</code></pre><hr><h1>🔹 Inline vs Multi-Statement (Very Important Difference)</h1>
Feature | Inline TVF | Multi-Statement TVF
-- | -- | --
Performance | Fast | Slower
Optimizer can expand | Yes | No
Contains BEGIN/END | No | Yes
Uses table variable | No | Yes
Recommended | ✅ YES | Only if necessary

<hr><h1>🔹 Using TVF with APPLY (Real Power)</h1><p>This is where TVFs become powerful.</p><p>Suppose we have:</p><pre><code class="language-sql">CREATE FUNCTION GetTopEmployee (@DeptId INT)
RETURNS TABLE
AS
RETURN
(
    SELECT TOP 1 *
    FROM Employees
    WHERE DepartmentID = @DeptId
    ORDER BY Salary DESC
);
</code></pre><p>Now use with <code inline="">CROSS APPLY</code>:</p><pre><code class="language-sql">SELECT d.DepartmentName, e.Name, e.Salary
FROM Departments d
CROSS APPLY dbo.GetTopEmployee(d.DepartmentID) e;
</code></pre><p>🔥 For each department, function runs and returns top employee.</p><p>This is very common in real systems.</p><hr><h1>🔹 Execution Concept (Important)</h1><p>Inline TVF:</p><ul><li><p>Gets merged into main query</p></li><li><p>Optimizer treats it like a normal SELECT</p></li><li><p>Very efficient</p></li></ul><p>Multi-statement TVF:</p><ul><li><p>Uses internal table variable</p></li><li><p>No statistics</p></li><li><p>Can cause poor performance on large data</p></li></ul><hr><h1>🔹 When Should You Use TVF?</h1><p>Use TVF when:</p><p>✔ You need reusable query logic<br>✔ You need parameters in reusable query<br>✔ You want better alternative to stored procedure for SELECT logic<br>✔ You need to combine with APPLY</p><hr><h1>🔹 When NOT to Use Multi-Statement TVF</h1><p>Avoid when:<br>❌ Large data sets<br>❌ Performance critical queries<br>❌ Complex filtering (better use inline or stored procedure)</p><hr><h1>🔹 Simple Interview Definition</h1><blockquote><p>A Table-Valued Function is a user-defined function in SQL Server that returns a table and can be used like a normal table in queries. It can be inline or multi-statement.</p></blockquote><hr><p>Since you are learning Azure SQL deeply, next I can explain:</p><ul><li><p>TVF vs Stored Procedure performance difference</p></li><li><p>Execution plan differences</p></li><li><p>Why multi-statement TVFs are dangerous</p></li><li><p>How TVFs affect indexing</p></li><li><p>Real production performance examples</p></li></ul><p>Tell me which one you want next 🚀</p></body></html><!--EndFragment-->
</body>
</html>