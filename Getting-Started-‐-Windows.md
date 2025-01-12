Follow these steps to deploy Flare on your local machine:

## Prerequisites
* Node.js (LTS version)

* XAMPP (Apache and MySQL)

* Python (Add to PATH during installation)

* A code editor (e.g., Visual Studio Code or PyCharm)

## Installation Steps

Download the Project: [Release Page](https://github.com/ducthepuc/Flare/releases)

### Frontend Setup:
```bash
npm install -D vite
```
```bash
npm install
```

### Python Setup:
```bash
python -m venv venv
```
```bash
.\venv\Scripts\activate
```
```bash
pip install -r requirements.txt
```

### Database Setup:

Start XAMPP and create a database named flare.

Import _dbschema.sql_ from the project folder.

### Running the Project

Run the frontend and backend using the provided scripts.

[Back to Home](https://github.com/ducthepuc/Flare/wiki/Home)
