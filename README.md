# Turflow

Turflow is a community-focused sports turf booking platform that helps people discover sports venues and book playing slots more easily.

The project is built to be free and useful for the community. Developers, designers, testers, venue owners, and sports enthusiasts are welcome to suggest improvements, report issues, and contribute changes.

## Current features

- Browse sports venues and featured turfs
- Search for turf names
- Explore venues by sport, including cricket, football, and pickleball
- View venue details and booking options
- Manage bookings through the application
- React frontend with a dark sports-focused theme
- Node.js and Express backend with MySQL persistence
- Docker Compose configuration for local development

## Technology

- Frontend: React 18, React Scripts, React Icons
- Backend: Node.js, Express, CORS, MySQL2
- Database: MySQL
- Local orchestration: Docker Compose

## Repository structure

```text
turflow/
├── frontend/           # React application
├── backend/            # Node.js/Express API
├── docker-compose.yml  # Local service configuration
└── README.md
```

## Getting started

### Prerequisites

- Node.js 18 or later
- npm
- MySQL 8 or a compatible MySQL server

### Run the frontend

```bash
cd frontend
npm install
npm start
```

The frontend runs at [http://localhost:3000](http://localhost:3000). Configure its backend URL in `frontend/.env`:

```env
REACT_APP_API_BASE_URL=http://localhost:8000
```

### Run the backend

```bash
cd backend
npm install
npm start
```

The API runs on port `8000` by default. Configure database access with environment variables before starting the backend:

```env
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=your_database
DB_USER=your_user
DB_PASS=your_password
ADMIN_USERNAME=your_admin_username
ADMIN_PASSWORD=your_admin_password
```

Never commit passwords, API keys, or production credentials to the repository.

### Docker

The repository includes a Docker Compose file for local development. Review its database and environment settings for your local setup before running:

```bash
docker compose up --build
```

## Contributing

Contributions are welcome. You can help by reporting bugs, suggesting features, improving accessibility, adding tests, improving documentation, fixing bugs, or adding integrations.

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Open a pull request with a clear description.

## Community commitment

Turflow is intended to remain free for community use. The goal is to make turf discovery and booking more accessible while creating a project that people can learn from and improve together.

> To make the legal terms of reuse explicit, add a formal open-source license such as the MIT License in a `LICENSE` file. Until then, verify the repository's licensing terms before redistributing the code.

## Future Vision

Our vision is to build a reliable, accessible, and community-driven sports booking ecosystem where players can easily connect with venues, discover new sports facilities, and enjoy a seamless booking experience.

Let's build Turflow together!

## Roadmap

- Online payments and booking confirmations
- Turf-owner dashboards
- Better availability and calendar management
- Notifications and reminders
- Automated tests and CI
- More sports and venue discovery options

## License

A formal open-source license is planned. See the Community commitment section above. 
Yet to be Published

## Notes

When in doubt, reach out to Aseem Sharma
