# Project Setup Guide

## Backend Setup
1. Install Python 3.9 or above
2. Install FFmpeg and add it to system path
3. Create virtual environment
4. Install dependencies using:
   pip install -r requirements.txt
5. Configure environment variables using .env.example

## Database Setup
1. Install MySQL Server
2. Create database and table
3. Update database credentials in .env file

## Run Backend
uvicorn main:app --reload

## Frontend Setup
1. Install Node.js
2. Navigate to frontend folder
3. Install dependencies using npm install
4. Run using npm start
