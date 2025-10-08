# Customer Support Ticketing System

A complete MERN stack application for managing customer support tickets with real-time messaging capabilities using Socket.IO.

## Features

### 🎯 Core Features
- **User Authentication**: JWT-based authentication with role-based access control
- **Role Management**: Customer, Agent, and Admin roles with different permissions
- **Ticket Management**: Create, update, assign, and track support tickets
- **Real-time Messaging**: Chat-style conversation interface with Socket.IO
- **File Attachments**: Support for file uploads (planned)
- **Dashboard Analytics**: Statistics and insights for different user roles

### 👥 User Roles

#### Customer
- Create and track support tickets
- View ticket history and status
- Chat with support agents
- Update profile information

#### Agent
- View assigned tickets and unassigned tickets
- Update ticket status and priority
- Respond to customer inquiries
- Internal messaging with other agents

#### Admin
- Manage all users and tickets
- Assign tickets to agents
- View system analytics and reports
- User management (create, update, delete users)

### 🛠 Technical Features
- **Frontend**: React.js with TailwindCSS for modern UI
- **Backend**: Node.js with Express.js
- **Database**: MongoDB with Mongoose ODM
- **Real-time**: Socket.IO for live updates
- **Authentication**: JWT tokens with bcrypt password hashing
- **Validation**: Input validation on both client and server
- **Error Handling**: Comprehensive error handling and user feedback
- **Responsive Design**: Mobile-friendly interface

## Tech Stack

### Frontend
- **React.js** - UI library
- **TailwindCSS** - Utility-first CSS framework
- **React Router** - Client-side routing
- **Axios** - HTTP client
- **React Hook Form** - Form handling
- **React Hot Toast** - Notifications
- **Headless UI** - Accessible UI components
- **Heroicons** - Icon library
- **Socket.IO Client** - Real-time communication

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **Socket.IO** - Real-time communication
- **JWT** - Authentication tokens
- **bcryptjs** - Password hashing
- **Express Validator** - Input validation
- **CORS** - Cross-origin resource sharing
- **dotenv** - Environment variables

## Project Structure

```
customer-support-ticketing/
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   ├── Ticket.js
│   │   └── Message.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── tickets.js
│   │   ├── messages.js
│   │   └── users.js
│   ├── middleware/
│   │   └── auth.js
│   ├── utils/
│   │   └── jwt.js
│   ├── server.js
│   ├── package.json
│   └── .env
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── contexts/
│   │   ├── utils/
│   │   ├── App.js
│   │   └── index.js
│   ├── public/
│   ├── package.json
│   └── .env
└── README.md
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud instance)
- npm or yarn package manager

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**
   Create a `.env` file in the backend directory:
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/customer-support-db
   JWT_SECRET=your_jwt_secret_key_here_make_it_very_long_and_secure
   NODE_ENV=development
   FRONTEND_URL=http://localhost:3000
   ```

4. **Start the server**
   ```bash
   # Development mode
   npm run dev
   
   # Production mode
   npm start
   ```

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**
   Create a `.env` file in the frontend directory:
   ```env
   REACT_APP_API_URL=http://localhost:5000/api
   REACT_APP_SOCKET_URL=http://localhost:5000
   ```

4. **Start the development server**
   ```bash
   npm start
   ```

The application will be available at:
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

## Demo Accounts

For testing purposes, you can create demo accounts or use the demo login buttons:

### Admin Account
- Email: admin@demo.com
- Password: admin123

### Agent Account
- Email: agent@demo.com
- Password: agent123

### Customer Account
- Email: customer@demo.com
- Password: customer123

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update user profile
- `PUT /api/auth/change-password` - Change password

### Tickets
- `GET /api/tickets` - Get tickets (with filtering)
- `GET /api/tickets/:id` - Get single ticket
- `POST /api/tickets` - Create new ticket
- `PUT /api/tickets/:id` - Update ticket
- `PUT /api/tickets/:id/assign` - Assign ticket to agent
- `DELETE /api/tickets/:id` - Delete ticket (admin only)
- `GET /api/tickets/stats/overview` - Get ticket statistics

### Messages
- `GET /api/messages/ticket/:ticketId` - Get messages for ticket
- `POST /api/messages` - Create new message
- `PUT /api/messages/:id` - Update message
- `DELETE /api/messages/:id` - Delete message
- `GET /api/messages/unread/count` - Get unread message count

### Users (Admin only)
- `GET /api/users` - Get all users
- `GET /api/users/:id` - Get single user
- `POST /api/users` - Create new user
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user
- `GET /api/users/agents` - Get agents list
- `GET /api/users/stats/overview` - Get user statistics

## Socket.IO Events

### Client to Server
- `join_ticket` - Join ticket room for updates
- `leave_ticket` - Leave ticket room
- `new_message` - Send new message
- `ticket_status_update` - Update ticket status

### Server to Client
- `message_received` - New message received
- `status_updated` - Ticket status updated
- `ticket_assigned` - Ticket assigned to agent
- `new_ticket` - New ticket created
- `message_updated` - Message edited
- `message_deleted` - Message deleted

## Deployment

### Backend Deployment (Railway/Render)

1. **Prepare for deployment**
   - Ensure all environment variables are set
   - Update CORS settings for production domain
   - Set NODE_ENV to 'production'

2. **Deploy to Railway**
   ```bash
   # Install Railway CLI
   npm install -g @railway/cli
   
   # Login and deploy
   railway login
   railway init
   railway up
   ```

3. **Deploy to Render**
   - Connect your GitHub repository
   - Set environment variables in Render dashboard
   - Deploy with automatic builds

### Frontend Deployment (Netlify/Vercel)

1. **Build the application**
   ```bash
   npm run build
   ```

2. **Deploy to Netlify**
   - Drag and drop the `build` folder to Netlify
   - Or connect GitHub repository for automatic deployments
   - Set environment variables in Netlify dashboard

3. **Deploy to Vercel**
   ```bash
   # Install Vercel CLI
   npm install -g vercel
   
   # Deploy
   vercel --prod
   ```

### Environment Variables for Production

#### Backend
```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
NODE_ENV=production
FRONTEND_URL=https://your-frontend-domain.com
```

#### Frontend
```env
REACT_APP_API_URL=https://your-backend-domain.com/api
REACT_APP_SOCKET_URL=https://your-backend-domain.com
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For support and questions:
- Create an issue in the GitHub repository
- Contact the development team
- Check the documentation and FAQ

## Roadmap

### Upcoming Features
- [ ] File attachment support
- [ ] Email notifications
- [ ] Advanced search and filtering
- [ ] Ticket templates
- [ ] Knowledge base integration
- [ ] Multi-language support
- [ ] Advanced analytics and reporting
- [ ] Mobile app (React Native)
- [ ] Integration with third-party services
- [ ] Automated ticket routing

### Version History
- **v1.0.0** - Initial release with core features
- **v1.1.0** - Real-time messaging with Socket.IO
- **v1.2.0** - Enhanced UI/UX and mobile responsiveness
#   c u s t o m e r - s u p p o r t - t i c k e t i n g  
 