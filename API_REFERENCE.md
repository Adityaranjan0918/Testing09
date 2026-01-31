**FuturaWeb API Documentation**
================================

Welcome to the FuturaWeb API documentation! This comprehensive starter kit provides access to 25+ web development projects, 100+ files, and extensive resources to help you unlock the power of web development.

**Core Function Signatures**
---------------------------

### `getProjectList()`

Returns a list of all available projects in the FuturaWeb starter kit.

* **Parameters:** None
* **Return Value:** A list of project names (strings)

### `getProjectFiles(projectName)`

Returns a list of files associated with a specific project.

* **Parameters:**
	+ `projectName` (string): The name of the project
* **Return Value:** A list of file names (strings)

### `getFileContents(projectName, fileName)`

Returns the contents of a specific file from a project.

* **Parameters:**
	+ `projectName` (string): The name of the project
	+ `fileName` (string): The name of the file
* **Return Value:** The contents of the file (string)

**API Endpoints**
-----------------

### `GET /projects`

Returns a list of all available projects in the FuturaWeb starter kit.

* **Response:** A JSON array of project names (strings)

Example Response:
```json
[
  "Brian - Personal Portfolio",
  "Business website model",
  "Cafe Website",
  ...
]
```

### `GET /projects/:projectName/files`

Returns a list of files associated with a specific project.

* **Path Parameters:**
	+ `projectName` (string): The name of the project
* **Response:** A JSON array of file names (strings)

Example Response:
```json
[
  "index.html",
  "script.js",
  "style.css",
  ...
]
```

### `GET /projects/:projectName/files/:fileName`

Returns the contents of a specific file from a project.

* **Path Parameters:**
	+ `projectName` (string): The name of the project
	+ `fileName` (string): The name of the file
* **Response:** The contents of the file (string)

**Code Usage Examples**
------------------------

### Python

```python
import requests

# Get the list of projects
response = requests.get('https://api.futuraweb.com/projects')
projects = response.json()

# Get the files for a specific project
response = requests.get(f'https://api.futuraweb.com/projects/Brian - Personal Portfolio/files')
files = response.json()

# Get the contents of a specific file
response = requests.get(f'https://api.futuraweb.com/projects/Brian - Personal Portfolio/files/index.html')
file_contents = response.text
```

### JavaScript

```javascript
const axios = require('axios');

// Get the list of projects
axios.get('https://api.futuraweb.com/projects')
  .then(response => {
    const projects = response.data;
    console.log(projects);
  });

// Get the files for a specific project
axios.get('https://api.futuraweb.com/projects/Brian - Personal Portfolio/files')
  .then(response => {
    const files = response.data;
    console.log(files);
  });

// Get the contents of a specific file
axios.get('https://api.futuraweb.com/projects/Brian - Personal Portfolio/files/index.html')
  .then(response => {
    const fileContents = response.data;
    console.log(fileContents);
  });
```

**Configuration Guide**
----------------------

To get started with the FuturaWeb API, follow these steps:

1. **Register for an API key**: Visit the FuturaWeb website and register for an API key.
2. **Set up your environment**: Install the necessary dependencies (e.g., `requests` in Python or `axios` in JavaScript) to make API requests.
3. **Use the API endpoints**: Use the API endpoints and core functions provided in this documentation to access the FuturaWeb resources.

**Note:** This API documentation is subject to change. Make sure to check the FuturaWeb website for the latest updates and documentation.