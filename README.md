# SynergySphere - Frontend MVP

A modern, mobile-first React application for project and task management with a clean, intuitive interface.

## 🚀 Features

### Authentication
- **Login/Sign Up**: Clean authentication forms with validation
- **Forgot Password**: Password reset functionality
- **User Profile**: Profile management with settings

### Project Management
- **Project Dashboard**: Overview of all projects with progress tracking
- **Project Creation**: Modal-based project creation with name and description
- **Project Detail View**: Detailed project view with tabs for tasks, members, and overview
- **Project Cards**: Visual project cards with progress bars and statistics

### Task Management
- **Task List/Board**: Filterable and sortable task views
- **Task Creation**: Comprehensive task creation with assignee, due date, and status
- **Task Detail**: Full task detail view with inline editing
- **Status Management**: To Do, In Progress, Done status tracking
- **Due Date Tracking**: Visual indicators for overdue and upcoming tasks

### Navigation & Layout
- **Mobile-First Design**: Responsive design optimized for mobile devices
- **Bottom Navigation**: Mobile bottom navigation bar
- **Desktop Sidebar**: Desktop sidebar navigation
- **Floating Action Buttons**: Quick access to create actions

### UI/UX Features
- **Smooth Animations**: CSS transitions and animations
- **Status Badges**: Color-coded status indicators
- **Progress Tracking**: Visual progress bars for projects
- **Avatar System**: User avatars throughout the interface
- **Modal System**: Consistent modal dialogs for forms
- **Form Validation**: Real-time form validation with error messages

## 🛠️ Tech Stack

- **React 18**: Modern React with hooks
- **React Router 6**: Client-side routing
- **TailwindCSS**: Utility-first CSS framework
- **Context API**: State management
- **Responsive Design**: Mobile-first approach

## 📱 Responsive Design

- **Mobile**: Bottom navigation, floating action buttons, stacked layouts
- **Tablet**: Optimized grid layouts, larger touch targets
- **Desktop**: Sidebar navigation, wider layouts, hover states

## 🎨 Design System

### Colors
- **Primary**: Blue color scheme (#3b82f6)
- **Secondary**: Gray color scheme for neutral elements
- **Status Colors**: Green (done), Blue (in progress), Gray (todo), Red (overdue)

### Components
- **Buttons**: Primary, secondary, outline, ghost, danger variants
- **Forms**: Input, textarea, select with validation states
- **Cards**: Consistent card design with hover effects
- **Modals**: Centered modals with backdrop
- **Avatars**: Circular avatars with fallback initials
- **Status Badges**: Rounded badges with color coding

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd synergysphere-frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000`

### Available Scripts

- `npm start`: Start development server
- `npm build`: Build for production
- `npm test`: Run tests
- `npm eject`: Eject from Create React App

## 📁 Project Structure

```
src/
├── components/
│   ├── auth/           # Authentication components
│   ├── dashboard/      # Dashboard components
│   ├── layout/         # Layout components (header, sidebar, navigation)
│   ├── projects/       # Project management components
│   ├── tasks/          # Task management components
│   ├── profile/        # User profile components
│   └── ui/             # Reusable UI components
├── context/            # React Context for state management
├── data/               # Dummy data and mock data
└── App.js              # Main application component
```

## 🔧 Configuration

### TailwindCSS
The project uses TailwindCSS with custom configuration:
- Custom color palette
- Custom animations
- Component classes for consistency

### State Management
Uses React Context API with useReducer for state management:
- User authentication state
- Projects and tasks data
- UI state (modals, current selections)

## 📱 Mobile Features

- **Touch-Friendly**: Large touch targets and gestures
- **Bottom Navigation**: Easy thumb navigation
- **Floating Actions**: Quick access to primary actions
- **Responsive Typography**: Optimized text sizes for mobile
- **Swipe Gestures**: Natural mobile interactions

## 🎯 Key Features Implemented

### ✅ Authentication
- [x] Login form with validation
- [x] Sign up form with validation
- [x] Forgot password flow
- [x] User profile management

### ✅ Project Management
- [x] Project list/dashboard
- [x] Project creation modal
- [x] Project detail view with tabs
- [x] Project progress tracking

### ✅ Task Management
- [x] Task list with filtering and sorting
- [x] Task creation modal
- [x] Task detail view with editing
- [x] Status management
- [x] Due date tracking

### ✅ Navigation & Layout
- [x] Mobile bottom navigation
- [x] Desktop sidebar
- [x] Responsive header
- [x] Floating action buttons

### ✅ UI/UX
- [x] Mobile-first responsive design
- [x] Smooth animations and transitions
- [x] Consistent design system
- [x] Form validation
- [x] Modal system
- [x] Status indicators

## 🔮 Future Enhancements

- **Backend Integration**: Connect to real API endpoints
- **Real-time Updates**: WebSocket integration for live updates
- **File Attachments**: Task and project file management
- **Team Collaboration**: Real-time collaboration features
- **Advanced Analytics**: Project and task analytics
- **Mobile App**: React Native mobile application
- **Offline Support**: PWA capabilities

## 📄 License

This project is licensed under the MIT License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

---

**SynergySphere** - Project Management Made Simple 🚀
