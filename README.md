# CMC Landing Page

This is the official landing page for CMC (Computer Main Centre), a Windows-first local automation console.

## About CMC

CMC is a local automation console for Windows that combines powerful tools into a single, consistent command environment:

- **Git Helpers**: Simplified GitHub publishing - upload, update, download with one command
- **File Operations**: Create, read, move, delete, zip, and unzip with simple commands
- **Fast Search**: Index your drives for instant fuzzy file search
- **Backups**: Create timestamped backups with one command
- **Disk Space Analysis**: Find space hogs with AI-powered suggestions
- **Macros & Aliases**: Create persistent command chains with variables (%DATE%, %NOW%, %HOME%)
- **Project Setup**: Scaffold web projects in seconds
- **Offline AI Assistant**: Built-in AI powered by Ollama

## Key Features

- **Git Without the Headache**: `git upload`, `git update`, `git download` - push code in seconds
- **Safety First**: Dry-Run mode, confirmation prompts, undo support
- **Fully Offline**: Works without internet after initial setup
- **Open Source**: Free and transparent

## Project Structure

```
cmc-landing/
├── index.html      # Main HTML file
├── styles.css      # CSS styles (terminal aesthetic)
├── app.js          # JavaScript interactivity
├── README.md       # This file
└── imgs/           # Image assets
```

## Development

To view the landing page locally:

1. Open the project folder
2. Open `index.html` in your browser

Or use a local development server:

```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .
```

Then visit `http://localhost:8000`

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Design

The design follows a dark terminal aesthetic inspired by the CMC console interface:

- **Background**: Deep black (#0a0a0a)
- **Primary Accent**: Cyan (#00ffff)
- **Secondary Accent**: Terminal green (#4ade80)
- **Typography**: JetBrains Mono for code, Inter for body text

## License

This landing page is provided as-is for the CMC project.

For CMC itself, see the main repository for license information.
