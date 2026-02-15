# ITHelpDeskSystem Project ASPNetCore Vue

[![Build](https://img.shields.io/github/actions/workflow/status/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/Build.yml?label=build&logo=github)](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/actions)
[![License](https://img.shields.io/github/license/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue)](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue?style=social)](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/stargazers)

## Overview

A comprehensive IT helpdesk ticketing system combining ASP.NET Core backend with Vue.js frontend. This full-stack application provides complete incident management, ticket tracking, knowledge base, and reporting capabilities for IT support teams to efficiently handle service requests and technical issues.

### Key Features

- 🎫 **Ticket Management** - Create, track, and resolve support tickets
- 👥 **User Roles** - Admin, technician, and end-user permissions
- 📊 **Dashboard Analytics** - Real-time ticket statistics and metrics
- 🔔 **Notifications** - Email and in-app ticket updates
- 📚 **Knowledge Base** - Self-service documentation and FAQs
- 🏷️ **Priority Levels** - Categorize and prioritize tickets
- 💬 **Comment System** - Internal notes and user communication
- 📈 **Reporting** - Generate performance and SLA reports

## Technology Stack

- **ASP.NET Core** - Backend framework
- **Vue.js** - Frontend JavaScript framework
- **Entity Framework Core** - ORM for database operations
- **SQL Server** - Database management
- **Vuex** - State management
- **Vue Router** - Client-side routing
- **SignalR** - Real-time notifications

## Project Structure

```
ITHelpDeskSystem-Project-ASPNetCore-Vue/
├── Backend/
│   ├── Controllers/
│   ├── Models/
│   ├── Services/
│   └── Data/
├── Frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── views/
│   │   ├── store/
│   │   └── router/
├── Database/
└── README.md
```

## Quick Start

```bash
# Clone repository
git clone https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue.git

# Navigate to project
cd ITHelpDeskSystem-Project-ASPNetCore-Vue

# Backend setup
cd Backend
dotnet restore
dotnet ef database update
dotnet run

# Frontend setup (in new terminal)
cd Frontend
npm install
npm run serve

# Build for production
npm run build
```

## Author

**Dawid Olko**
- GitHub: https://github.com/dawidolko

## License

This project is licensed under the MIT License - see the LICENSE file for details.