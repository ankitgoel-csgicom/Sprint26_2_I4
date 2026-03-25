# Sprint Report - CEI.APAC1 26.2 I4

An interactive, modern sprint report webpage with beautiful UI and animations.

## 📁 Project Structure

```
├── index.html                  # Main HTML file
├── styles.css                  # All CSS styles and animations
├── script.js                   # JavaScript functionality
├── CEI-logo.png               # CEI logo for header
├── Burndown26.2.I4.png        # Burndown chart image
├── Velocity26.2.I4.png        # Velocity chart image
├── ItemsMoved26.2.I4.png      # Items moved to other teams
└── SPRINT_README.md           # This file
```

## 🚀 Deploying to GitHub Pages

### Method 1: Using GitHub Web Interface

1. **Create a new repository on GitHub**
   - Go to [GitHub](https://github.com) and sign in
   - Click the "+" icon in the top right and select "New repository"
   - Name your repository (e.g., `cei-sprint-report`)
   - Make it Public
   - Don't initialize with README (we already have files)
   - Click "Create repository"

2. **Upload your files**
   - On the repository page, click "uploading an existing file"
   - Drag and drop these files:
     - `index.html`
     - `styles.css`
     - `script.js`
     - `CEI-logo.png`
     - `Burndown26.2.I4.png`
     - `Velocity26.2.I4.png`
     - `ItemsMoved26.2.I4.png`
     - `SPRINT_README.md`
   - Click "Commit changes"

3. **Enable GitHub Pages**
   - Go to your repository Settings
   - Scroll down to "Pages" in the left sidebar
   - Under "Source", select "Deploy from a branch"
   - Select branch: `main` (or `master`)
   - Select folder: `/ (root)`
   - Click "Save"

4. **Access your site**
   - Wait 1-2 minutes for deployment
   - Your site will be available at: `https://yourusername.github.io/cei-sprint-report/`

### Method 2: Using Git Command Line

1. **Initialize git repository**
   ```bash
   git init
   git add index.html styles.css script.js CEI-logo.png Burndown26.2.I4.png Velocity26.2.I4.png ItemsMoved26.2.I4.png SPRINT_README.md
   git commit -m "Initial commit: Sprint Report 26.2 I4"
   ```

2. **Connect to GitHub**
   ```bash
   git remote add origin https://github.com/yourusername/cei-sprint-report.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages** (follow step 3 from Method 1)

## ✨ Features

### 6 Interactive Slides:
1. **📊 Sprint Stats** - Comprehensive sprint statistics and metrics
2. **📈 Burndown Chart** - Visual burndown chart for the sprint
3. **⚡ Velocity Chart** - Multi-iteration velocity metrics with table and visualization
4. **🔄 Items Moved** - Items transferred to other teams
5. **📝 Major Work** - Major PD and Design Spikes covered
6. **🏆 Wall of Fame** - Team recognition and AI Corner stats

### Key Features:
- ✨ Beautiful gradient animations
- 📱 Fully responsive design
- ⌨️ Keyboard navigation (Arrow keys)
- 🎨 Modern UI with hover effects
- 🚀 Fast loading and smooth transitions
- 📊 Embedded sprint charts and metrics
- 🖼️ CEI logo in header
- 📈 Velocity table with 4 iterations data
- 🤖 AI Corner with team engagement stats

## 🎮 Usage

### Navigation:
- Click the navigation buttons at the top
- Use **Arrow Left/Right** keys to navigate between slides
- Scroll to view more content on each slide
- All sprint data, charts, and images are embedded and ready to view

## 🛠️ Customization

### To modify the content:
1. Edit `index.html` for content changes
2. Edit `styles.css` for styling changes
3. Edit `script.js` for functionality changes

### To change colors:
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #7c3aed;
    /* ... more variables */
}
```

## 📊 Sprint Information

- **Sprint**: CEI.APAC1 – 26.2 I4
- **Period**: 11/Mar/26 - 24/Mar/26
- **Initial Commitment**: 30 Story Points
- **Final Commitment**: 36 Story Points
- **Delivered**: 30 Story Points
- **Carryover**: 6 Story Points
- **Success Rate**: 83.33%

## 🌟 Team Achievements

### Development & Features:
- Ambika - Feature development for 828406
- Parthiban - End to end for 828406 (Service Attributes Grouping)
- Harshita - End to end for 834546 (Customer care usage detail view)

### Spikes & Analysis:
- Raj - Spikes for 828888 and 828200
- Parthiban - Internal demo for 828194 (Idempotency Feature)

### Bug Fixes:
- Raj - Quick triaging and insights
- Gargi - ArcEvent issue resolution
- Raj & Parthiban - Verification hook issue
- Raj & Ravikiran - Additional property page fixes

### AI Engagement:
- Casual Users: Ambika, Nikhil, Raj
- Passive Users: Gargi, Harshita
- Engaged: Parthiban, Pavan (Promoted!)

## 📝 License

This project is created for internal sprint reporting purposes.

## 🤝 Support

For any issues or questions, please contact your team lead.

---

Made with ❤️ using HTML, CSS, and JavaScript
