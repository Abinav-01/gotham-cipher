# Riddler's Cipher

A web application built with React, TypeScript, Vite, and Tailwind CSS. The project features a frontend interacting with an AWS-based backend (Lambda, Step Functions, DynamoDB).

## Features
- Interactive UI built with React and shadcn/ui.
- Backend powered by AWS Serverless Architecture (Lambda, DynamoDB).
- Authentication and User Progress tracking.
- Audio generation using AWS Polly (text-to-speech riddles).

## Prerequisites
- Node.js (v18 or higher recommended)
- npm or yarn or bun
- AWS Account (for backend deployment)

## Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone <YOUR_GIT_URL>
   cd <YOUR_PROJECT_NAME>
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Environment Variables:**
   Copy the example environment file and fill in your credentials.
   ```bash
   cp env.example .env
   ```
   *Note: Ensure `.env` is never committed to version control.*

4. **Start the development server:**
   ```bash
   npm run dev
   ```

## Deployment Guides
For detailed instructions on deploying the different parts of this application, refer to the following guides included in the repository:
- [Frontend Deployment Guide](./FRONTEND_DEPLOYMENT_GUIDE.md)
- [AWS Step Functions Deployment Guide](./AWS_STEP_FUNCTIONS_DEPLOYMENT_GUIDE.md)
- [DynamoDB Setup](./DYNAMODB_SETUP.md)
- [Riddle Delivery Setup](./RIDDLE_DELIVERY_README.md)

## Tech Stack
- **Frontend**: React, TypeScript, Vite, Tailwind CSS, shadcn/ui
- **Backend/Cloud**: AWS Lambda, DynamoDB, AWS Polly
- **State/Query Management**: React Query (@tanstack/react-query)
- **Routing**: React Router DOM

## Security Notes
- Hardcoded passwords and secrets have been actively removed and checked.
- Always use `.env` files or AWS Secrets Manager / Parameter Store for secrets in production.
