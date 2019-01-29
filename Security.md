The technologies we are using for security include auth-guard to authorize user roles. This way certain endpoints can be accessed by certain users. The spring security team made an xml file that can use the repositories provided by spring security. When a session is invalid or invalid information is placed in a request we send the user to an error page or notify them that the information is invalid. We create a JWT (JSon web token) that will act like a cookie except with a bt of extra functionality that makes it easy to track the user information and know who is currently signed in. With this we can have users access different views based off of their credentials.

In Congnito we are using amplify that helps with authentications and lets our angular app talk to Cognito. Cognito holds our users in our user pool and allows us to use pre-built methods that will add functionality to user verification.

The flow of data goes:
Models → Token Controller → Validator → Generator → Filter → Success 
