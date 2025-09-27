# API_6SEM_BACK - Backend

## Requirements

Before starting, make sure the following is installed:

- **Python** (3.13.7)

## Installation Steps

Follow the steps below to set up the environment and install the necessary dependencies for the project.

1. Clone the repository:

    ```bash
    git clone https://github.com/QuantumBitBR/API_6SEM_BACK.git
    ```

2. Configure environment variables

  Create a .env file in the project root (or configure variables in your system) with the following values. Replace the placeholders with your actual configuration:

   ```properties
   BONSAI_URL = https://1234@database-search.bonsaisearch.net:123
   DATABASE_URL = postgresql://localhost:1234/dbo
   DB_URL = 12.345.678.90
   DB_USERNAME = user
   DB_PASSWORD = password1234
   SECRET_KEY = secretkey
   ```


3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Running the Project

From the project root, run:

   ```bash
   python app.py
   ```

# API_6SEM_FRONT - Frontend

## Requirements

Before starting, make sure the following is installed:

- **NodeJS** (v24.6.0)
- **Git**

## Installation Steps

1. Clone the repository:

    ```bash
    git clone https://github.com/QuantumBitBR/API_6SEM_FRONT.git
    ```

2. Navigate to the project folder and install dependencies:

   ```bash
   cd API_6SEM_FRONT/helpAi/
   npm install
   ```

## Running the Frontend

Start the development server with:

   ```bash
   npm run dev
   ```
Access the application at: https://localhost:5173/

