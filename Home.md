The flask-dynamodb-sessions module is a drop-in replacement for Flask's built-in SecureCookieSession.
The difference being that your session data will now be stored in a DynamoDB table vs the client's browser as an encrypted cookie.

Session are serialized using cPickle (the pickled data is then base64 encoded to be saved in dynamo as a string).
As a result you are able to save objects in your session if the object supports the pickle interface.

## Quickstart

Create the table in dynamodb

AWS CLI
```
aws --endpoint http://0.0.0.0:8989 dynamodb create-table --key-schema "AttributeName=id,KeyType=HASH" --attribute-definitions "AttributeName=id,AttributeType=S" --provisioned-throughput "ReadCapacityUnits=5,WriteCapacityUnits=5" --table-name flask_sessions
```

```

Install the module w/pip

```pip install flask-dynamodb-session```
