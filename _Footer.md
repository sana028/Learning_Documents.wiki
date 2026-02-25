<html>
<body>
<!--StartFragment--><html><head></head><body><p>As a <strong>SQL Server expert</strong>, I’ll clearly explain <strong>all types of SQL JOINs</strong>, how they differ, when to use them, and give practical examples.</p><hr><h1>🔹 What is a JOIN?</h1><p>A <strong>JOIN</strong> is used to combine rows from two or more tables based on a related column.</p><p>👉 Usually based on <strong>Primary Key ↔ Foreign Key</strong></p><p>Example tables:</p><h3>Employees</h3>
EmployeeID | Name | DepartmentID
-- | -- | --
1 | Sana | 10
2 | Rahul | 20
3 | Aisha | NULL


1️⃣ INNER JOIN

✅ Returns:

Only matching rows from both tables.

🔹 Diagram Logic:

Intersection only

🔹 Query:
SELECT e.Name, d.DepartmentName
FROM Employees e
INNER JOIN Departments d
ON e.DepartmentID = d.DepartmentID;

<html>
<body>
<!--StartFragment--><h2 data-start="977" data-end="990">🔹 Result:</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Name | DepartmentName
-- | --
Sana | HR
Rahul | IT

</div></div>
<p data-start="1551" data-end="1572">✔ Keeps all employees</p><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h1 data-start="1139" data-end="1172">2️⃣ LEFT JOIN (LEFT OUTER JOIN)</h1>
<h2 data-start="1174" data-end="1187">✅ Returns:</h2>
<ul data-start="1188" data-end="1269">
<li data-start="1188" data-end="1214">
<p data-start="1190" data-end="1214">All rows from LEFT table</p>
</li>
<li data-start="1215" data-end="1247">
<p data-start="1217" data-end="1247">Matching rows from RIGHT table</p>
</li>
<li data-start="1248" data-end="1269">
<p data-start="1250" data-end="1269">Non-matching → NULL</p>
</li>
</ul>
<h2 data-start="1271" data-end="1283">🔹 Query:</h2>
<pre class="overflow-visible! px-0!" data-start="1284" data-end="1403"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼ8">SELECT</span><span> e.Name, d.DepartmentName</span><br><span class="ͼ8">FROM</span><span> Employees e</span><br><span class="ͼ8">LEFT</span><span> </span><span class="ͼ8">JOIN</span><span> Departments d</span><br><span class="ͼ8">ON</span><span> e.DepartmentID </span><span class="ͼ8">=</span><span> d.DepartmentID;</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-start="1405" data-end="1418">🔹 Result:</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Name | DepartmentName
-- | --
Sana | HR
Rahul | IT
Aisha | NULL

</div></div>
<p data-start="1551" data-end="1572">✔ Keeps all employees</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h1 data-start="1579" data-end="1614">3️⃣ RIGHT JOIN (RIGHT OUTER JOIN)</h1>
<h2 data-start="1616" data-end="1629">✅ Returns:</h2>
<ul data-start="1630" data-end="1705">
<li data-start="1630" data-end="1657">
<p data-start="1632" data-end="1657">All rows from RIGHT table</p>
</li>
<li data-start="1658" data-end="1683">
<p data-start="1660" data-end="1683">Matching rows from LEFT</p>
</li>
<li data-start="1684" data-end="1705">
<p data-start="1686" data-end="1705">Non-matching → NULL</p>
</li>
</ul>
<h2 data-start="1707" data-end="1719">🔹 Query:</h2>
<pre class="overflow-visible! px-0!" data-start="1720" data-end="1840"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼ8">SELECT</span><span> e.Name, d.DepartmentName</span><br><span class="ͼ8">FROM</span><span> Employees e</span><br><span class="ͼ8">RIGHT</span><span> </span><span class="ͼ8">JOIN</span><span> Departments d</span><br><span class="ͼ8">ON</span><span> e.DepartmentID </span><span class="ͼ8">=</span><span> d.DepartmentID;</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-start="1842" data-end="1855">🔹 Result:</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Name | DepartmentName
-- | --
Sana | HR
Rahul | IT
NULL | Finance

</div></div>
<p data-start="1988" data-end="2011">✔ Keeps all departments</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h1 data-start="2018" data-end="2051">4️⃣ FULL JOIN (FULL OUTER JOIN)</h1>
<h2 data-start="2053" data-end="2066">✅ Returns:</h2>
<ul data-start="2067" data-end="2142">
<li data-start="2067" data-end="2094">
<p data-start="2069" data-end="2094">All rows from BOTH tables</p>
</li>
<li data-start="2095" data-end="2120">
<p data-start="2097" data-end="2120">Matching where possible</p>
</li>
<li data-start="2121" data-end="2142">
<p data-start="2123" data-end="2142">Non-matching → NULL</p>
</li>
</ul>
<h2 data-start="2144" data-end="2156">🔹 Query:</h2>
<pre class="overflow-visible! px-0!" data-start="2157" data-end="2276"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼ8">SELECT</span><span> e.Name, d.DepartmentName</span><br><span class="ͼ8">FROM</span><span> Employees e</span><br><span class="ͼ8">FULL</span><span> </span><span class="ͼ8">JOIN</span><span> Departments d</span><br><span class="ͼ8">ON</span><span> e.DepartmentID </span><span class="ͼ8">=</span><span> d.DepartmentID;</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-start="2278" data-end="2291">🔹 Result:</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Name | DepartmentName
-- | --
Sana | HR
Rahul | IT
Aisha | NULL
NULL | Finance

</div></div>
<p data-start="2450" data-end="2478">✔ Everything from both sides</p>
<hr data-start="2480" data-end="2483">
<h1 data-start="2485" data-end="2501">5️⃣ CROSS JOIN</h1>
<h2 data-start="2503" data-end="2516">✅ Returns:</h2>
<p data-start="2517" data-end="2561">Cartesian product (every row with every row)</p>
<h2 data-start="2563" data-end="2575">🔹 Query:</h2>
<pre class="overflow-visible! px-0!" data-start="2576" data-end="2661"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼ8">SELECT</span><span> e.Name, d.DepartmentName</span><br><span class="ͼ8">FROM</span><span> Employees e</span><br><span class="ͼ8">CROSS</span><span> </span><span class="ͼ8">JOIN</span><span> Departments d;</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="2663" data-end="2666">If:</p>
<ul data-start="2667" data-end="2696">
<li data-start="2667" data-end="2680">
<p data-start="2669" data-end="2680">3 Employees</p>
</li>
<li data-start="2681" data-end="2696">
<p data-start="2683" data-end="2696">3 Departments</p>
</li>
</ul>
<p data-start="2698" data-end="2721">Result = 3 × 3 = 9 rows</p>
<p data-start="2723" data-end="2754">⚠ Dangerous if tables are large</p>
<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h1 data-start="2761" data-end="2776">6️⃣ SELF JOIN</h1>
<h2 data-start="2778" data-end="2807">✅ Table joined with itself</h2>
<p data-start="2809" data-end="2819">Used when:</p>
<ul data-start="2820" data-end="2883">
<li data-start="2820" data-end="2853">
<p data-start="2822" data-end="2853">Employee → Manager relationship</p>
</li>
<li data-start="2854" data-end="2883">
<p data-start="2856" data-end="2883">Parent → Child relationship</p>
</li>
</ul>
<p data-start="2885" data-end="2893">Example:</p>
<h3 data-start="2895" data-end="2908">Employees</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
EmployeeID | Name | ManagerID
-- | -- | --
1 | Sana | NULL
2 | Rahul | 1
3 | Aisha | 1

</div></div>
<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h1 data-start="3366" data-end="3394">🔥 Key Differences Summary</h1>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Join Type | Returns Matching | Keeps Left | Keeps Right | Keeps Both
-- | -- | -- | -- | --
INNER | ✅ | ❌ | ❌ | ❌
LEFT | ✅ | ✅ | ❌ | ❌
RIGHT | ✅ | ❌ | ✅ | ❌
FULL | ✅ | ✅ | ✅ | ✅
CROSS | ❌ (all combos) | ✅ | ✅ | ✅
SELF | Depends | Depends | Depends | Depends

</div></div><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h1 data-start="3972" data-end="3995">🧠 When to Use Which?</h1>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Scenario | Use
-- | --
Only matching records | INNER JOIN
Want all records from main table | LEFT JOIN
Want all records from lookup table | RIGHT JOIN
Need complete comparison | FULL JOIN
Need combinations | CROSS JOIN
Hierarchical data | SELF JOIN

</div></div><!--EndFragment-->
</body>
</html>
<hr><h1>⚡ Performance Tip (Important in Azure SQL / SQL Server)</h1><ul><li><p>Always join on indexed columns</p></li><li><p>Prefer INNER JOIN when possible</p></li><li><p>Avoid unnecessary FULL JOIN</p></li><li><p>Check execution plan for hash vs nested loop join</p></li></ul><hr><p>If you want, I can now:</p><ul><li><p>🔥 Create practice questions</p></li><li><p>🔥 Give real-time business scenarios</p></li><li><p>🔥 Explain join execution plan internals</p></li><li><p>🔥 Compare JOIN vs EXISTS vs IN</p></li><li><p>🔥 Explain logical vs physical joins (Nested Loop, Hash, Merge)</p></li></ul><p>Tell me what level you want — beginner, intermediate, or advanced?</p></body></html><!--EndFragment-->
</body>
</html>