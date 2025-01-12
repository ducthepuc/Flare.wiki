Follow these steps to set up Flare on a Linux system:

## Prerequisites
* Node.js: Install the latest LTS version:

`curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -`

`sudo apt-get install -y nodejs`

* Python: Ensure Python 3 is installed:

`sudo apt update`

`sudo apt install python3 python3-venv python3-pip`

* MariaDB: Install and configure the database:

`sudo apt install mariadb-server`

`sudo systemctl start mariadb`

`sudo mysql_secure_installation`

* Create a database named flare and import the schema:

`mysql -u root -p`

`CREATE DATABASE flare;`

`USE flare;`

`SOURCE /path/to/dbschema.sql;`

`EXIT;`

## Installation Steps

1. Clone the Repository:

`git clone https://github.com/ducthepuc/Flare.git`

`cd Flare`

or just donwload from the [Releases](https://github.com/ducthepuc/Flare/releases) page

2. Frontend Setup:

`cd frontend`

`npm install`

`npm run dev`

3. Backend Setup:

`cd ../backend`

`python3 -m venv venv`

`source venv/bin/activate`

`pip install -r requirements.txt`

`python app.py`

## Running the Project:

Ensure the MariaDB server is running: `sudo systemctl start mariadb`.

Start the frontend and backend as shown above.