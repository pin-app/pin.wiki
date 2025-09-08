To run Pin locally, first clone the project with something like `git clone git@github.com:pin-app/pin.git`.

### Frontend
The mobile client is built in React Native and runs using Expo. Expo allows you to view the mobile build live from your phone or from an emulator. 

Begin the Expo dev workflow with:
```bash
cd mobile    # enter the frontend directory
npm start    # use node to run the program
```
From there, the cli will prompt you to scan the QR code on your phone or to press a key to open an emulator.

### Backend
The backend is built in Golang and runs like any other compiled binary. The file `backend/Makefile` aliases commands to run and maintain the backend. You should read into the file yourself to see what is actually being ran.

To run the backend, just
```bash
cd backend
make run
```
Note that this will use default environment variables from the Makefile, verify that is your intention before continuing.

The server will be running now, you can check that it's working properly by pinging the health endpoint:
```bash
curl -v http://localhost:8080/health
```

### Database
The PostgreSQL instance persists application data. To develop and test many backend features, you'll want to run a local instance of the database and link it to the backend. Docker manages our database image. Together with migrations automatically ran by the backend, Docker allows the database instance to have similar behavior in various environments.

First, start the Docker daemon. On Mac, this will often involve starting the Docker Desktop application. 

Next, run the Postgres image:
```bash
cd backend
make db-up
```