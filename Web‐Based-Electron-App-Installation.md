# **Setting Up and Building a Web-Based Electron Application**

## **Introduction**

This document serves as a comprehensive guide for developers to properly set up and build a web-based Electron application. The goal is to provide clear, step-by-step instructions to ensure consistency and ease of development for all team members.

### **What is a Web-Based Electron Application?**
A web-based Electron application combines the power of web technologies (HTML, CSS, and JavaScript) with the native desktop features provided by the Electron framework. By wrapping a web application in Electron, developers can deliver a standalone desktop application that runs on **Windows**, **macOS**, and **Linux**.

### **Purpose of This Guide**
The purpose of this guide is to document the process of:
1. **Setting Up**: Preparing the development environment and project structure.
2. **Building**: Configuring and compiling the application for distribution.
3. **Ensuring Consistency**: Standardizing the build process for future developers.

This guide is specifically focused on **creating and packaging the Electron app**, assuming a web application (local or remote) is already developed or ready to use.

### **Who Should Use This Guide?**
This guide is intended for:
- Developers new to the project who need to understand the setup and build process.
- Experienced developers looking for a standardized process to follow.
- Anyone maintaining the application to ensure it is built and distributed correctly.

---

## **Scope of the Guide**
This guide will cover:
1. Installing and configuring Electron.
2. Setting up a project structure.
3. Loading a web application (local or remote) into the Electron app.
4. Building and packaging the application for distribution.

---

Let’s proceed to the setup process.

---

## **Prerequisites**

Before setting up the Electron application, ensure the following prerequisites are met:

### 1. **Install Node.js**
Electron is built on Node.js, so you’ll need it installed on your system.

- Download and install Node.js from the official website: [https://nodejs.org](https://nodejs.org).
- During installation, ensure the Node Package Manager (npm) is included (it is bundled with Node.js).

### **Verify the Installation**
To confirm that Node.js and npm are installed correctly, run the following commands in your terminal or command prompt:

1. Check the Node.js version:
   ```bash
   node -v
   ```
Exemple output: 
   ```bash
   v18.x.x
   ```
2. Check the nmp version: 
   ```bash
   npm -v
   ```
Exemple output: 
   ```bash
   8.x.x
   ```
### **Tips: What to Do if the Output is Not as Expected**

If the above commands don’t return the expected version numbers or result in an error:

1. **Node.js is Not Installed**:
   - Ensure you have installed Node.js from [https://nodejs.org](https://nodejs.org).
   - Re-run the installer, making sure to select the option to include `npm`.

2. **Command Not Found**:
   - Check that Node.js is added to your system’s PATH:
     - On **Windows**:
       - Open the Control Panel > System > Advanced System Settings > Environment Variables.
       - Check if `C:\Program Files\nodejs\` (or your installation path) is listed in the PATH variable.
     - On **macOS/Linux**:
       - Run `echo $PATH` to check if the Node.js installation path is included.
       - Add it manually if necessary by editing your shell configuration file (e.g., `.bashrc`, `.zshrc`).

3. **Incorrect or Old Versions**:
   - Update Node.js by downloading the latest version from the official website or using a version manager like `nvm`:
     ```bash
     nvm install latest
     ```

4. **Permission Issues**:
   - If you encounter permission errors during installation or updates, try running the commands with `sudo` (macOS/Linux) or as an Administrator (Windows).
   - Example (macOS/Linux):
     ```bash
     sudo npm install -g <package-name>
     ```

5. **Verify Node.js Installation**:
   - If reinstallation does not resolve the issue, check the installed version of Node.js by running:
     ```bash
     which node
     ```
     - This command will display the path to the Node.js executable.
     - Ensure it points to the correct installation directory.

By addressing these common issues, you should be able to successfully verify your Node.js and npm installations.
