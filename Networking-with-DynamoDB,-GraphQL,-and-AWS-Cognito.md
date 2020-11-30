# Introduction
[DynamoDB](https://aws.amazon.com/dynamodb/) is an Amazon NoSQL (key-value and document) database service that fast and flexible. DynamoDB has several use cases in various different industries such as Ad Tech, Retail, Banking and Finance, Media and Entertainment, Software and Internet, and much more. For our purposes, we use DynamoDB to store users, their attributes, friends and follow requests, etc. 

[GraphQL](https://graphql.org/) is a query language for APIs and allows us to run those queries with our existing data. It is very fast and reliable because it will always return to us predictable results. It will get back to us the results of the queries, and only accesses the data that we need which makes it fast and stable. We use GraphQL to model the friend relationship, and the follow/unfollow functionality between users who use our application.

[AWS Cognito](https://aws.amazon.com/cognito/) is an AWS service that is used for authentication. Cognito lets you add user registration, login, and gives the required access control to manage our web application easily. Additionally it provides us simple ways to add social sign-on into our application. We use AWS Cognito to register users with their Email/Password, Google, and Facebook. Additionally, Cognito allows you to store certain attributes for every user, and access them later. In our case, we store attributes such as Email, First Name, Last Name, Address, Roles, Education, etc.

# Use case
To model the friend relationship and the follow feature, we created several different tables inside DynamoDB using Amplify GraphQL. The list of tables for these features include:- 
### 1. User table 
* After a user registers for a new account and saves their profile information, a new row is added to the User table containing their profile information.
### 2. Friend table
* Same as the User table, the information is added to the Friend table as well when a user registers for an account and saves their profile information. 
### 3. Requests table 
* This table stores the request created when User1 tries to add User2 to their Network List. Lets say User1 navigates to the Add Users page on the application, and send a connection request to User2. This will create a request and will create 2 rows inside DynamoDB's Request table. One will be User1User2 and the other row will be User2User1. This will allow User1 to see that they sent a connection request to User2 and it is pending, and will also allow User2 to see that User1 wants to add them to their Network list, and will remain pending until it is accepted/declined. 
### 4. UserFriend table
* This table will store the friend connections once they are accepted. Continuing from the example above; If User2 accepts the friend request, then both rows from the Requests table will be deleted and two rows will added to the UserFriend table, one being User1User2 and the other being User2User1. Note that we are creating 2 rows for each request. This is due to the fact that many-to-many relationships are not supported in Amplify GraphQL.
### 5. Follow table
* If User1 wants to follow User2 and clicks the follow button, then only a single row is created in the Follow table so User2 will be able to see that User1 is following them.