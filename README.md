# JavaScript Base Template

This is a base template to run, test and build JavaScript code. It uses Babel to transpile modern JavaScript syntax to a version that can run in older environments.

## Requirements

- Node.js (version 12 or higher)
- npm (Node Package Manager)

## Usage

1. Install dependencies:
   ```bash
   npm install
   ```
2. Build the code:
   ```bash
   npm run build
   ```
   you should see the transpiled code in the `dist` directory.
3. Run the code:
   ```bash
   npm start
   ```
   This will build the code and then execute the `dist/index.js` file.
