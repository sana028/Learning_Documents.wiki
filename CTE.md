<html>
<body>
<!--StartFragment--><html><head></head><body><p>Excellent 👍 this is a <strong>very important SQL interview topic</strong>.</p><p>Let’s understand <strong>CTE (Common Table Expression)</strong> clearly and deeply.</p><hr><h1>🔷 What is a CTE?</h1><p><strong>CTE (Common Table Expression)</strong> is a temporary result set that you can reference within a <code inline="">SELECT</code>, <code inline="">INSERT</code>, <code inline="">UPDATE</code>, or <code inline="">DELETE</code> statement.</p><p>It is defined using the <code inline="">WITH</code> keyword.</p><h3>Basic Syntax:</h3><pre><code class="language-sql">WITH CTE_Name AS
(
    SELECT column1, column2
    FROM TableName
)
SELECT *
FROM CTE_Name;
</code></pre><hr><h1>🔷 Why Do We Use CTE?</h1><p>✅ Improve query readability<br>✅ Break complex query into steps<br>✅ Replace subqueries<br>✅ Perform recursion (hierarchy queries)<br>✅ Use with window functions<br>✅ Improve maintainability</p><hr><h1>🔷 Types of CTE</h1><p>There are mainly:</p><p>1️⃣ Non-Recursive CTE<br>2️⃣ Recursive CTE<br>3️⃣ Multiple CTEs<br>4️⃣ CTE with DML (INSERT/UPDATE/DELETE)</p><p>Let’s explain each clearly.</p><hr><h1>1️⃣ Non-Recursive CTE</h1><p>Most common type.</p><p>It runs once and returns result.</p><h3>Example:</h3><pre><code class="language-sql">WITH HighSalaryEmployees AS
(
    SELECT *
    FROM Employees
    WHERE Salary &gt; 50000
)
SELECT *
FROM HighSalaryEmployees;
</code></pre><h3>What Happens?</h3><ul><li><p>First CTE executes</p></li><li><p>Then main query uses it</p></li></ul><hr><h3>🎯 Interview Question:</h3><p><strong>Q:</strong> What is difference between CTE and subquery?<br><strong>Answer:</strong></p>
CTE | Subquery
-- | --
More readable | Can become complex
Can be reused multiple times | Cannot reuse easily
Can be recursive | Cannot be recursive
Defined once at top | Written inside query
<html>
<body>
<!--StartFragment--><h1 data-start="1496" data-end="1515">2️⃣ Recursive CTE</h1>
<p data-start="1517" data-end="1544">Used for hierarchical data.</p>
<p data-start="1546" data-end="1555">Examples:</p>
<ul data-start="1556" data-end="1631">
<li data-start="1556" data-end="1586">
<p data-start="1558" data-end="1586">Employee → Manager structure</p>
</li>
<li data-start="1587" data-end="1602">
<p data-start="1589" data-end="1602">Category tree</p>
</li>
<li data-start="1603" data-end="1631">
<p data-start="1605" data-end="1631">Parent-child relationships</p>
</li>
</ul>
<hr data-start="1633" data-end="1636">
<h3 data-start="1638" data-end="1668">Structure of Recursive CTE</h3>
<p data-start="1670" data-end="1687">It has two parts:</p>
<ol data-start="1689" data-end="1755">
<li data-start="1689" data-end="1721">
<p data-start="1692" data-end="1721">Anchor query (starting point)</p>
</li>
<li data-start="1722" data-end="1755">
<p data-start="1725" data-end="1755">Recursive query (calls itself)</p>
</li>
</ol>
<hr data-start="1757" data-end="1760">
<h3 data-start="1762" data-end="1793">Example: Employee Hierarchy</h3>
<pre class="overflow-visible! px-0!" data-start="1795" data-end="2155"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼ8">WITH</span><span> EmployeeHierarchy </span><span class="ͼ8">AS</span><br><span>(</span><br><span>    </span><span class="ͼ6">-- Anchor</span><br><span>    </span><span class="ͼ8">SELECT</span><span> EmployeeID, Name, ManagerID</span><br><span>    </span><span class="ͼ8">FROM</span><span> Employees</span><br><span>    </span><span class="ͼ8">WHERE</span><span> ManagerID </span><span class="ͼ8">IS</span><span> </span><span class="ͼb">NULL</span><br><span>    </span><br><span>    </span><span class="ͼ8">UNION</span><span> </span><span class="ͼ8">ALL</span><br><span>    </span><br><span>    </span><span class="ͼ6">-- Recursive part</span><br><span>    </span><span class="ͼ8">SELECT</span><span> e.EmployeeID, e.Name, e.ManagerID</span><br><span>    </span><span class="ͼ8">FROM</span><span> Employees e</span><br><span>    </span><span class="ͼ8">INNER</span><span> </span><span class="ͼ8">JOIN</span><span> EmployeeHierarchy eh</span><br><span>        </span><span class="ͼ8">ON</span><span> e.ManagerID </span><span class="ͼ8">=</span><span> eh.EmployeeID</span><br><span>)</span><br><span class="ͼ8">SELECT</span><span> </span><span class="ͼ8">*</span><br><span class="ͼ8">FROM</span><span> EmployeeHierarchy;</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2157" data-end="2160">
<h3 data-start="2162" data-end="2179">How It Works?</h3>
<p data-start="2181" data-end="2283">Step 1 → Get top manager<br data-start="2205" data-end="2208">
Step 2 → Get employees under manager<br data-start="2244" data-end="2247">
Step 3 → Repeat until no more rows</p>
<hr data-start="2285" data-end="2288">
<h3 data-start="2290" data-end="2316">🎯 Interview Question:</h3>
<p data-start="2318" data-end="2390"><strong data-start="2318" data-end="2324">Q:</strong> What keyword is mandatory in recursive CTE?<br data-start="2368" data-end="2371">
Answer: <code data-start="2379" data-end="2390">UNION ALL</code></p>
<p data-start="2392" data-end="2442"><strong data-start="2392" data-end="2398">Q:</strong> How do you prevent infinite loop?<br data-start="2432" data-end="2435">
Answer:</p>
<ul data-start="2443" data-end="2506">
<li data-start="2443" data-end="2472">
<p data-start="2445" data-end="2472">Use proper join condition</p>
</li>
<li data-start="2473" data-end="2506">
<p data-start="2475" data-end="2506">Use <code data-start="2479" data-end="2506">OPTION (MAXRECURSION 100)</code></p>
</li>
</ul>
<hr data-start="2508" data-end="2511">
<h1 data-start="2513" data-end="2532">3️⃣ Multiple CTEs</h1>
<p data-start="2534" data-end="2582">You can define multiple CTEs separated by comma.</p>
<pre class="overflow-visible! px-0!" data-start="2584" data-end="2865"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼ8">WITH</span><span> DeptAvg </span><span class="ͼ8">AS</span><br><span>(</span><br><span>    </span><span class="ͼ8">SELECT</span><span> DepartmentID, AVG(Salary) </span><span class="ͼ8">AS</span><span> AvgSalary</span><br><span>    </span><span class="ͼ8">FROM</span><span> Employees</span><br><span>    </span><span class="ͼ8">GROUP</span><span> </span><span class="ͼ8">BY</span><span> DepartmentID</span><br><span>),</span><br><span>HighEarners </span><span class="ͼ8">AS</span><br><span>(</span><br><span>    </span><span class="ͼ8">SELECT</span><span> </span><span class="ͼ8">*</span><br><span>    </span><span class="ͼ8">FROM</span><span> Employees</span><br><span>    </span><span class="ͼ8">WHERE</span><span> Salary </span><span class="ͼ8">&gt;</span><span> </span><span class="ͼb">50000</span><br><span>)</span><br><span class="ͼ8">SELECT</span><span> </span><span class="ͼ8">*</span><br><span class="ͼ8">FROM</span><span> HighEarners h</span><br><span class="ͼ8">JOIN</span><span> DeptAvg d</span><br><span class="ͼ8">ON</span><span> h.DepartmentID </span><span class="ͼ8">=</span><span> d.DepartmentID;</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2867" data-end="2870">
<h3 data-start="2872" data-end="2892">Important Point:</h3>
<p data-start="2893" data-end="2952">CTEs must be defined in order if they depend on each other.</p>
<hr data-start="2954" data-end="2957">
<h1 data-start="2959" data-end="2977">4️⃣ CTE with DML</h1>
<p data-start="2979" data-end="3000">You can use CTE with:</p>
<ul data-start="3002" data-end="3028">
<li data-start="3002" data-end="3010">
<p data-start="3004" data-end="3010">UPDATE</p>
</li>
<li data-start="3011" data-end="3019">
<p data-start="3013" data-end="3019">DELETE</p>
</li>
<li data-start="3020" data-end="3028">
<p data-start="3022" data-end="3028">INSERT</p>
</li>
</ul>
<hr data-start="3030" data-end="3033">
<h3 data-start="3035" data-end="3072">Example: Delete Duplicate Records</h3>
<pre class="overflow-visible! px-0!" data-start="3074" data-end="3284"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼ8">WITH</span><span> Duplicates </span><span class="ͼ8">AS</span><br><span>(</span><br><span>    </span><span class="ͼ8">SELECT</span><span> </span><span class="ͼ8">*</span><span>,</span><br><span>           ROW_NUMBER() OVER (</span><br><span>               PARTITION </span><span class="ͼ8">BY</span><span> Email</span><br><span>               </span><span class="ͼ8">ORDER</span><span> </span><span class="ͼ8">BY</span><span> ID</span><br><span>           ) </span><span class="ͼ8">AS</span><span> rn</span><br><span>    </span><span class="ͼ8">FROM</span><span> Users</span><br><span>)</span><br><span class="ͼ8">DELETE</span><span> </span><span class="ͼ8">FROM</span><span> Duplicates</span><br><span class="ͼ8">WHERE</span><span> rn </span><span class="ͼ8">&gt;</span><span> </span><span class="ͼb">1</span><span>;</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3286" data-end="3289">
<h1 data-start="3291" data-end="3315">🔥 Important CTE Rules</h1>
<p data-start="3317" data-end="3554">✔ Must be followed by a SELECT/INSERT/UPDATE/DELETE<br data-start="3368" data-end="3371">
✔ Scope is only for one statement<br data-start="3404" data-end="3407">
✔ Cannot create index on CTE<br data-start="3435" data-end="3438">
✔ Cannot use ORDER BY inside CTE (unless TOP used)<br data-start="3488" data-end="3491">
✔ Must use semicolon before WITH if previous statement exists</p>
<p data-start="3556" data-end="3564">Example:</p>
<pre class="overflow-visible! px-0!" data-start="3565" data-end="3599"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>;</span><span class="ͼ8">WITH</span><span> CTE_Name </span><span class="ͼ8">AS</span><span> (...)</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3601" data-end="3604">
<h1 data-start="3606" data-end="3633">🔥 CTE vs Temporary Table</h1>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
CTE | Temp Table
-- | --
Exists only during query | Exists until session ends
Cannot index | Can index
Better for small datasets | Better for large datasets
No statistics | Has statistics

</div></div>
<hr data-start="4784" data-end="4787">
<p data-start="4789" data-end="4821">If you want, I can next explain:</p>
<ul data-start="4823" data-end="5013">
<li data-start="4823" data-end="4868">
<p data-start="4825" data-end="4868">CTE execution plan behavior in SQL Server</p>
</li>
<li data-start="4869" data-end="4916">
<p data-start="4871" data-end="4916">Recursive CTE internal working step by step</p>
</li>
<li data-start="4917" data-end="4967">
<p data-start="4919" data-end="4967">Advanced CTE interview problems with solutions</p>
</li>
<li data-start="4968" data-end="5013">
<p data-start="4970" data-end="5013">CTE vs View vs Temp Table deep comparison</p>
</li>
</ul>
<p data-start="5015" data-end="5051" data-is-last-node="" data-is-only-node="">Tell me which level you want next 🚀</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h1 data-start="3863" data-end="3893">🔥 Performance Consideration</h1>
<p data-start="3895" data-end="3905">Important:</p>
<p data-start="3907" data-end="3972">CTE does NOT store data physically.<br data-start="3942" data-end="3945">
It is just a query rewrite.</p>
<p data-start="3974" data-end="4042">If you reference CTE multiple times → it may execute multiple times.</p>
<p data-start="4044" data-end="4082">For heavy data → Temp table is better.</p>
<hr data-start="4084" data-end="4087">
<h1 data-start="4089" data-end="4127">🎯 Real Interview Practice Questions</h1>
<p data-start="4129" data-end="4350">1️⃣ Get second highest salary using CTE<br data-start="4168" data-end="4171">
2️⃣ Delete duplicate rows using CTE<br data-start="4206" data-end="4209">
3️⃣ Find top 3 employees per department<br data-start="4248" data-end="4251">
4️⃣ Display hierarchical employee structure<br data-start="4294" data-end="4297">
5️⃣ Find employees earning above department average</p>
<hr data-start="4352" data-end="4355">
<h1 data-start="4357" data-end="4392">🚀 Example: Second Highest Salary</h1>
<pre class="overflow-visible! px-0!" data-start="4394" data-end="4569"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼ8">WITH</span><span> SalaryRank </span><span class="ͼ8">AS</span><br><span>(</span><br><span>    </span><span class="ͼ8">SELECT</span><span> Salary,</span><br><span>           DENSE_RANK() OVER (</span><span class="ͼ8">ORDER</span><span> </span><span class="ͼ8">BY</span><span> Salary </span><span class="ͼ8">DESC</span><span>) </span><span class="ͼ8">AS</span><span> rnk</span><br><span>    </span><span class="ͼ8">FROM</span><span> Employees</span><br><span>)</span><br><span class="ͼ8">SELECT</span><span> Salary</span><br><span class="ͼ8">FROM</span><span> SalaryRank</span><br><span class="ͼ8">WHERE</span><span> rnk </span><span class="ͼ8">=</span><span> </span><span class="ͼb">2</span><span>;</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="4571" data-end="4574">
<h1 data-start="4576" data-end="4594">🧠 Final Summary</h1>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Feature | CTE
-- | --
Temporary result | ✅
Improves readability | ✅
Recursive support | ✅
Scope | Single statement
Performance boost? | Not necessarily

</div></div><!--EndFragment-->
</body>
</html>
<hr><p>If you want, I can next explain:</p><ul><li><p>CTE execution plan behavior in SQL Server</p></li><li><p>Recursive CTE internal working step by step</p></li><li><p>Advanced CTE interview problems with solutions</p></li><li><p>CTE vs View vs Temp Table deep comparison</p></li></ul><p>Tell me which level you want next 🚀</p></body></html><!--EndFragment-->
</body>
</html>