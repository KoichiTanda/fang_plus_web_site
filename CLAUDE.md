# CLAUDE.md
必ず日本語で回答してください。
This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Context

This is a web development workspace directory (website development project #30). The directory is currently empty and ready for new web development projects.

## Common Development Commands

Since this is a new workspace, the specific commands will depend on the type of web project created. Here are typical commands for common web development setups:

### For Node.js/NPM projects:
```bash
npm install           # Install dependencies
npm run dev          # Start development server
npm run build        # Build for production
npm run lint         # Run linting
npm test             # Run tests
```

### For static websites:
```bash
# Serve locally using Python
python -m http.server 8000

# Or using Node.js serve package
npx serve .
```

### For modern frontend frameworks:
```bash
# Vite-based projects
npm run dev          # Development server
npm run build        # Production build
npm run preview      # Preview production build

# Create React App
npm start            # Development server
npm run build        # Production build
npm test             # Run tests

# Next.js
npm run dev          # Development server
npm run build        # Production build
npm start            # Start production server
```

## Architecture Notes

- This workspace is intended for web development projects
- Projects may include static websites, SPAs, or full-stack applications
- Consider the Japanese context given the directory naming (マイドライブ/webサイト制作)
- Ensure proper encoding (UTF-8) for Japanese content if applicable

## Development Guidelines

- Check for existing package.json to determine the project type and available scripts
- Look for framework-specific configuration files (vite.config.js, next.config.js, etc.)
- Always run linting and type checking before considering work complete
- Use the appropriate development server for the project type
- Consider responsive design and cross-browser compatibility for web projects