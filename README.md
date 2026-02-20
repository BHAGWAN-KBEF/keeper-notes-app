# 📝 Keeper App

A Google Keep clone built with React that allows you to create, view, and delete notes with a clean and intuitive interface.

## ✨ Features

- ✅ Create notes with title and content
- ✅ Delete notes with a single click
- ✅ Clean, Google Keep-inspired UI
- ✅ Material-UI icons and components
- ✅ Responsive design
- ✅ Real-time note management
- ✅ Smooth animations with Zoom effects

## 🛠️ Tech Stack

- **Frontend**: React 16.8.6
- **UI Library**: Material-UI (MUI)
- **Icons**: Material-UI Icons
- **Styling**: CSS3
- **State Management**: React Hooks (useState)

## 📋 Prerequisites

- Node.js (v14 or higher)
- npm or yarn

## 🚀 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/keeper-app.git
   cd keeper-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open in browser**
   - The app will automatically open at `http://localhost:3000`

## 📖 Usage

1. **Create a Note**: 
   - Click on the input area
   - Enter a title and content
   - Click the "Add" button

2. **Delete a Note**:
   - Click the "DELETE" button on any note card

## 📁 Project Structure

```
Keeper/
├── public/
│   ├── index.html          # HTML template
│   └── styles.css          # Global styles
├── src/
│   ├── components/
│   │   ├── App.jsx         # Main app component
│   │   ├── Header.jsx      # Header component
│   │   ├── Footer.jsx      # Footer component
│   │   ├── CreateArea.jsx  # Note creation form
│   │   └── Note.jsx        # Individual note component
│   └── index.js            # App entry point
└── package.json            # Dependencies
```

## 🎨 Components

### App.jsx
Main component that manages the state of all notes and handles add/delete operations.

### CreateArea.jsx
Form component for creating new notes with title and content fields.

### Note.jsx
Individual note card component with delete functionality.

### Header.jsx
App header with branding.

### Footer.jsx
App footer with copyright information.

## 🔧 Available Scripts

- `npm start` - Runs the app in development mode
- `npm build` - Builds the app for production
- `npm test` - Runs the test suite
- `npm eject` - Ejects from Create React App (one-way operation)

## 🎯 Key Features Explained

### State Management
Uses React Hooks (`useState`) for managing notes array and form inputs.

### Material-UI Integration
- `AddIcon` for the add button
- `DeleteIcon` for delete functionality
- `Fab` (Floating Action Button) for modern UI
- `Zoom` for smooth animations

### CRUD Operations
- **Create**: Add new notes via CreateArea component
- **Read**: Display all notes in the main view
- **Delete**: Remove notes by index

## 🌟 Future Enhancements

- [ ] Edit existing notes
- [ ] Color-coded notes
- [ ] Search functionality
- [ ] Local storage persistence
- [ ] Note categories/tags
- [ ] Archive notes
- [ ] Pin important notes

## 📝 License

MIT License - feel free to use this project for learning and personal use.

## 🙏 Acknowledgments

- Inspired by Google Keep
- Built with React and Material-UI
- Created as part of a web development learning journey

## 📧 Contact

Feel free to reach out for questions or suggestions!

---

**Note**: This is a learning project demonstrating React fundamentals, component composition, and state management.
