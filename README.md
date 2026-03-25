# Weather-Based Order Delay System

This project uses the OpenWeatherMap API to check weather conditions for different cities and determine if an order should be delayed.

## Features
- Parallel API fetching using asyncio
- Weather-based delay logic
- Error handling for invalid cities
- AI-generated apology messages
- Secure API key management using .env

## Tech Stack
- Python
- aiohttp
- asyncio
- OpenWeatherMap API

## How it works
- Reads orders from orders.json
- Fetches weather for each city in parallel
- Marks orders as Delayed if weather is Rain, Snow, or Extreme
- Saves updated results to orders_updated.json
