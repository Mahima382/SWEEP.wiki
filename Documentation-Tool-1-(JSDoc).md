<h3>---Prepared by Zakia Sultana Mahima </h3> 
## 1. Introduction

Source code documentation is a fundamental practice in modern software engineering. It improves code readability, simplifies maintenance, supports team collaboration, and helps new developers understand the system more efficiently. Well-documented source code also reduces development time by providing clear explanations of functions, classes, modules, and APIs.

For the **SWEEP** project, which is developed using **JavaScript**, **React**, **Node.js**, and **Express**, **JSDoc** has been selected as the primary source code documentation tool. JSDoc automatically generates a professional HTML documentation website by extracting specially formatted comments directly from the project's JavaScript source code.

---

# 2. Why JSDoc Was Selected

JSDoc was selected after evaluating several documentation tools because it is specifically designed for JavaScript applications and integrates naturally with the project's technology stack.

The tool automatically converts documentation comments into a structured website, reducing manual documentation effort while ensuring that the documentation remains synchronized with the source code.

JSDoc supports documentation for:

- JavaScript functions
- Classes
- Modules
- React components
- Express controllers
- Middleware
- Utility functions
- Configuration files

---

# 3. Advantages of JSDoc

- Native support for JavaScript applications.
- Fully compatible with React, Node.js, and Express.
- Automatically generates professional HTML documentation.
- Documents functions, classes, objects, modules, and parameters.
- Supports reusable documentation tags such as `@param`, `@returns`, `@throws`, `@author`, and `@example`.
- Easy installation through Node Package Manager (npm).
- Reduces manual documentation effort.
- Helps maintain consistency between documentation and source code.
- Can be integrated into Continuous Integration and Continuous Deployment (CI/CD) workflows.

---

# 4. Prerequisites

Before installing JSDoc, ensure the following software is available on the development machine:

- Windows 10/11 (or another supported operating system)
- Node.js (LTS version recommended)
- npm (installed with Node.js)
- Visual Studio Code or another JavaScript IDE

Node.js can be downloaded from the official website:

> https://nodejs.org/

<img width="975" height="491" alt="image" src="https://github.com/user-attachments/assets/3dd00f49-e8c0-4e03-b216-3a7b5252e6b6" />

---

# 5. Step-by-Step Installation and Configuration

## Step 1 – Verify Node.js Installation

After installing Node.js, verify that it has been installed successfully.

```bash
node -v
```

### Purpose

This command displays the installed Node.js version and confirms that Node.js is correctly installed and accessible from the command line.

**Example Output**

```text
v24.18.0
```

>

---

## Step 2 – Verify npm Installation

Execute:

```bash
npm -v
```

### Purpose

This command verifies that the Node Package Manager (npm) is installed correctly.

npm is required to install and manage project dependencies, including JSDoc.

**Example Output**

```text
11.16.0
```


---

## Step 3 – Navigate to the Project Directory

Open the terminal and move to the project's root directory.

Example:

```bash
cd D:\SoftEng\SWEEP
```

### Purpose

All project dependencies should be installed from the project's root directory to ensure they are correctly associated with the project.


---

## Step 4 – Initialize the Project

If the project has not yet been initialized, execute:

```bash
npm init -y
```

Alternatively,

```bash
npm init
```

allows the developer to enter project information manually.

### Purpose

This command creates the **package.json** file, which serves as the project's configuration file.

The **package.json** file stores:

- Project name
- Version number
- Description
- Entry point
- Scripts
- Dependencies
- Development dependencies
- Author information
- License information

Example:

```json
{
  "name": "sweep",
  "version": "1.0.0",
  "main": "index.js",
  "license": "ISC"
}
```

<img width="839" height="95" alt="image" src="https://github.com/user-attachments/assets/4e3bb63e-be7c-4265-8cb7-ff53054e2b1f" />
<img width="839" height="604" alt="image" src="https://github.com/user-attachments/assets/dd953e53-8320-404c-a044-d784cd70808e" />


---

## Step 5 – Install JSDoc

Install JSDoc as a development dependency.

```bash
npm install --save-dev jsdoc
```

### Purpose

The `--save-dev` option installs JSDoc only for development purposes because it is not required when the application is deployed in a production environment.

During installation, npm automatically:

- Downloads the JSDoc package
- Creates the `node_modules` directory
- Generates `package-lock.json`
- Updates `package.json` by adding JSDoc to the `devDependencies` section

Installing JSDoc as a development dependency ensures that every developer working on the project uses the same version.

<img width="675" height="220" alt="image" src="https://github.com/user-attachments/assets/f0546cf4-38a3-4c35-831c-d2a8563d0c4a" />



---

## Step 6 – Verify JSDoc Installation

Execute:

```bash
npx jsdoc --version
```

### Purpose

The `npx` command executes the locally installed version of JSDoc without requiring a global installation.

This command confirms that JSDoc has been installed successfully.

**Example Output**

```text
JSDoc 4.0.5
```

<img width="585" height="60" alt="image" src="https://github.com/user-attachments/assets/e975e035-7933-4f50-bd61-254f24af7eed" />


---

## Step 7 – Add Documentation Comments

JSDoc generates documentation by reading specially formatted comments placed above source code elements.

Example:

```javascript
/**
 * Calculates the platform commission.
 *
 * @param {number} amount Transaction amount.
 * @returns {number} Calculated commission.
 */
function calculateCommission(amount) {
    return amount * 0.10;
}
```

### Commonly Used Tags

| Tag | Description |
|------|-------------|
| `@param` | Describes function parameters |
| `@returns` | Describes the return value |
| `@throws` | Documents possible exceptions |
| `@example` | Provides example usage |
| `@author` | Specifies the developer |
| `@module` | Documents a module |
| `@typedef` | Defines custom data types |

These tags improve documentation quality and make the generated documentation more informative.

---

## Step 8 – Generate Documentation

Execute:

```bash
npx jsdoc -r frontend backend -d docs
```

### Purpose

This command scans all JavaScript files in the specified directories and generates the documentation website.

### Command Explanation

| Option | Description |
|---------|-------------|
| `npx` | Executes the locally installed JSDoc package |
| `jsdoc` | Starts the documentation generator |
| `-r` | Recursively scans all subdirectories |
| `frontend backend` | Specifies the directories to document |
| `-d docs` | Saves the generated documentation inside the `docs` folder |

<img width="695" height="64" alt="image" src="https://github.com/user-attachments/assets/b2f6e9cc-4620-4277-adc3-6b72fb06da37" />

---

## Step 9 – Generated Documentation

After execution, JSDoc creates the following structure:

```text
docs/
│
├── index.html
├── classes.html
├── modules.html
├── global.html
├── fonts/
├── scripts/
└── styles/
```

### Purpose of the Generated Files

| File | Purpose |
|------|---------|
| `index.html` | Documentation home page |
| `classes.html` | Documents project classes |
| `modules.html` | Documents project modules |
| `global.html` | Lists global functions and variables |
| `fonts`, `scripts`, `styles` | Supporting website resources |

---

## Step 10 – View the Documentation Website

Open the following file in any web browser:

```text
docs/index.html
```

### Purpose

The generated website provides a structured and searchable view of the project's source code documentation, including:

- Modules
- Classes
- Functions
- Parameters
- Return values
- Descriptions

Developers can use this website as a reference while developing, maintaining, or extending the application.

---

## Step 11 – Maintaining the Documentation

Whenever new JavaScript code is added or existing code is modified:

1. Update the corresponding JSDoc comments.
2. Regenerate the documentation using:

```bash
npx jsdoc -r frontend backend -d docs
```

Keeping documentation synchronized with the source code ensures that it remains accurate and useful throughout the software development lifecycle.

---

# Summary

JSDoc provides an efficient and automated solution for documenting the SWEEP project's JavaScript codebase. By integrating documentation directly into the source code, developers can maintain accurate, professional, and up-to-date documentation with minimal additional effort.

The generated HTML documentation improves code understanding, simplifies maintenance, supports collaboration, and contributes to the long-term sustainability of the project.