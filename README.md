
# Telecommunication Network Analytics

## Description
Telecommunication Network Analytics is an SQL-based project designed to analyze subscriber information, network performance, call records, and data consumption.

## Features
- Manage subscriber information.
- Monitor network tower performance.
- Analyze call duration and call drops.
- Track subscriber data consumption.
- Generate network performance reports.

## Technologies Used
- SQL
- MySQL 8.0
- CSV

## Scope
- Analyzes telecommunication network performance, subscriber activity, call records, and data usage using SQL queries.
- Generates useful reports to identify network performance trends and support better network management.

## Repository Structure
```text
telecommunication-network-analytics/
│
├── database/
│   ├── schema.sql
│   └── tables.sql
│
├── queries/
│   ├── insert_queries.sql
│   ├── select_queries.sql
│   ├── update_queries.sql
│   ├── delete_queries.sql
│
├── data/
│   ├── sample_input.csv
│   └── sample_output.csv
│
├── testbench/
│   └── test_queries.sql
│
├── docs/
│   └── working_principle.md
│
├── README.md
└── LICENSE
```

## Compilation and Execution
1. Install MySQL 8.0.
2. Execute database/schema.sql.
3. Execute database/tables.sql.
4. Run queries/insert_queries.sql.
5. Execute the remaining SQL query files.
6. Run testbench/test_queries.sql.


## Working Principle

1. Store subscriber, network tower, call, and data usage details in SQL tables.
2. Use SQL queries to manage and retrieve network information.
3. Apply JOIN, SUM(), AVG(), and COUNT() to analyze network performance.
4. Generate reports on signal strength, call drops, and data consumption.


## Sample Input
| ID | Name | City | Plan |
|---|---|---|---|
| 101 | Rahul | Hyderabad | 5G |
| 102 | Priya | Bangalore | 4G |
| 103 | Arjun | Chennai | 5G |

## Sample Output
| Metric | Result |
|---|---:|
| Total Subscribers | 5 |
| Average Signal Strength | 82.10 |
| Total Data Usage | 17.00 GB |
| Total Call Drops | 7 |

## Applications
- Network performance monitoring
- Subscriber data management
- Call quality analysis
- Data consumption analysis
- Telecommunication service optimization

## Limitations
- Uses sample data instead of real-time network information.
- Does not support live network monitoring or tower tracking.
- Analysis depends on the accuracy of stored database records.
- Advanced security and graphical visualization features are not included.

## Author 
SaiAbhilekha Reddy

## Language
SQL Programming language

## Domain
Electronics and Communication Engineering(ECE)

## License
Released under the MIT License.see LICENSE
