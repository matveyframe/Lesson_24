1) https://gitlab.com/dos-29-onl/docker-apps/-/tree/main/compose-apps/golang-app_01?ref_type=heads

 ```
services:
  PostgresDB:
    image: postgres:18
    container_name: PostgresDB
    volumes:
      - pgdata:/var/lib/postgresql
    env_file: .env
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${PG_USER} -d ${PG_DATABASE}"]
      interval: 3s
      timeout: 3s
      retries: 10

  Metric-app:
    image: golang:1.24.4
    container_name: Metric-App
    working_dir: /app
    volumes:
      - ./:/app
      - gomod:/go/pkg/mod
    env_file: .env
    command: sh -c "go mod tidy && go run ."
    ports:
      - "${APP_PORT}:5000"
    depends_on:
      PostgresDB:
        condition: service_healthy


volumes:
  pgdata:
  gomod:

```

ENV_FILE:
 ```
PG_HOST:PostgresDB
PG_DATABASE:goapp
PG_USER:goappuser
PG_PASSWORD:"qwer/.,m"

POSTGRES_DB=goapp
POSTGRES_USER=goappuser
POSTGRES_PASSWORD='qwer/.,m'

APP_PORT:5000
```

![](https://github.com/matveyframe/Lesson_24/blob/main/task1_result.PNG "Logo Title Text 1")


2) https://gitlab.com/dos-29-onl/docker-apps/-/tree/main/compose-apps/python-app_02?ref_type=heads
```
services:

  mongo:
    image: mongo:7
    container_name: mongoDB
    volumes:
      - mongo_data:/data/db
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped


  app:
    image: python:3.12-slim
    container_name: autoshop
    working_dir: /app
    env_file: .env
    ports:
      - "${APP_PORT}:5000"
    volumes:
      - .:/app
    command:  sh -c "pip install --no-cache-dir -r requirements.txt && python app.py"
    depends_on:
      mongo:
        condition: service_healthy
    restart: unless-stopped

volumes:
  mongo_data: {}

```

ENV_FILE:
 ```
MONGO_DATABASE=autoshop
MONGO_PORT=27017
MONGO_URI=mongodb://mongo:27017/autoshop


APP_PORT=5000
```

![](https://github.com/matveyframe/Lesson_24/blob/main/task2_result.PNG "Logo Title Text 1")


3) https://gitlab.com/dos-29-onl/log-app
```

services:
  auth_app:
    image: python:3.12-slim
    container_name: auth_app
    working_dir: /app
    ports:
      - "8081:8080"
    volumes:
      - ./auth:/app:ro
    command: python ./main.py
    restart: unless-stopped

  pay_app:
    image: python:3.12-slim
    container_name: pay_app
    working_dir: /app
    ports:
        - "8082:8080"
    volumes:
      - ./pay:/app:ro
      - ./logs:/app/logs
    command: python ./main.py
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    container_name: nginx
    ports:
      - "8080:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - auth_app
      - pay_app

```

![](https://github.com/matveyframe/Lesson_24/blob/main/task3_result.PNG "Logo Title Text 1")

