Follow these steps to set up Flare on a Linux system:

## Prerequisites
* Node.js: Install the latest LTS version:
```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
```
```bash
sudo apt-get install -y nodejs
```

* Python: Ensure Python 3 is installed:
```bash
sudo apt update
```
```bash
sudo apt install python3 python3-venv python3-pip
```

* MariaDB: Install and configure the database:
```bash
sudo apt install mariadb-server
```
```bash
sudo systemctl start mariadb
```
```bash
sudo mysql_secure_installation
```

* Create a database named flare and import the schema:
```bash
mysql -u root -p
```
```bash
CREATE DATABASE flare;
```
```bash
USE flare;
```
```bash
SOURCE /path/to/dbschema.sql;
```
```bash
EXIT;
```

## Installation Steps

1. Clone the Repository:
```bash
git clone https://github.com/ducthepuc/Flare.git
```
```bash
`cd Flare`
```
or just donwload from the [Releases](https://github.com/ducthepuc/Flare/releases) page

2. Frontend Setup:
```bash
cd frontend
```
```bash
npm install
```
```bash
npm run dev
```

3. Backend Setup:
```bash
cd ../backend
```
```bash
python3 -m venv venv
```
```bash
source venv/bin/activate
```
```bash
`pip install -r requirements.txt`
```
```bash
`python app.py`
```

## Running the Project:

Ensure the MariaDB server is running: 
```bash
sudo systemctl start mariadb
```

Start the frontend and backend as shown above.

[Back to Home](https://github.com/ducthepuc/Flare/wiki/Home)