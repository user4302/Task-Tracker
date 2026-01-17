# Vue Task Tracker 📋

A modern task management application built with Vue 3 for efficient daily task tracking and organization.

![Vue](https://img.shields.io/badge/Vue-3.2.38-4FC08D?style=flat-square&logo=vue.js&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-3.0.9-646CFF?style=flat-square&logo=vite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

## Features ✨

- ✅ **Task Creation**: Add new tasks with descriptions and due dates
- 🔔 **Reminder System**: Toggle reminders for important tasks
- 🗑️ **Task Deletion**: Remove tasks with confirmation dialog
- 📱 **Responsive Design**: Clean, mobile-friendly interface
- ⚡ **Real-time Updates**: Instant UI updates without page refresh
- 🎨 **Modern UI**: Clean, intuitive design with smooth interactions

## Tech Stack / Built With 🛠️

- **Frontend**: Vue 3 (Options API)
- **Build Tool**: Vite 3.0.9
- **Routing**: Vue Router 4.1.5
- **Styling**: Vanilla CSS with scoped styles
- **Development**: ESLint, Prettier
- **Mock API**: JSON Server 0.17.0

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn package manager
- Git for version control

## Installation 📥

```bash
# Clone the repository
git clone https://gitlab.com/user4302_Projects/coding/vue-js/task-tracker.git

# Navigate to the project directory
cd task-tracker

# Install dependencies
npm install
```

## Usage / Quick Start ⚡

```bash
# Start the development server
npm run dev

# Open your browser and navigate to http://localhost:5173
```

**Basic Usage:**
1. Click the "Add task" button to open the task form
2. Fill in task details (name, day/time, reminder)
3. Click "Save Task" to add it to your list
4. Double-click tasks to toggle reminders
5. Click the × icon to delete tasks

## Project Structure 📂

```
task-tracker/
├── src/
│   ├── components/
│   │   ├── AddTaskButton.vue    # Reusable button component
│   │   ├── AddTaskForm.vue      # Task creation form
│   │   ├── AppHeader.vue        # Application header
│   │   ├── RenderedTasks.vue    # Task list container
│   │   └── TaskCard.vue         # Individual task component
│   ├── views/
│   │   ├── AboutView.vue        # About page
│   │   └── HomeView.vue         # Home page
│   ├── router/
│   │   └── index.js             # Vue Router configuration
│   ├── assets/                  # Static assets
│   ├── App.vue                  # Root component
│   └── main.js                  # Application entry point
├── public/                      # Public assets
├── .eslintrc.cjs               # ESLint configuration
├── .prettierrc.json            # Prettier configuration
├── vite.config.js              # Vite build configuration
└── package.json                # Project dependencies
```

## Configuration 🔧

The project uses standard Vue 3 + Vite configuration. No additional environment variables are required for basic functionality.

## Development / Running Locally 🏗️

```bash
# Start development server with hot reload
npm run dev

# Lint and fix code issues
npm run lint

# Preview production build locally
npm run preview
```

## Testing 🧪

Currently, no test suite is implemented. Testing can be added using Vue Test Utils and Vitest.

## Building for Production 🏭

```bash
# Build for production
npm run build

# The build output will be in the 'dist' directory
```

## Deployment 🚀

The application can be deployed to any static hosting service:
- Netlify
- Vercel
- GitHub Pages
- GitLab Pages

Simply run `npm run build` and deploy the contents of the `dist` folder.

## Contributing 🤝

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Merge Request

For any questions, bug reports, feature requests, or security concerns, please open an issue on GitLab: https://gitlab.com/user4302_Projects/coding/vue-js/task-tracker/-/issues

## License 📄

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support & Contact 👋

For any questions, bug reports, feature requests, or security concerns, please open an issue on GitLab: https://gitlab.com/user4302_Projects/coding/vue-js/task-tracker/-/issues

No email or direct messaging support is available.

## Acknowledgments 🙏

- Vue.js team for the excellent framework
- Vite team for the fast build tool
- The open-source community for inspiration and tools
