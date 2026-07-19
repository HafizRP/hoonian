# 🏠 Hoonian - Property Marketplace & Bidding Platform

Hoonian is a property marketplace platform with a bidding system that allows users to bid on properties in real-time and automatically generates invoices for successful transactions.

## ✨ Features

### 🏘️ Property Management
- **Property Listings**: Browse and search properties
- **Property Details**: Complete property details with a photo gallery
- **Property Types**: House, Apartment, Land, etc.
- **Owner Management**: Manage the properties you own

### 💰 Bidding System
- **Real-time Bidding**: Real-time bidding system
- **Bid Status**: Leading, Outbid, Accepted
- **Bid Management**: Manage incoming and outgoing bids
- **Auto Status Update**: Status automatically changes when a new bid is placed

### 📄 Invoice System
- **Auto Generate**: Automatic invoice generation for accepted transactions
- **PDF Export**: Download invoices in professional PDF format
- **Tax Calculation**: Automatic tax calculation (10%)
- **Payment Tracking**: Track payment status
- **Invoice Status**: Draft, Sent, Paid, Overdue

### 👥 User Management
- **User Registration**: Register with email or Google OAuth
- **User Profiles**: Manage user profiles
- **Role Management**: Admin and User roles
- **Google OAuth**: Fast login with Google

### 🎛️ Admin Dashboard
- **Dashboard Analytics**: Transaction and property statistics
- **User Management**: Manage all users
- **Property Management**: Manage all properties
- **Transaction Management**: Monitor all transactions
- **Invoice Management**: Generate and manage invoices
- **DataTables**: Export data to Excel, PDF, Print

## 🛠️ Tech Stack

### Backend
- **Laravel 10**: PHP Framework
- **PHP 8.2**: Programming Language
- **MariaDB 10.11**: Database
- **Redis**: Cache & Session Storage

### Frontend
- **Blade Templates**: Laravel templating engine
- **Bootstrap 5**: CSS Framework
- **jQuery**: JavaScript library
- **DataTables**: Advanced tables
- **SweetAlert**: Beautiful alerts

### Libraries
- **Laravel Socialite**: Google OAuth
- **DomPDF**: PDF generation
- **Laravel Sanctum**: API authentication

### DevOps
- **Docker**: Containerization
- **Docker Compose**: Multi-container orchestration
- **Nginx**: Web server
- **PHP-FPM**: PHP processor

## 📦 Installation

### 🚀 Quick Start (Recommended)

**For server deployment, read:** [`SERVER_DEPLOYMENT.md`](SERVER_DEPLOYMENT.md) ⭐

```bash
# 1. Setup environment
cp .env.example .env
nano .env  # Edit configuration

# 2. Run with Docker
chmod +x docker.sh
./docker.sh setup

# 3. Access application
# http://localhost:8004
```

### Local Development

#### Prerequisites
- PHP 8.2+
- Composer
- Node.js & NPM
- MySQL/MariaDB
- Redis (optional)

#### Steps
```bash
# Clone repository
git clone <repository-url>
cd hoonian

# Install dependencies
composer install
npm install

# Setup environment
cp .env.example .env
php artisan key:generate

# Configure database in .env
# DB_DATABASE=hoonian
# DB_USERNAME=root
# DB_PASSWORD=your-password

# Run migrations
php artisan migrate

# Seed database (optional)
php artisan db:seed

# Create storage link
php artisan storage:link

# Start development server
php artisan serve
```

Access: http://localhost:8000

### Docker Deployment

**📖 Complete Documentation:**
- **[Quick Start](QUICKSTART.md)** - 5-minute quick guide
- **[Server Deployment](SERVER_DEPLOYMENT.md)** - Complete guide for server deployment (Indonesian)
- **[Docker Deployment](DOCKER_DEPLOYMENT.md)** - Detailed Docker documentation

#### Quick Start with Docker
```bash
# Setup environment
cp .env.example .env

# Edit .env with Docker configuration
# DB_HOST=mariadb (or host.docker.internal for external DB)
# REDIS_HOST=redis

# Build and start
./docker.sh setup

# Or manually:
docker compose build
docker compose up -d
docker compose exec app php artisan migrate --force
```

Access: http://localhost:8004

#### Docker Helper Commands
```bash
./docker.sh start       # Start containers
./docker.sh stop        # Stop containers
./docker.sh logs        # View logs
./docker.sh migrate     # Run migrations
./docker.sh shell       # Access container
./docker.sh help        # Show all commands
```

## 📚 Documentation

- **[🚀 Quick Start](QUICKSTART.md)** - Get started in 5 minutes
- **[🖥️ Server Deployment](SERVER_DEPLOYMENT.md)** - Complete deployment guide (ID)
- **[🐳 Docker Deployment](DOCKER_DEPLOYMENT.md)** - Detailed Docker setup
- **[📄 Invoice System](INVOICE_SYSTEM.md)** - Invoice & PDF system
- **[🗄️ External Database](EXTERNAL_DATABASE.md)** - External database setup
- **[⚡ Quick Deploy](QUICK_DEPLOY.md)** - Quick deploy to server

## 🔑 Default Credentials

After database seeding:

**Admin Account:**
- Email: admin@hoonian.com
- Password: password

**User Account:**
- Email: user@hoonian.com
- Password: password

⚠️ **Important**: Change default passwords in production!

## 🎯 Usage Guide

### For Users

1. **Register/Login**
   - Register with email or Google OAuth
   - Verify email (if required)

2. **Browse Properties**
   - View property listings
   - Filter by type, price, location
   - View property details

3. **Place Bid**
   - Click "Place Bid" on a property
   - Bid automatically using the property price
   - Bid status: Leading/Outbid

4. **Manage Bids**
   - View incoming bids (selling)
   - View outgoing bids (buying)
   - Accept/Decline bids

### For Admins

1. **Dashboard**
   - View overall statistics
   - Monitor recent activity

2. **Manage Properties**
   - CRUD properties
   - Upload property images
   - Set property status

3. **Manage Transactions**
   - Monitor all transactions
   - Filter by status, date
   - Export data

4. **Generate Invoice**
   - Select accepted transaction
   - Click "Generate Invoice"
   - PDF automatically downloaded
   - Mark as paid after payment

## 🔧 Configuration

### Environment Variables

```env
# App
APP_NAME=Hoonian
APP_ENV=production
APP_DEBUG=false
APP_URL=http://localhost

# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=hoonian
DB_USERNAME=root
DB_PASSWORD=

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=
```

### Invoice Tax Rate

Edit in `app/Http/Controllers/InvoiceController.php`:
```php
$taxRate = 10; // 10% tax
```

## 🚀 Deployment

### Production Checklist

- [ ] Set `APP_ENV=production`
- [ ] Set `APP_DEBUG=false`
- [ ] Generate strong `APP_KEY`
- [ ] Configure database
- [ ] Setup mail server
- [ ] Configure Google OAuth
- [ ] Setup SSL/TLS
- [ ] Configure backups
- [ ] Setup monitoring
- [ ] Change default passwords

### Optimization

```bash
# Clear caches
php artisan optimize:clear

# Cache config, routes, views
php artisan optimize

# Generate autoload
composer dump-autoload --optimize
```

## 📸 Screenshots

(Add screenshots here)

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

## 📝 License

This project is proprietary software.

## 👨‍💻 Developer

Developed by [Your Name]

## 📧 Support

For support, email support@hoonian.com

---

**Made with ❤️ using Laravel**
