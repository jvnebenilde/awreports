## About the AdventureWorks Reporting System

This repository hosts the final project of Group 1 Section BTIS1 (20261) for Data Optimization and Administration under De La Salle-College of Saint Benilde.

## Building and installation
| ❗❗❗ <br> This project requires an existing copy of the AdventureWorks2019 database running on Microsoft SQL Server 2022. This repository contains neither the database nor Microsoft SQL Server 2022 which you will have to install and configure separately. <br>❗❗❗ |  
|--|

This project has not been deployed to a live environment, thus you will need to download this repository in order to run it. This can be done via git.
```
git clone https://github.com/jvnebenilde/awreports
```

After you have the project folder downloaded, make sure you have python3 on your system and then enter the virtual environment.
```
source .venv/bin/activate
```

Once the virtual environment is running, ensure that all necessary pip package dependencies are installed.
```
pip install -r requirements.txt
```

Finally, create a file named .env and make sure to satisfy the required variables, an example .env file could look like this
```
# The host IP of the Microsoft SQL Server 2022 instance
AW_DB_HOST=127.0.0.1

# The host port of the SQL Server instance
AW_DB_PORT=1433

# The name of the AdventureWorks database on SQL Server
AW_DB_NAME=AdventureWorks2019

# The user name used to connect to SQL Server
AW_DB_USER=sa

# The password used to connect to SQL Server
AW_DB_PASSWORD='A_Strong_Password'

# Whether you want django to provide detailed messages for errors
DEBUG=True
```

After set-up is complete, run the program via manage.py
```
python manage.py runserver
```
