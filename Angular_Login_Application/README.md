# Angular Login Page

A modern, responsive Angular login page application with a beautiful light blue design theme and comprehensive form validations.

## 🚀 Features

- **Modern Angular Framework**: Built with Angular 18+ using standalone components
- **Beautiful Light Blue Theme**: Professional gradient design with smooth animations
- **Form Validations**: Comprehensive client-side validation including:
  - Required field validation for email and password
  - Email format validation
  - Password minimum length validation (6 characters)
  - Real-time validation feedback with visual indicators
- **Responsive Design**: Mobile-friendly layout that works on all screen sizes
- **Clean Architecture**: Well-organized folder structure following Angular best practices
- **TypeScript Support**: Full TypeScript implementation for better code quality

## 📁 Project Structure

```
angular-login-project/
├── src/
│   ├── app/
│   │   ├── login/
│   │   │   ├── login.component.ts    # Login component logic
│   │   │   ├── login.component.html  # Login template
│   │   │   └── login.component.css   # Login styles
│   │   ├── app.component.html        # Main app template
│   │   ├── app.component.ts          # Main app component
│   │   ├── app.routes.ts            # Application routing
│   │   └── main.ts                  # Application bootstrap
│   ├── styles.css                   # Global styles
│   └── index.html                   # Main HTML file
├── angular.json                     # Angular CLI configuration
├── package.json                     # Dependencies and scripts
├── tsconfig.json                    # TypeScript configuration
└── README.md                        # This file
```

## 🛠️ Prerequisites

Before you begin, ensure you have the following installed on your system:

- **Node.js** (version 18.0 or higher)
- **npm** (comes with Node.js)
- **Angular CLI** (will be installed globally)

### Check your Node.js version:
```bash
node --version
npm --version
```

## 📦 Installation & Setup

### 1. Clone the Repository
```bash
git clone <your-repository-url>
cd angular-login-project
```

### 2. Install Angular CLI Globally
```bash
npm install -g @angular/cli
```

### 3. Install Project Dependencies
```bash
npm install
```

## 🚀 Running the Application

### Development Server
Start the development server with hot reload:
```bash
ng serve
```

The application will be available at `http://localhost:4200/`

### Custom Port
To run on a different port:
```bash
ng serve --port 4300
```

### Network Access
To allow access from other devices on your network:
```bash
ng serve --host 0.0.0.0
```

## 🔨 Building the Application

### Development Build
```bash
ng build
```

### Production Build
```bash
ng build --configuration production
```

The build artifacts will be stored in the `dist/` directory.

## 🧪 Testing the Application

### Manual Testing Checklist

1. **Navigation**: Verify the app loads at `http://localhost:4200/` and redirects to `/login`
2. **Form Validation**: Test the following scenarios:
   - Submit empty form → Should show "Email is required" and "Password is required"
   - Enter invalid email → Should show "Please enter a valid email address"
   - Enter password less than 6 characters → Should show "Password must be at least 6 characters"
   - Enter valid credentials → Should show success message
3. **UI/UX**: Verify the light blue theme and responsive design
4. **Reset Function**: Test the Reset button clears the form

### Running Unit Tests (if available)
```bash
ng test
```

### Running End-to-End Tests (if available)
```bash
ng e2e
```

## 🎨 Design Features

- **Color Scheme**: Light blue gradient background (#e3f2fd to #90caf9)
- **Typography**: Segoe UI font family for modern appearance
- **Interactive Elements**: Hover effects and smooth transitions
- **Form Styling**: Clean input fields with focus states and validation indicators
- **Responsive Layout**: Adapts to mobile and desktop screens

## 🔧 Development Commands

| Command | Description |
|---------|-------------|
| `ng serve` | Start development server |
| `ng build` | Build the project |
| `ng test` | Run unit tests |
| `ng lint` | Run linting |
| `ng generate component <name>` | Generate new component |
| `ng generate service <name>` | Generate new service |

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit your changes: `git commit -am 'Add new feature'`
4. Push to the branch: `git push origin feature/new-feature`
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Authors

- **@susmitha-crg** - Initial work and requirements
- **Devin AI** - Implementation and development

## 🆘 Troubleshooting

### Common Issues

**Issue**: `ng: command not found`
**Solution**: Install Angular CLI globally: `npm install -g @angular/cli`

**Issue**: Port 4200 already in use
**Solution**: Use a different port: `ng serve --port 4300`

**Issue**: Module not found errors
**Solution**: Delete `node_modules` and run `npm install` again

**Issue**: Build fails
**Solution**: Check for TypeScript errors and ensure all dependencies are installed

### Getting Help

If you encounter any issues:
1. Check the Angular documentation: https://angular.dev
2. Review the console for error messages
3. Ensure all prerequisites are properly installed
4. Try clearing the npm cache: `npm cache clean --force`

## 🔄 Version History

- **v1.0.0** - Initial release with login page and validations
  - Angular 18+ implementation
  - Light blue design theme
  - Form validations
  - Responsive design
  - Git repository setup

---

**Happy Coding! 🎉**
