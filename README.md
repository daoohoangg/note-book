# 📓 Modern Notebook App

A beautiful and modern online notebook built with Vue.js 3 and Tailwind CSS. This application provides a clean, intuitive interface for taking and organizing notes with a focus on excellent user experience.

## ✨ Features

- **📝 Rich Note Taking**: Create, edit, and organize notes with a clean interface
- **🔍 Smart Search**: Search through your notes by title or content
- **💾 Auto-Save**: Notes are automatically saved to localStorage
- **📱 Responsive Design**: Works seamlessly on desktop and mobile devices
- **🎨 Modern UI**: Beautiful design with smooth animations and transitions
- **⚡ Fast Performance**: Built with Vue.js 3 Composition API for optimal performance
- **🎯 Intuitive UX**: Easy-to-use interface with clear visual feedback

## 🚀 Getting Started

### Prerequisites

- Node.js (version 20.19.0 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd note-book
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

### Building for Production

```bash
npm run build
```

## 🛠️ Tech Stack

- **Vue.js 3** - Progressive JavaScript framework
- **Tailwind CSS** - Utility-first CSS framework
- **Heroicons** - Beautiful SVG icons
- **Vite** - Fast build tool and dev server
- **LocalStorage** - Client-side data persistence

## 📁 Project Structure

```
note-book/
├── public/
│   └── favicon.ico
├── src/
│   ├── App.vue          # Main application component
│   ├── main.js          # Application entry point
│   └── style.css        # Global styles and Tailwind imports
├── index.html           # HTML template
├── package.json         # Dependencies and scripts
├── tailwind.config.js   # Tailwind CSS configuration
├── postcss.config.js    # PostCSS configuration
└── vite.config.js       # Vite configuration
```

## 🎨 Design Features

- **Clean Interface**: Minimalist design with focus on content
- **Color Scheme**: Professional blue primary color with gray accents
- **Typography**: Inter font for body text, JetBrains Mono for code
- **Responsive Layout**: Sidebar that can be toggled on mobile
- **Smooth Animations**: Hover effects and transitions throughout
- **Accessibility**: Proper focus states and keyboard navigation

## 🔧 Customization

### Colors
The color scheme can be customized in `tailwind.config.js`:

```javascript
colors: {
  primary: {
    50: '#f0f9ff',
    100: '#e0f2fe',
    // ... more shades
  }
}
```

### Fonts
Font families are defined in the Tailwind config and imported in `style.css`.

## 📱 Usage

1. **Creating Notes**: Click the "New Note" button to create a new note
2. **Editing**: Click the "Edit" button to modify a note
3. **Searching**: Use the search bar to find specific notes
4. **Deleting**: Hover over a note and click the trash icon
5. **Viewing**: Click on any note in the sidebar to view it

## 🚀 Future Enhancements

- [ ] Markdown support
- [ ] Note categories and tags
- [ ] Export/import functionality
- [ ] Cloud synchronization
- [ ] Rich text editor
- [ ] Note sharing
- [ ] Dark mode
- [ ] Keyboard shortcuts

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- [Vue.js](https://vuejs.org/) for the amazing framework
- [Tailwind CSS](https://tailwindcss.com/) for the utility-first CSS
- [Heroicons](https://heroicons.com/) for the beautiful icons
- [Vite](https://vitejs.dev/) for the fast build tool
