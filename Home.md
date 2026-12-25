# IT Help Desk System

![IT Help Desk System: a picture of the project above a band with its logo, its name and ithelpdesk.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/images/banner.jpg)

IT Help Desk System is a ticketing app for technical support requests: an ASP.NET Core 9 REST API with Entity Framework Core and MySQL, and a Vue 3 + TypeScript single-page app styled with Tailwind CSS. It covers the ticket lifecycle, role-based access for users, technicians and admins, comments and internal notes, and dashboard statistics. It was built for the Internet Applications 2 course.

Ticket lists go through one query object that combines sorting, filtering, search and pagination (called SFWP in the project docs) and returns a paged result.

**Live demo:** [ithelpdesk.dawidolko.pl](https://ithelpdesk.dawidolko.pl) · **Video demo:** [YouTube walkthrough](https://youtu.be/CjPaI4beypc)

## Features

- Ticket create, read, update, delete (delete is admin only); assignment to technicians
- Seven statuses (New, Open, InProgress, OnHold, Resolved, Closed, Reopened), four priorities, seven categories
- Overdue detection by priority: Critical 4 h, High 24 h, Medium 72 h, Low 168 h
- View counter per ticket
- Search, filters (status, priority, category, assignee, creator, overdue), sorting and pagination in one request
- JWT login and public registration (new accounts get the User role); BCrypt password hashing
- Roles: User sees own tickets, Technician sees all, Admin manages users and roles
- Public comments and internal notes on a ticket timeline
- Statistics endpoint and dashboard
- Swagger UI and `/api/health`
- Seed data: 18 users across the three roles, 20 tickets, comments
- An accessibility panel on every page (text size, contrast, font, motion)

![Dashboard with total, open, in progress, resolved, critical and overdue ticket counters and average resolution time](https://raw.githubusercontent.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/main/docs/screenshots/dashboard.webp)

![Statistics page with aggregated ticket metrics](https://raw.githubusercontent.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/main/docs/screenshots/statistics.webp)

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | .NET 9 (`net9.0`), ASP.NET Core, EF Core 8.0.11, Pomelo.EntityFrameworkCore.MySql 8.0.2, JwtBearer 9.0.10, BCrypt.Net-Next 4.0.3, Swashbuckle 7.2.0 |
| Frontend | Vue 3.3, TypeScript 5, Pinia 2, Vue Router 4, Axios, @unhead/vue, Tailwind CSS 3, Vite 4, vue-tsc |
| Database | MySQL 8.0 |
| Deploy | GitHub Actions over SSH, Docker Compose, Nginx |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

## Documentation

- Technical documentation (Polish): [`docs/README.md`](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/blob/main/docs/README.md)
- Tailwind conventions: [`docs/TAILWIND_CLASSES_GUIDE.md`](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/blob/main/docs/TAILWIND_CLASSES_GUIDE.md)
- Diagrams: [`docs/diagrams`](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/tree/main/docs/diagrams)
- Docker guide: [`.tools/docker/README.md`](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/blob/main/.tools/docker/README.md)

License: MIT, see [LICENSE](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/blob/main/LICENSE).
