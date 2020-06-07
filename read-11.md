# Authentication

## User Modeling
some data require to have sensitive information so its the responsibility of the developer to make this information secure most information like name and address can be stored as a string and as long as the database is password protected and behind a firewall, every website must encrypt their username and password with a hash algorithm

## Cryptography
its method for encoding messages so it can read by someone who knows the information required for  decoding based on a science of decoding encrypted messages without possessing the proper key

## Hash Algorithms
it's a  Cryptographic Hash Algorithm that takes a piece of data and produces a hash if I send  the same to the algorithm it will take the same hash code  the password will be stored in the database when the user signs up the hash will compare the previously based password with the old one to authenticate the user 

## Basic Authorization
its a method that is used to send to username and password using the HTTP request the username and password will be joined by `:` then encoded by base64 then resulting value I send to the Authorization header the server will return a validation response with key or a token so that the user can send the username and password through the internet 
in-browser we have 3 types of Cryptography
* atob for decrypt 
*  btoa for encrypt
* based 64 
-encode
-decode 
## What is JSON Web Token?
its a way of securing transmitting information between parties as a JSON object

In its compact for  JSON Web Tokens consist of three parts separated by dots (.), which are:
* Header
* Payload
* Signature
