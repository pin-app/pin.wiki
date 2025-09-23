To run Pin locally, first clone the project with something like `git clone git@github.com:pin-app/pin.git`.

### Frontend
The mobile client is built in React Native and runs using Expo. Expo allows you to view the mobile build live from your phone or from an emulator. 

Begin the Expo dev workflow with:
```bash
cd mobile            # enter the frontend directory
npm i                # install new packages
npm run start:<os>   # use node to run the program. See package.json for the available os options.
```
From there, the cli will prompt you to scan the QR code on your phone or to press a key to open an emulator.

### Backend
The backend is built in Golang and runs like any other compiled binary. The file `backend/Makefile` aliases commands to run and maintain the backend. You should read into the file yourself to see what is actually being ran.

First, start the Docker daemon, it is needed to run the database. On Mac, this will often involve starting the Docker Desktop application.

To run the backend, just
```bash
cd backend
make dev-reset # restarts the local db and compiles the go backend
```
Note that this will use default environment variables from the Makefile, verify that is your intention before continuing.