# 🚀 Momentum - Project Management Dashboard

A modern, full-featured project management web application built with vanilla HTML, CSS, and JavaScript. Features authentication, project tracking, task management, team collaboration, and local data persistence.

## ✨ Features

### 🔐 Authentication
- **User Registration** - Create new accounts with email and password
- **User Login** - Secure login with persistent sessions
- **Session Management** - Automatic logout functionality
- **Local Storage** - User data persists across browser sessions

### 📊 Dashboard
- **Real-time Statistics** - Active projects, completed tasks, team size, productivity score
- **Recent Projects** - Quick overview with progress tracking
- **At-a-Glance Analytics** - All metrics in one place

### 📁 Project Management
- **Create Projects** - Add new projects with descriptions and dates
- **Progress Tracking** - Visual progress bars for each project
- **Project Cards** - Beautiful card-based layout with team assignments
- **Responsive Design** - Works seamlessly on desktop and mobile

### ✅ Task Management
- **Kanban Board** - Organize tasks in To Do, In Progress, and Done columns
- **Priority Levels** - High, Medium, and Low priority indicators
- **Task Assignment** - Assign tasks to team members
- **Drag & Drop Ready** - Structure for interactive task management

### 👥 Team Collaboration
- **Team Directory** - View all team members with roles
- **Member Profiles** - Add team members with contact info
- **Role Management** - Assign roles (Designer, Developer, Manager, etc.)
- **Quick Access** - Find team members instantly

### ⚙️ Additional Features
- **Settings Page** - Update profile information
- **Messages Section** - Ready for chat integration
- **Dark Theme** - Eye-friendly dark mode interface
- **Smooth Animations** - Polished transitions and micro-interactions
- **Modern UI** - Clean, contemporary design with gradient accents

## 🎨 Design Highlights

- **Color Scheme**: Dark theme with blue primary, pink secondary, and gold accents
- **Typography**: Modern font stack for readability
- **Responsive**: Mobile-first responsive design
- **Accessibility**: Semantic HTML and ARIA-ready structure
- **Performance**: Lightweight (~25KB) with no dependencies

## 🛠 Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Styling**: CSS Grid, Flexbox, CSS Variables
- **Storage**: Browser LocalStorage API
- **Icons**: Font Awesome 6
- **Database**: Client-side JSON storage (easily upgradeable)

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/momentum.git
   cd momentum
   ```

2. **Open the app**
   - Simply open `index.html` in your web browser
   - Or use a local server:
   ```bash
   python -m http.server 8000
   # Then visit http://localhost:8000
   ```

## 🚀 Quick Start

### Create an Account
1. Click the "Sign Up" link on the login page
2. Enter your name, email, and password
3. Click "Create Account"

### Test Account (Pre-loaded)
Use any email/password combination - new users are created on the fly:
- Email: `demo@example.com`
- Password: `password123`

### Create a Project
1. Navigate to the "Projects" page
2. Click "+ New Project"
3. Fill in project details
4. Submit and see it appear in your project list

### Create a Task
1. Go to the "Tasks" page
2. Click "+ New Task"
3. Assign it to a team member
4. Set priority and submit

### Add Team Members
1. Navigate to "Team"
2. Click "+ Add Member"
3. Enter their details and role
4. They'll appear in your team roster

## 💾 Data Storage

The app uses **Browser LocalStorage** for data persistence:
- User accounts and credentials
- Projects and tasks
- Team members
- User sessions

Data is stored locally on your device and is not sent to any server. Perfect for prototyping and personal use!

## 📈 Future Enhancements

- [ ] Backend database integration (Firebase, MongoDB, PostgreSQL)
- [ ] Real-time collaboration
- [ ] File uploads and attachments
- [ ] Email notifications
- [ ] Dark/Light theme toggle
- [ ] Export reports to PDF
- [ ] Calendar view
- [ ] Time tracking
- [ ] Advanced search and filtering
- [ ] Team permissions and roles

## 📱 Responsive Breakpoints

- **Desktop**: Full feature set (1200px+)
- **Tablet**: Optimized layout (768px - 1199px)
- **Mobile**: Stacked layout (< 768px)

## 🎯 Component Breakdown

### Navigation
- Sidebar with intuitive navigation
- Active state indicators
- Organized sections (Main, Collaboration, Account)

### Cards & Components
- Stat cards with hover effects
- Project cards with progress bars
- Task cards with priority badges
- Team member profiles

### Modals
- Create project modal
- Create task modal
- Add team member modal
- Smooth animations and backdrop

### Forms
- Input validation
- Real-time feedback
- Accessible form controls

## 🔒 Security Notes

⚠️ **Important**: This is a frontend-only demo application. For production use:
- Never store passwords in plain text
- Use a proper backend with secure authentication
- Implement proper API security
- Use HTTPS for all communications
- Add encryption for sensitive data

## 📄 License

MIT License - Feel free to use this project for personal and commercial use.

## 🤝 Contributing

Pull requests are welcome! Feel free to:
- Report bugs
- Suggest features
- Improve documentation
- Optimize performance

## 📞 Support

For issues or questions:
1. Check the code comments
2. Review the feature set in this README
3. Test in different browsers
4. Check browser console for errors

## 🎉 Credits

Built with attention to modern design principles and user experience best practices.

---

**Happy Project Managing! 🚀**
