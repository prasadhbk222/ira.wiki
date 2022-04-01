# How to run the project:
## Front-end
* Install the Node.js version compatible with your system by following [this link](https://nodejs.org/en/download/).
* Build the front-end application with the following steps:
  * Go to the `Frontend/` directory.
  * Install dependencies using `npm install`.
  * Build the angular project using `./node_modules/.bin/ng build`.
* It will generate static files at the following location `<root_directory>/backend/static/`.
## Back-end
* Install the Golang version compatible with your system by following [this link](https://go.dev/doc/install).
* Create `.env` file to store environment variables to run the application. The format of the `.env` file is as follows:
```
SECRET_KEY=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_BUCKET=
AWS_REGION=
```
* Build the back-end application along with front-end assets embedded in it using `go build`.
* Run the application using `./ira`.
* Access the application by running `http://localhost:8080/` in your browser.