# 🗄️ SQL Query Explainer & Optimizer

A **rule-based, fully offline** SQL query analysis tool built with pure HTML, CSS, and JavaScript — no backend, no API keys, no npm.

---

## ✨ Features

- **Query Explainer** — Parses your SQL and explains each clause in plain English (SELECT, FROM, JOIN, WHERE, GROUP BY, ORDER BY, LIMIT, HAVING, subqueries)
- **Performance Issue Detector** — Automatically flags slow query patterns like `SELECT *`, leading-wildcard `LIKE`, missing `LIMIT`, correlated subqueries, `OR` conditions, `NOT IN` with subqueries, `DISTINCT`, and more
- **Query Optimizer** — Rewrites your SQL with improvements: replaces `SELECT *`, adds `LIMIT 1000`, prepends index hint comments
- **One-Click Copy** — Copy the optimized SQL to clipboard instantly
- **100% Offline** — Open the HTML file in any browser, no internet required

---

## 🚀 Getting Started

No installation needed.

1. Clone or download the repository
2. Open `index.html` in any modern browser (Chrome, Firefox, Edge, etc.)
3. Paste your SQL query into the text area
4. Click **"Analyze Query"**

---

## 🛠️ How It Works

The tool uses a **pure JavaScript rule engine** driven by regex pattern matching:

| Engine Layer | Description |
|---|---|
| Explanation Rules | Regex extracts each SQL clause and converts it to readable English |
| Performance Rules | Pattern matching detects known anti-patterns and slow query signals |
| Optimization Rules | Auto-rewrites the query with comments & structural improvements |

### Performance Rules Detected

| Pattern | Warning |
|---|---|
| `SELECT *` | Fetch only needed columns |
| `LIKE '%value%'` | Leading wildcard blocks index use |
| No `WHERE` on `JOIN` | May cause full table scan |
| Nested `SELECT` | Correlated subquery — consider JOIN |
| `OR` in `WHERE` | May block index — consider UNION |
| `NOT IN (subquery)` | Slow — use LEFT JOIN ... WHERE NULL |
| `ORDER BY` without index | May be slow |
| `DISTINCT` | Can be expensive |
| 3+ JOINs | Verify indexes on all join columns |
| No `LIMIT` | Could return very large result sets |

---

## 🖥️ Tech Stack

- **HTML5** — Semantic structure
- **CSS3** — Dark theme with CSS variables, animations, responsive layout
- **Vanilla JavaScript** — Zero dependencies, pure rule engine
- **Google Fonts** — Inter & JetBrains Mono

---

## 📁 Project Structure

```
project/
└── index.html   # Complete app in a single file
└── README.md    # This file
```

---

## 📸 Example Query

```sql
SELECT * FROM users
JOIN orders ON users.id = orders.user_id
WHERE users.status = 'active' OR users.role = 'admin'
ORDER BY users.created_at;
```

**Detected issues:** `SELECT *`, `OR` in `WHERE`, no `LIMIT`, `ORDER BY` index warning  
**Output:** Optimized SQL with index hints and `LIMIT 1000` added

---

## 🙌 Contributors

A big thanks to the following contributor for their support and inspiration:

**Aditya** — [@guptaaditya2291-eng](https://github.com/guptaaditya2291-eng)
