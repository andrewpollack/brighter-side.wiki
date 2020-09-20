# Postman
Postman allows for testing API calls for backend development. BrighterSide has a Postman team setup with test API calls for each endpoint. To gain access to the team, message us and we can get you setup.

## Postman Collections
For simplicity in testing between Local and AWS setups, we have two folders for each set of endpoints: local endpoints, and AWS endpoints. Here is an example of what a local endpoint can look like:

<p align="center">
<img src="https://github.com/andrewpollack/brighter-side/blob/master/docs/onboarding/Postman.png?raw=true" alt="Image of Postman Setup" width="1500" height="500">
</p>



We differentiate these two setups, as it can be important to test locally for rapid iteration before pushing to the AWS setup.

**Note:** most queries require some sort of token authentication, so this is provided through the body parameter. This body parameter will contain a token for a test user, which will ensure that the connection between front and backend user authentication is maintained. 