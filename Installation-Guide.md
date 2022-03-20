This wiki is about how to install bliss.

## Step 1: Clone the repo
```sh
git clone https://github.com/renzynx/bliss.git
```

## Now go you need to change directory into server folder with this command
```sh
cd bliss/server
``` 

## First and foremost, you need to fill out the credentials for the server needed to operate.
```sh
cp .env.example .env
```

The .env file might look like this
```shell
MYSQL_URL="example: mysql://user:password@host:port/database"

REDIS_URL="example: redis://user:password@host:port"

SESSION_SECRET="secret key for signing cookies: keyboard cat"

DOMAIN="your frontend domain, example: www.your-host.com"

CDN_URL="this should be your server url, example: https://api.your-host.com"

SECURE="set to anything else than "false" to enable SSL mode: false"

PORT="port for the server to start on, if you don't specify this, it will start on port 42069 example: 8080"

COOKIE_DOMAIN="for example if you are using a sub domain like "foo.bar.com" you would set this to ".bar.com"
```

## After filling out the credentiasl, we need to install the deps
```sh
yarn install
```

## Build the server
```sh
yarn build
```

## This project uses MySQL as the database and prisma as the ORM, so you need to run the migration first.
```sh
yarn migrate
```

## And now you need to run the setup to create the first admin user
```sh
yarn setup
```
It will ask you two questions: 1. What is your preferred username? 2. What is your preferred password?

### And now you just need to run the server and move on to the frontend part
In this tutorial, I will use PM2 to start the server, but feel free to use what you prefer.
```sh
pm2 start "yarn start" -n backend
```

### To move on the frontend part you need to change directory to the frontend folder with this command.
```sh
cd ../web
```

# Frontend
## First of all we also need to fill out the credentials here
```
cp .env.example .env.production
```
And fill out the credentials

### Install deps
```sh
yarn install
```

### Build the website
```sh
yarn build
```

### Start the website
```sh
pm2 start "yarn next start -p yourdesiredport" -n frontend
```
