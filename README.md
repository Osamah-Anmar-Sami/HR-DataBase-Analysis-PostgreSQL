# HR Database Analysis (PostgreSQL)

This project analyzes Human Resources (HR) and organizational location data using PostgreSQL across **33 structured SQL query sections**. It covers foundational querying, pattern matching, scalar functions, single and multi-table joins, subqueries, views, grouped aggregations, and window functions to extract insights on employee compensation, headcount, departments, job titles, dependents, and global office locations.

---

## Database Schema & Entity-Relationship Diagram (ERD)

The queries operate across a **7-table relational schema** spanning geographic hierarchy, organizational structure, compensation, and employee dependents:

* **Geographic Hierarchy:** `regions` → `countries` → `locations`
* **Organizational & Workforce:** `departments`, `jobs`, `employees`
* **Employee Benefits:** `dependents`

```mermaid
erDiagram
    REGIONS {
        SERIAL region_id PK
        VARCHAR(50) region_name UK "NOT NULL"
    }

    COUNTRIES {
        CHAR(2) country_id PK
        VARCHAR(60) country_name "NOT NULL"
        INT region_id FK "NOT NULL -> REGIONS(region_id)"
    }

    LOCATIONS {
        SERIAL location_id PK
        VARCHAR(120) street_address
        VARCHAR(50) city "NOT NULL"
        CHAR(2) country_id FK "NOT NULL -> COUNTRIES(country_id)"
    }

    DEPARTMENTS {
        SERIAL department_id PK
        VARCHAR(60) department_name UK "NOT NULL"
        INT location_id FK "-> LOCATIONS(location_id)"
    }

    JOBS {
        VARCHAR(20) job_id PK
        VARCHAR(80) job_title UK "NOT NULL"
        NUMERIC(10,2) min_salary "CHECK >= 0"
        NUMERIC(10,2) max_salary "CHECK >= min_salary"
    }

    EMPLOYEES {
        SERIAL employee_id PK
        VARCHAR(50) first_name "NOT NULL"
        VARCHAR(50) last_name "NOT NULL"
        VARCHAR(120) email UK "NOT NULL"
        DATE hire_date "NOT NULL"
        NUMERIC(10,2) salary "CHECK > 0"
        VARCHAR(20) job_id FK "NOT NULL -> JOBS(job_id)"
        INT department_id FK "-> DEPARTMENTS(department_id)"
    }

    DEPENDENTS {
        SERIAL dependent_id PK
        VARCHAR(50) first_name "NOT NULL"
        VARCHAR(50) last_name "NOT NULL"
        VARCHAR(30) relationship "NOT NULL"
        INT employee_id FK "NOT NULL -> EMPLOYEES(employee_id)"
    }

    REGIONS ||--o{ COUNTRIES : "1:N contains"
    COUNTRIES ||--o{ LOCATIONS : "1:N locates"
    LOCATIONS ||--o{ DEPARTMENTS : "1:N houses"
    DEPARTMENTS ||--o{ EMPLOYEES : "1:N staffs"
    JOBS ||--o{ EMPLOYEES : "1:N assigns"
    EMPLOYEES ||--o{ DEPENDENTS : "1:N sponsors"
```

### Schema Relationship Reference

| Parent Entity | Child Entity | Join Keys | Cardinality | Referential Behavior |
| :--- | :--- | :--- | :--- | :--- |
| `REGIONS` | `COUNTRIES` | `regions.region_id = countries.region_id` | `1 : N` | Restrict delete if countries exist |
| `COUNTRIES` | `LOCATIONS` | `countries.country_id = locations.country_id` | `1 : N` | Restrict delete if locations exist |
| `LOCATIONS` | `DEPARTMENTS` | `locations.location_id = departments.location_id` | `1 : N` | Set null or restrict if departments remain |
| `DEPARTMENTS` | `EMPLOYEES` | `departments.department_id = employees.department_id` | `1 : N` | Set null or restrict if employees are assigned |
| `JOBS` | `EMPLOYEES` | `jobs.job_id = employees.job_id` | `1 : N` | Restrict delete if employees hold the job |
| `EMPLOYEES` | `DEPENDENTS` | `employees.employee_id = dependents.employee_id` | `1 : N` | Cascade delete when an employee record is removed |

---

## Complete SQL Query Breakdown (33 Sections)

| # | Clause / Concept | Functional Objective | Target Tables |
| :--- | :--- | :--- | :--- |
| **01** | `SELECT` / `LIMIT` | Retrieve a 10-row sample of employee records | `employees` |
| **02** | `ORDER BY` | Sort employees chronologically by most recent `hire_date` (`DESC`) | `employees` |
| **03** | `DISTINCT` | Extract unique `first_name` values alphabetically | `employees` |
| **04** | `COUNT` | Calculate total employee headcount (`COUNT(employee_id)`) | `employees` |
| **05** | `WHERE` | Filter employees by salary thresholds (`>10000`, `>15000`) and isolate the `Sales` department | `employees`, `departments` |
| **06** | `BETWEEN` / `AND` | Identify employees hired between `1987-06-17` and `1999-01-01` earning `>10000` | `employees` |
| **07** | `LIKE` | Perform case-sensitive pattern matching on first and last names (`G%`, `F%`, `%d%`, `%t%`) | `employees` |
| **08** | `ILIKE` | Perform case-insensitive pattern matching on names (`%u%`, `%b%`) | `employees` |
| **09** | `NOT LIKE` | Exclude records containing `'c'` in `first_name` and `'m'` in `last_name` | `employees` |
| **10** | `AS` (Aliasing) | Alias `email` output column as `mail` | `employees` |
| **11** | Aggregates | Calculate rounded sum, average, min, and max salary; inspect role salary bands | `employees`, `jobs` |
| **12** | `SUBSTRING` | Extract a 3-character substring from `first_name` starting at index 3 (`LIMIT 20`) | `employees` |
| **13** | `EXTRACT` | Parse the year component (`2016`) from a literal timestamp | None (Literal) |
| **14** | `TO_CHAR` | Cast `hire_date` (`DATE`) to formatted text (`DD-MON-YYYY`) ordered newest first | `employees` |
| **15** | `CASE` / `COUNT` | Segment employee salaries into High, Medium, and Low tiers | `employees` |
| **16** | `REPLACE` | Transform `'Human Resources'` string to `'HR'` in query output | `departments` |
| **17** | `INNER JOIN` | Map employees to matching `departments`, `jobs`, and `dependents` | `employees`, `departments`, `jobs`, `dependents` |
| **18** | `FULL OUTER JOIN` | Retain all matched and unmatched rows across employee, department, job, and dependent tables | `employees`, `departments`, `jobs`, `dependents` |
| **19** | `LEFT OUTER JOIN` | Preserve all left-table rows while joining departments, jobs, and dependents | `employees`, `departments`, `jobs`, `dependents` |
| **20** | `FULL OUTER JOIN` | Additional full outer join examples across departments, jobs, and dependents | `employees`, `departments`, `jobs`, `dependents` |
| **21** | `RIGHT OUTER JOIN` | Preserve all right-table rows while joining departments, jobs, and dependents | `employees`, `departments`, `jobs`, `dependents` |
| **22** | Multi-Table `INNER JOIN` | Traverse 3-table inner joins across organizational and geographic hierarchies | `employees`, `departments`, `jobs`, `locations`, `countries`, `regions` |
| **23** | Multi-Table `FULL OUTER JOIN` | Traverse 3-table full outer joins across organizational and geographic tables | `employees`, `departments`, `jobs`, `locations`, `countries`, `regions` |
| **24** | Multi-Table `RIGHT OUTER JOIN` | Traverse 3-table right outer joins across organizational and geographic tables | `employees`, `departments`, `jobs`, `locations`, `countries`, `regions` |
| **25** | Multi-Table `LEFT OUTER JOIN` | Traverse 3-table left outer joins across organizational and geographic tables | `employees`, `departments`, `jobs`, `locations`, `countries`, `regions` |
| **26** | Scalar Subquery | Identify employees earning above the company-wide average salary | `employees`, `jobs`, `departments` |
| **27** | Filtered Subquery | Identify employees earning above the post-`1995-01-01` hire average salary | `employees`, `jobs`, `departments` |
| **28** | `VIEW` | Persist a virtual table joining employees, jobs, departments, and dependents | `employees`, `jobs`, `departments`, `dependents` |
| **29** | `GROUP BY` | Aggregate total and mean compensation by department and job title | `employees`, `departments`, `jobs` |
| **30** | `CONCAT` | Concatenate `first_name` and `last_name` into a single full-name field | `employees` |
| **31** | `RANK()` | Assign compensation rank across employees (`1, 2, 2, 4...` on ties) | `employees`, `jobs` |
| **32** | `DENSE_RANK()` | Assign contiguous compensation rank across employees (`1, 2, 2, 3...` on ties) | `employees`, `jobs` |
| **33** | `NTILE()` + CTE | Partition employees into 4 salary quartiles and compute quartile averages | `employees` |

---

## Script Audit & Maintenance Notes

Before deploying the raw SQL script to a production environment, keep the following code-review items in mind:

* **Syntax & Statement Terminators:** Remove the stray `employees.emp_no = titles.emp_no;` lines at the end of Sections **24** and **25**, and add missing semicolons (`;`) between multi-statement blocks in Sections **15**, **22**, **23**, **24**, and **25**.
* **Compensation Tier Logic (Section 15):** Update the medium salary condition from `salary <= 1000 OR salary >= 5000` to `salary >= 5000 AND salary <= 10000` so salary buckets do not overlap.
* **View Naming & Filter Alignment (Section 28):** Rename `salaries_less_than_average` to `salaries_above_average` (or invert `>` to `<`) to match the `salary > (SELECT AVG(salary) FROM employees)` filter.
* **Case-Insensitive Filtering (Section 8):** Simplify `first_name ILIKE '%u%' OR first_name ILIKE '%U%' OR last_name LIKE '%b%' OR first_name ILIKE '%B%'` to `first_name ILIKE '%u%' OR last_name ILIKE '%b%'`.
* **Duplicate Queries:** Section **17** repeats the `dependents` `INNER JOIN` query twice, and Section **20** duplicates Section **18**.

---

## Data Source

* **Interactive PostgreSQL Environment:** [OneCompiler HR Database Workspace](https://onecompiler.com/postgresql/3zwe6bbhz)

---

## Project Structure

```text
HR-DataBase-Analysis-PostgreSQL/
├── queries.sql       # Complete 33-section PostgreSQL analysis script
├── README.md         # Project documentation, ERD, and query catalog
└── LICENSE           # MIT License
```

---

## Usage

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Osama-Anmar/HR-DataBase-Analysis-PostgreSQL.git](https://github.com/Osama-Anmar/HR-DataBase-Analysis-PostgreSQL.git)
   cd HR-DataBase-Analysis-PostgreSQL
   ```

2. **Execute the SQL queries:**
   Open `queries.sql` in your preferred PostgreSQL environment (`psql`, pgAdmin, DBeaver, or DataGrip) or run it directly in the [OneCompiler PostgreSQL Workspace](https://onecompiler.com/postgresql/3zwe6bbhz).

---

## Contributing

Contributions are welcome! If you have suggestions for query optimizations, bug fixes, or new analytical scenarios:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/new-analysis`).
3. Commit your changes (`git commit -m "Add new HR analytical queries"`).
4. Push to the branch (`git push origin feature/new-analysis`) and open a Pull Request.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
