# API_6SEM_BACK

## Requirements

Before running the project, make sure you have the following installed:

- **Python** (3.13.7)

## Installation

Follow the steps below to set up the environment and install the necessary dependencies for the project.

1. **Clone the repository** to your local machine:

    ```bash
    git clone https://github.com/QuantumBitBR/API_6SEM_BACK.git
    ```

2. **Environment Variables**

   You will needed to add the following environment variables (replace for real values):

   ```properties
   BONSAI_URL = https://1234@database-search.bonsaisearch.net:123
   DATABASE_URL = postgresql://localhost:1234/dbo
   DB_URL = 12.345.678.90
   DB_USERNAME = user
   DB_PASSWORD = password1234
   SECRET_KEY = secretkey
   ```


3. **Install the python requirements** using the fallowing command:

   ```bash
   pip install -r requirements.txt
   ```

## Running the Project

Once you finished all steps, you can run the project using the following command in the project root:

   ```bash
   python app.py
   ```

