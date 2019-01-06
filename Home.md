The flask-dynamodb-sessions module is a drop-in replacement for Flask's built-in SecureCookieSession.
The difference being that your session data will now be stored in a DynamoDB table vs the client's browser as an encrypted cookie.

The flask-dynamodb-sessions module serializes your sessions data using cPickle so you may store objects in your session as long as the object supports the pickle interface.