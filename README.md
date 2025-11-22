# Abantor - Task Management Application

A modern task management and kanban board application built with Quasar Framework, Vue 3, and TypeScript.

## Repository

[GitHub Repository](https://github.com/Paweshashrestha/quasar)

## Features

- **Kanban Board**: Organize tasks in columns (To Do, In Progress, In Review, Done)
- **Task Management**: Create, filter, and manage tasks with labels and categories
- **Dashboard**: View daily tasks and project overview
- **Team Collaboration**: Assign tasks to team members with avatars
- **Progress Tracking**: Visual progress indicators for tasks
- **Modern UI**: Beautiful gradient design with Tailwind CSS integration
- **Responsive Layout**: Sidebar navigation with multiple sections

## Tech Stack

- **Framework**: [Quasar Framework](https://quasar.dev/) v2.16.0
- **Vue**: Vue 3.4.18 with Composition API
- **TypeScript**: TypeScript 4.5.4
- **Styling**: Tailwind CSS 3.4.3
- **Router**: Vue Router 4.0.12
- **Build Tool**: Vite (via Quasar CLI)

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js**: ^20 || ^18 || ^16
- **npm**: >= 6.13.4
- **yarn**: >= 1.21.1 (recommended)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Paweshashrestha/quasar.git
cd quasar-project
```

2. Install dependencies:
```bash
yarn
# or
npm install
```

## Development

Start the development server with hot-reload:
```bash
yarn dev
# or
npm run dev
# or
quasar dev
```

The application will open automatically in your browser at `http://localhost:9000` (or the next available port).

## Available Scripts

- `yarn dev` or `npm run dev` - Start development server
- `yarn build` or `npm run build` - Build for production
- `yarn lint` or `npm run lint` - Lint code with ESLint
- `yarn format` or `npm run format` - Format code with Prettier

## Building for Production

Build the application for production:
```bash
yarn build
# or
npm run build
# or
quasar build
```

The production build will be generated in the `dist/` directory.

## Project Structure

```
quasar-project/
├── public/              # Static assets
├── src/
│   ├── assets/         # Images and SVG icons
│   ├── components/     # Vue components
│   ├── layouts/        # Layout components
│   ├── pages/          # Page components
│   ├── router/         # Vue Router configuration
│   ├── css/            # Global styles
│   └── App.vue         # Root component
├── quasar.config.js    # Quasar configuration
├── package.json        # Dependencies and scripts
└── tsconfig.json       # TypeScript configuration
```

## Configuration

Customize the Quasar configuration in `quasar.config.js`. See the [Quasar Configuration Documentation](https://v2.quasar.dev/quasar-cli-vite/quasar-config-js) for more details.

## Browser Support

- Chrome 87+
- Firefox 78+
- Safari 13.1+
- Edge 88+

## License

This project is private and proprietary.

## Author

Pawesha <119143568+Pawesha@users.noreply.github.com>
