# 1. Prerequisites
```bash
# Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Node.js, PostgreSQL v14.5, Redis
brew install node
brew install postgresql@14
brew install redis

# Start PostgreSQL and Redis
brew services start postgresql@14
brew services start redis

# Create database user
sudo -u postgres createuser -s root -P

# Set the password to "root" when prompted for a password (no quotes)

# Set up the database
createdb cubedesk -U root
```

# 2. Setup development environment
```bash
# Change to the directory where you want the CubeDesk codebase to exist. Example:
cd ~/Desktop

# Clone the CubeDesk repository
git clone https://github.com/kash/cubedesk.git

# Install yarn
npm install --global yarn

# Install all packages
yarn

# Update .default.env name
mv .default.env .env


```

# 3. Start coding


Stripe webhook setup

-   Install Stripe CLI: `brew install stripe/stripe-cli/stripe`
-   Login to Stripe: `stripe login`
-   Forward webhooks to your local machine: `stripe listen --forward-to http://localhost:3000/api/stripe-webhook`
-   Trigger event, ex: `stripe trigger subscription_schedule.canceled`
    -   Optional: override customerId: `stripe trigger subscription_schedule.canceled --add subscription_schedule.canceled:customer=cus_LTTtUOyKZzEhhn`