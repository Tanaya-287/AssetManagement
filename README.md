# Asset Management System

A comprehensive solution for tracking, managing, and maintaining organizational assets throughout their lifecycle.

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Installation](#installation)
- [Usage](#usage)
- [API Documentation](#api-documentation)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Overview

The Asset Management System is designed to help organizations efficiently track and manage their physical and digital assets. From procurement to disposal, this system provides a complete lifecycle management solution with real-time tracking, maintenance scheduling, and reporting capabilities.

## Features

### Core Functionality
- **Asset Tracking**: Track assets by location, department, assignee, and status
- **Lifecycle Management**: Manage assets from acquisition through retirement
- **Maintenance Scheduling**: Schedule preventive maintenance and track service history
- **Depreciation Tracking**: Automatic depreciation calculation based on accounting methods
- **Audit Trail**: Complete history of all asset changes and transactions
- **Reporting & Analytics**: Customizable reports and dashboards

### Advanced Features
- **Barcode/QR Code Scanning**: Quick asset identification and check-in/check-out
- **Mobile Access**: Responsive design for field operations
- **Integration Capabilities**: RESTful APIs for integration with ERP, HR, and IT systems
- **Role-Based Access Control**: Granular permissions for different user types
- **Notifications & Alerts**: Automated reminders for maintenance, renewals, and expirations
- **Multi-location Support**: Manage assets across multiple sites and warehouses

### Asset Types Supported
- IT Equipment (laptops, desktops, servers, networking gear)
- Office Furniture
- Machinery & Equipment
- Vehicles
- Software Licenses
- Tools & Instruments
- Digital Assets

## Technology Stack

### Backend
- **Language**: Node.js / Python (Django/FastAPI) / Java (Spring Boot)
- **Database**: PostgreSQL / MySQL
- **API**: RESTful API with OpenAPI/Swagger documentation
- **Authentication**: JWT/OAuth 2.0
- **Caching**: Redis

### Frontend
- **Framework**: React.js / Vue.js / Angular
- **State Management**: Redux / Vuex / NgRx
- **UI Library**: Material-UI / Ant Design / Bootstrap
- **Charts**: Chart.js / D3.js / Recharts
- **Build Tools**: Webpack / Vite / Babel

### DevOps & Infrastructure
- **Containerization**: Docker
- **Orchestration**: Kubernetes
- **CI/CD**: GitHub Actions / Jenkins / GitLab CI
- **Monitoring**: Prometheus + Grafana
- **Logging**: ELK Stack (Elasticsearch, Logstash, Kibana)
- **Cloud Providers**: AWS / Azure / GCP (optional)

## Installation

### Prerequisites
- Node.js >= 16.x
- PostgreSQL >= 13.x
- Redis >= 6.x
- Git

### Backend Setup
```bash
# Clone the repository
git clone https://github.com/Tanaya-287/AssetManagement.git
cd AssetManagement/backend

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env with your database and service configurations

# Run migrations
npx prisma migrate dev

# Start the development server
npm run dev
```

### Frontend Setup
```bash
cd ../frontend
npm install
npm start
```

### Using Docker (Recommended)
```bash
docker-compose up -d
```

## Usage

### Getting Started
1. **Initial Setup**: Configure your organization details, asset categories, and locations
2. **Add Assets**: Import assets manually or via CSV import
3. **Assign Assets**: Assign assets to employees, departments, or projects
4. **Schedule Maintenance**: Set up preventive maintenance schedules
5. **Generate Reports**: Use the reporting module to gain insights

### Common Workflows
- **Asset Procurement**: Request → Approve → Receive → Tag → Assign
- **Asset Transfer**: Initiate transfer → Update location → Notify stakeholders
- **Maintenance**: Schedule → Perform → Log → Close → Notify
- **Asset Retirement**: Decommission → Wipe data → Dispose → Update records

## API Documentation

The API follows REST principles and returns JSON responses. Detailed API documentation is available at:

- **Swagger UI**: `/api/docs` (when running locally)
- **Postman Collection**: Available in the `docs/api` directory
- **OpenAPI Specification**: `openapi.yaml` in the repository root

### Key Endpoints
- `GET /api/v1/assets` - List all assets
- `POST /api/v1/assets` - Create a new asset
- `GET /api/v1/assets/{id}` - Get asset details
- `PUT /api/v1/assets/{id}` - Update asset
- `DELETE /api/v1/assets/{id}` - Delete asset
- `GET /api/v1/maintenance` - List maintenance records
- `POST /api/v1/reports/summary` - Generate summary report

## Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add some amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

### Development Guidelines
- Follow the existing code style
- Write unit tests for new functionality
- Update documentation as needed
- Ensure all tests pass before submitting

### Reporting Issues
Please use the GitHub Issues tracker to report bugs or request features. Include:
- Clear description of the issue
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable
- Environment details

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

**Tanaya** - [@Tanaya-287](https://github.com/Tanaya-287)

Project Link: [https://github.com/Tanaya-287/AssetManagement](https://github.com/Tanaya-287/AssetManagement)

---

*Last updated: September 2025*
*Version: 1.0.0*