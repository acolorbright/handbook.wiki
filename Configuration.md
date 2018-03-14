[Project configuration should be done via environment variables](https://12factor.net/config). On Heroku, this means setting config variables. Locally, `.env` files should be used. Python apps can read these variables via `os.getenv('VAR_NAME')`, and Node apps via `process.env` / using [dotenv](https://github.com/motdotla/dotenv).

