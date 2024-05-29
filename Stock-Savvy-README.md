# Stock Savvy

![Screenshot 2024-05-04 120749](https://github.com/JosephCassell/StockSavvy/assets/131495429/13b875d5-2174-4784-ba9d-4122112a10b1)

Stock Savvy is a clone application of stock trading site Robinhood, aimed at providing users with a platform to manage their stock portfolios and watchlists. It features a backend built with Flask and SQLAlchemy, utilizing Alembic for database migrations. The frontend is developed using React with Vite, and state management is handled by Redux Thunks. You can find a live version of the application [here](https://stocksavvy-d9kn.onrender.com).

## Features

- **User Authentication**: Secure login and registration system for user management.
![Screenshot 2024-05-04 120006](https://github.com/JosephCassell/StockSavvy/assets/131495429/b28f054d-1273-438e-9098-a855eb1c2189)
![Screenshot 2024-05-04 120017](https://github.com/JosephCassell/StockSavvy/assets/131495429/1a6a97e1-2d56-494f-837e-bb9318e066c9)
- **Balance Management**: Users can add funds to their balance for stock trading.
![Screenshot 2024-05-04 120822](https://github.com/JosephCassell/StockSavvy/assets/131495429/3fe2c066-6cfc-4308-baa5-bf9d3114139d)
![Screenshot 2024-05-04 225854](https://github.com/JosephCassell/StockSavvy/assets/131495429/8b20a650-4010-424e-8d4b-a0bba9ea6cf0)
- **Stock Trading**: Buy and sell stocks with real-time price updates using the Financial Modeling Prep API. Specify a quantity and buy with enough in user balance or sell up to the amount of shares a user has.
![Screenshot 2024-05-04 225725](https://github.com/JosephCassell/StockSavvy/assets/131495429/7f9eddbe-1fce-4baa-8823-ce5511a839e0)
- **Portfolio Management**: Users can create, manage, and view their stock portfolios.
![Screenshot 2024-05-06 180332](https://github.com/JosephCassell/StockSavvy/assets/131495429/e8ee2d59-0820-4e06-8f0e-f627c69a77ec)
![Screenshot 2024-05-06 180346](https://github.com/JosephCassell/StockSavvy/assets/131495429/4fe0b63d-c975-42f6-83e6-a212159f92f0)
![Screenshot 2024-05-06 182606](https://github.com/JosephCassell/StockSavvy/assets/131495429/adc6f727-cba3-4ba9-9347-e158d9ea2ab3)
- **Watchlists**: Track and manage stocks without owning them by adding them to watchlists.
![Screenshot 2024-05-06 182730](https://github.com/JosephCassell/StockSavvy/assets/131495429/43b79a59-2b4c-4994-8626-64c3ba1899cc)
![Screenshot 2024-05-06 182622](https://github.com/JosephCassell/StockSavvy/assets/131495429/4810d828-e5b9-42eb-8dac-9da81763b3f2)
![Screenshot 2024-05-06 182641](https://github.com/JosephCassell/StockSavvy/assets/131495429/e209b9a5-926e-45b6-8e1a-9c58fb80acda)
- **Real-time Stock Data**: Live stock data including price changes and company information fetched from the Financial Modeling Prep API.
- **Data Visualization**: Stock price trends over time displayed using Recharts.
![Screenshot 2024-05-04 225654](https://github.com/JosephCassell/StockSavvy/assets/131495429/80e0a9bf-0896-4755-8315-b730a0a2adde)

## Get Started

1. `git clone https://github.com/JosephCassell/StockSavvy.git`
2. `cd StockSavvy`
3. create a .env file based off of:
```
SECRET_KEY=<secret_key>
DATABASE_URL=sqlite:///dev.db
SCHEMA=<schema_name>
```
4. `pipenv install -r requirements.txt` for flask backend
5. `pipenv shell`, `flask db upgrade`, `flask seed all` to run migrations and seeders in a virtual environment
6. `flask run` to start backend application
7. `cd react-vite`
8. `npm i` for react frontend
9. `npm run build` to create dist folder
10. `npm run dev` to start frontend application

## Usage

After launching the application:
- **Landing Page**: Guests will be navigated to the landing page to log in or sign up.
- **Dashboard**: Once logged in, access features like adding to balance, searching for stocks, buying and selling stocks.
- **Profile Page**: Access tabs for portfolios, watchlists, and owned stocks.