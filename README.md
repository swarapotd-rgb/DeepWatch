# DeepWatch 🔒

A comprehensive security monitoring and access control system built with React and FastAPI. DeepWatch provides role-based access control, TOTP authentication, file management, agent tracking, location monitoring, and real-time security anomaly detection.

## Features

### 🔐 Authentication & Security
- **Multi-Factor Authentication (MFA)**: TOTP-based two-factor authentication
- **Role-Based Access Control (RBAC)**: Admin, File Manager, and other role-based permissions
- **JWT Token Authentication**: Secure token-based session management
- **Rate Limiting**: Protection against brute force attacks and API abuse
- **Audit Logging**: Comprehensive activity logging for all user actions
- **Anomaly Detection**: Machine learning-based security monitoring for suspicious activities

### 📁 File Management
- **Classified File System**: Secure storage and retrieval of classified documents
- **Access Control**: Role-based file access restrictions
- **File Download**: Secure file streaming with proper authorization checks

### 👥 Agent Management
- **Agent Tracking**: Monitor and manage security agents
- **Agent Details**: View detailed information about specific agents
- **Role-Based Visibility**: Different access levels for different user roles

### 📍 Location Management
- **Location Tracking**: Monitor and manage security locations
- **Location Details**: View detailed information about specific locations
- **Access Control**: Role-based location access

### 🎯 Operations Management
- **Operations Tracking**: Monitor ongoing security operations
- **Operation Details**: View detailed information about specific operations
- **Real-time Updates**: Track operation status and progress

### 📊 Security Monitoring
- **Real-time Anomaly Detection**: ML-powered detection of suspicious user behavior
- **Session Analysis**: Pattern recognition for user sessions
- **Threat Level Assessment**: Automatic threat level calculation based on activity patterns
- **Baseline Training**: Machine learning model trained on normal behavior patterns

## Tech Stack

### Frontend
- **React 18.2.0**: Modern UI library
- **Vite 5.0.0**: Fast build tool and dev server
- **React Router DOM 6.20.0**: Client-side routing
- **Tailwind CSS 3.3.5**: Utility-first CSS framework
- **QRCode React**: TOTP QR code generation

### Backend
- **FastAPI**: Modern Python web framework
- **SQLite**: Lightweight database
- **PyJWT**: JWT token handling
- **PyOTP**: TOTP authentication
- **scikit-learn**: Machine learning for anomaly detection
- **pandas & numpy**: Data processing

## Project Structure

```
deepwatch/
├── backend/                 # FastAPI backend
│   ├── main.py             # Main API application
│   ├── database.py         # Database operations
│   ├── auth.py             # Authentication utilities
│   ├── security_monitor_v2.py  # ML-based security monitoring
│   ├── log_middleware.py   # Request logging middleware
│   └── secure.db           # SQLite database (not in repo)
├── src/                    # React frontend
│   ├── pages/              # Page components
│   │   ├── LoginPage.jsx
│   │   ├── HomePage.jsx
│   │   ├── AgentsPage.jsx
│   │   ├── AgentDetailPage.jsx
│   │   ├── LocationsPage.jsx
│   │   └── OperationsPage.jsx
│   ├── utils/              # Utility functions
│   │   └── api.js          # API client
│   └── App.jsx             # Main app component
├── public/                 # Static assets
└── dist/                   # Build output (not in repo)
```

## Prerequisites

- **Node.js** 18+ and npm
- **Python** 3.8+
- **pip** (Python package manager)

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/swarapotd-rgb/DeepWatch.git
cd DeepWatch
```

### 2. Backend Setup

```bash
cd backend

# Create virtual environment (recommended)
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install fastapi uvicorn sqlite3 pyjwt pyotp scikit-learn pandas numpy python-multipart

# Initialize database (database.py will create tables on first run)
python database.py
```

### 3. Frontend Setup

```bash
# From project root
npm install
```

## Running the Application

### Start the Backend Server

```bash
cd backend
uvicorn main:app --reload --port 8000
```

The API will be available at `http://localhost:8000`

### Start the Frontend Development Server

```bash
# From project root
npm run dev
```

The frontend will be available at `http://localhost:5173`

### Start Security Monitor (Optional)

```bash
cd backend
python security_monitor_v2.py
```

This will start the ML-based anomaly detection system that monitors user activities in real-time.

## API Endpoints

### Authentication
- `POST /login` - User login with username, password, and TOTP code

### Files
- `GET /files` - List classified files (role-based)
- `GET /files/{file_id}` - Download specific file

### Agents
- `GET /agents` - List all agents (role-based)
- `GET /agents/{agent_id}` - Get agent details

### Locations
- `GET /locations` - List all locations (role-based)
- `GET /locations/{location_id}` - Get location details

### Operations
- `GET /operations` - List all operations (role-based)
- `GET /operations/{operation_id}` - Get operation details

### Audit Logs (Admin Only)
- `GET /logs` - Retrieve audit logs with optional filters

## Configuration

### Environment Variables

For production, set the following environment variables:

- `SECRET_KEY`: JWT secret key (currently hardcoded - **change in production**)
- `DATABASE_URL`: Database connection string (if using external database)

### Database

The application uses SQLite by default. The database file (`secure.db`) is created automatically on first run.

**Important**: The database contains sensitive information. Never commit it to version control.

## Security Features

### Rate Limiting
- Maximum 100 requests per 15-minute window per IP
- Maximum 50 failed login attempts per 15-minute window per IP

### Token Security
- JWT tokens expire after 1 hour
- Tokens are validated against database on each request
- Token data is verified for consistency

### Access Control
- Role-based file access (Admin, File Manager)
- Operation-level permissions
- Audit logging for all sensitive operations

## Development

### Building for Production

```bash
# Frontend
npm run build

# Backend
# Use a production ASGI server like gunicorn with uvicorn workers
gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Authors

- **swarapotd-rgb** - [GitHub Profile](https://github.com/swarapotd-rgb)

## Acknowledgments

- FastAPI for the excellent web framework
- React team for the amazing UI library
- scikit-learn for machine learning capabilities

## Support

For issues, questions, or contributions, please open an issue on the [GitHub repository](https://github.com/swarapotd-rgb/DeepWatch/issues).

---

**⚠️ Security Notice**: This is a security monitoring system. Ensure you:
- Change default secrets and keys before production use
- Use strong passwords and enable MFA for all users
- Regularly review audit logs
- Keep dependencies up to date
- Follow security best practices for deployment
