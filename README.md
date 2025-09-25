# Employee Portal Project

A comprehensive employee portal application built with React frontend and Node.js backend, featuring policy management, training tracking, notifications, and activity logging.

## Features

### Employee Dashboard
- **Personalized Overview**: Display pending policies, training assignments, and recent notifications
- **Quick Statistics**: Show acknowledgment status, training progress, and recent activity
- **Quick Actions**: Direct access to most common tasks like policy acknowledgments and training modules

### Policy Management
- **Searchable Policy Library**: Full-text search across policy titles, descriptions, and content
- **Advanced Filtering**: Filter by category, priority, status, and acknowledgment status
- **Policy Detail View**: Comprehensive policy display with acknowledgment functionality
- **Acknowledgment Tracking**: Timestamp tracking with automatic activity logging

### Training System
- **Training Assignment Management**: Track assigned training modules and completion status
- **Category-Based Organization**: Visual indicators for different training categories
- **Progress Tracking**: Completion statistics and progress visualization
- **Status Management**: Track assigned, in-progress, and completed training

### Notification Center
- **Comprehensive Alerts**: System notifications, policy updates, and training reminders
- **Priority Classification**: High, medium, and low priority notifications with visual indicators
- **Bulk Operations**: Mark multiple notifications as read/unread
- **Advanced Filtering**: Filter by type, priority, and read/unread status

### Profile Management
- **Personal Information Updates**: Manage contact details, department, and position
- **Security Settings**: Change password with validation and confirmation
- **Notification Preferences**: Configure email and push notification settings
- **Account Information**: View account status and last login details

### Activity Logging
- **Comprehensive Activity Tracking**: Log all user actions including logins, policy acknowledgments, and profile updates
- **Timeline View**: Chronological display of all activities with time-relative formatting
- **Activity Filtering**: Filter by activity type and time period
- **Detailed Information**: View related resources and activity details

## Technology Stack

### Backend
- **Node.js & Express**: RESTful API server with comprehensive routing
- **MongoDB & Mongoose**: Database with advanced indexing and relationships
- **JWT Authentication**: Secure token-based authentication with middleware
- **Comprehensive Validation**: Input validation and sanitization
- **Activity Logging**: Automatic logging of all user actions

### Frontend
- **React with Hooks**: Modern functional component architecture
- **React Router**: Client-side routing with protected routes
- **Axios**: HTTP client for API communication
- **Tailwind CSS**: Utility-first styling framework
- **Heroicons**: Comprehensive icon library
- **Responsive Design**: Mobile-first responsive layout

## Project Structure

```
├── backend/
│   ├── models/
│   │   ├── User.js              # Enhanced user model with preferences
│   │   ├── Policy.js            # Policy model with search indexing
│   │   ├── Notification.js      # Notification system model
│   │   ├── Training.js          # Training assignment model
│   │   └── ActivityLog.js       # Activity logging model
│   ├── routes/
│   │   ├── auth.js              # Authentication routes
│   │   └── employee.js          # Employee-specific API routes
│   ├── middleware/
│   │   └── authMiddleware.js    # JWT authentication middleware
│   └── server.js                # Express server setup
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navigation.js    # Main navigation component
│   │   │   ├── EmployeeRoute.js # Protected route wrapper
│   │   │   ├── LoadingSpinner.js # Loading state component
│   │   │   └── ErrorMessage.js  # Error display component
│   │   ├── context/
│   │   │   └── AuthContext.js   # Authentication context provider
│   │   ├── pages/
│   │   │   ├── Dashboard.js     # Employee dashboard
│   │   │   ├── Policies.js      # Policy management
│   │   │   ├── Training.js      # Training system
│   │   │   ├── Notifications.js # Notification center
│   │   │   ├── Profile.js       # Profile management
│   │   │   ├── ActivityLog.js   # Activity logging
│   │   │   ├── Login.js         # Login page
│   │   │   └── Signup.js        # Signup page
│   │   └── App.js               # Main application component
├── nginx/
│   └── nginx.conf               # Nginx configuration for production
└── scripts/
    ├── deploy-backend.sh        # Backend deployment script
    └── deploy-frontend.sh       # Frontend deployment script
```

## Database Models

### Enhanced Models with Relationships

- **User Model**: Complete profile management with notification preferences and activity tracking
- **Policy Model**: Full-text search indexing with categories, priorities, and acknowledgment tracking
- **Notification Model**: Priority-based notifications with read/unread status and bulk operations
- **Training Model**: Assignment tracking with categories, status management, and progress tracking
- **Activity Log Model**: Comprehensive activity tracking with related resource references

## API Endpoints

### Employee Routes (`/api/employee/`)

- `GET /dashboard` - Dashboard statistics and recent activity
- `GET /policies` - Policy listing with search, filtering, and pagination
- `POST /policies/:id/acknowledge` - Acknowledge a policy with activity logging
- `GET /notifications` - Notification management with filtering and bulk operations
- `PATCH /notifications/bulk-read` - Bulk mark notifications as read
- `GET /training` - Training assignment management
- `PATCH /training/:id/status` - Update training status
- `GET /activity-logs` - Activity log with filtering and pagination
- `GET /profile` - User profile information
- `PUT /profile` - Update profile information
- `PUT /profile/password` - Change password with validation

## Key Features Implementation

### Advanced Search and Filtering
- Full-text search across multiple fields
- Advanced filtering with multiple criteria
- Pagination with proper navigation
- Real-time search results

### Responsive Design
- Mobile-first approach with Tailwind CSS
- Adaptive layouts for all screen sizes
- Touch-friendly interface elements
- Consistent visual hierarchy

### Error Handling
- Comprehensive error boundaries
- User-friendly error messages
- Retry mechanisms for failed requests
- Loading states for better UX

### Security
- JWT token-based authentication
- Protected routes with middleware
- Input validation and sanitization
- Activity logging for audit trails

## Installation & Setup

### Backend Setup
```bash
cd backend
npm install
npm run dev
```

### Frontend Setup
```bash
cd frontend
npm install
npm start
```

### Environment Variables
- `MONGODB_URI`: MongoDB connection string
- `JWT_SECRET`: JWT signing secret
- `PORT`: Server port (default: 5000)

## Production Deployment

The project includes Docker configuration and deployment scripts for easy production setup with Nginx reverse proxy and PM2 process management.

## Recent Enhancements

1. **Complete Backend Refactoring**: Enhanced all models with proper relationships, indexing, and validation
2. **Comprehensive Employee Routes**: Full API implementation with advanced features
3. **Professional Frontend Components**: Production-ready React components with proper error handling
4. **Advanced UI/UX**: Consistent design patterns with loading states and error boundaries
5. **Activity Logging System**: Complete audit trail for all user actions
6. **Training Management**: Comprehensive training assignment and progress tracking
7. **Enhanced Navigation**: Responsive navigation with active state management

This employee portal represents a production-ready application with enterprise-level features and professional implementation standards.