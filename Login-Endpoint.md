# Login Endpoint

## Introduction

Login has been implemented by using a Token. We don't use session cookies for handling login. The client needs to send a request to the server with a username and password. The server authenticates the request and if valid reply back with the token. 

## Getting Started

### Step 1: Request token 

`Method : POST
"url": "http://localhost:8080/authenticate",`

You need to send, username and password in body of the request. For example : 

 `{
    "username": "username",
    "password": "password"
}`


