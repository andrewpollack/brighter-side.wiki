# MERN
For BrighterSide, user accessibility and ability to quickly write down moments are key. As such, we settled on using the MERN stack. Here are some descriptions behind the key technologies and packages that power the app.

## Architecture Visual
<p align="center">
<img src="https://github.com/andrewpollack/brighter-side/blob/master/docs/design-sketches/MERN_stack.jpg?raw=true alt="Image of BrighterSide Architecture" width="600" height="800">
</p>

## React
React is our frontend framework of choice, as it allows for excellent and responsive web development. It's a popular web frontend framework that will allow for tons of potential expansions in future development.

## Express.js
Express.js is a web application framework for Node.js. For our uses, it powers our backend API calls used to coordinate the frontend and database.

## Node.js
Node.js is a JavaScript runtime environment that allows execution of JavaScript code outside of a web browser. Similar to Express.js, we use it for powering our backend API calls.

## MongoDB
MongoDB is a NoSQL database used for storing data in a form analogous to JSON files. It is quick to query and through their cloud development tool, Atlas, allows for powerful cloud storage. Additionally, it can be easily parsed using JavaScript, which will be a reoccurring language choice for the stack. Lastly, since it's a NoSQL database, we can easily adjust data fields as future needs arise.

## Mongoose
Mongoose is an Object Data Modeling (ODM) library for MongoDB and Node.js, and our main tool for interacting with the MongoDB instance through our Express.js servers.