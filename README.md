1. Set Up Your Project

Install Node.js: Ensure Node.js is installed on your system.

Create a Project Folder:

mkdir my-electron-app && cd my-electron-app
Copiar
Initialize npm:

npm init -y
Copiar
Install Electron:

npm install electron --save-dev
Copiar
2. Create the Application Files

Create main.js: This file will control the main process.

const { app, BrowserWindow } = require('electron');

const createWindow = () => {
const win = new BrowserWindow({
width: 800,
height: 600,
});
win.loadFile('index.html');
};

app.whenReady().then(() => {
createWindow();
app.on('activate', () => {
if (BrowserWindow.getAllWindows().length === 0) createWindow();
});
});

app.on('window-all-closed', () => {
if (process.platform !== 'darwin') app.quit();
});
Copiar
Create index.html: This file will serve as the UI.

<!DOCTYPE html>
<html>
<head>
<title>Electron App</title>
</head>
<body>
<h1>Hello, Electron!</h1>
<p>Welcome to your first Electron app.</p>
</body>
</html>
Copiar
3. Add Start Script

Update the scripts section in package.json:

"scripts": {
"start": "electron ."
}
Copiar
4. Run Your Application

Start the application using:

npm start
