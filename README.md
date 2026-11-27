# Eiseb Rangeland Manager

A commercial-grade Jakarta Servlet web application for managing rangeland camps, grazing rotations, vegetation monitoring and water infrastructure.

## Highlights

- Responsive, accessible dashboard and management UI
- Secure PBKDF2 password hashing with automatic legacy-password upgrade
- Session authentication and role-based report access
- Prepared statements and centralized JSON encoding
- Server-side input validation and consistent error handling
- Filterable reports with print and CSV export support
- Clean MySQL schema, indexes, constraints and setup scripts

## Technology stack

- Java/Jakarta EE 11 Web
- GlassFish-compatible servlet application
- NetBeans Ant project structure
- MySQL 8.x
- MySQL Connector/J 9.3.0

## Project structure

```text
Eiseb_RDMS_Updated/
├── database/                 # Schema and optional sample data
├── nbproject/                # NetBeans project metadata
├── src/java/eiseb/serv/      # Servlet, filter and utility classes
├── web/                      # JSP, HTML, CSS, JavaScript and images
│   └── WEB-INF/lib/          # MySQL JDBC driver
├── build.xml
└── README.md
```

## Security and operational notes

- Protected pages and JSON endpoints require an authenticated session.
- Manager reports are limited to `admin` and `manager` roles.
- Session cookies are HTTP-only and URL session tracking is disabled.
- Security headers include CSP, frame denial, nosniff and referrer policy.
- Deletion of camps is restricted when related operational records exist.
- Register new accounts as staff; promote trusted users to manager/admin directly in the database.
- For HTTPS production deployments, enable the `Secure` session-cookie flag at the server or load balancer.

## CSV export

The reports page exports the currently filtered camp, monitoring, grazing and water records as CSV files. CSV generation happens in the browser and preserves the current filters.

