# Introduction
[DynamoDB](https://aws.amazon.com/dynamodb/) is an Amazon NoSQL (key-value and document) database service that fast and flexible. DynamoDB has several use cases in various different industries such as Ad Tech, Retail, Banking and Finance, Media and Entertainment, Software and Internet, and much more. For our purposes, we use DynamoDB to store users, their attributes, friends and follow requests, etc. 

[GraphQL](https://graphql.org/) is a query language for APIs and allows us to run those queries with our existing data. It is very fast and reliable because it will always return to us predictable results. It will get back to us the results of the queries, and only accesses the data that we need which makes it fast and stable. We use GraphQL to model the friend relationship, and the follow/unfollow functionality between users who use our application.

[AWS Cognito](https://aws.amazon.com/cognito/) is an AWS service that is used for authentication. Cognito lets you add user registration, login, and gives the required access control to manage our web application easily. Additionally it provides us simple ways to add social sign-on into our application. We use AWS Cognito to register users with their Email/Password, Google, and Facebook. Additionally, Cognito allows you to store certain attributes for every user, and access them later. In our case, we store attributes such as Email, First Name, Last Name, Address, Roles, Education, etc.

# Use case
To model the friend relationship and the follow feature, we created several different tables inside DynamoDB using Amplify GraphQL. The list of tables for these features include:- 
1. User and Friend table
2. Requests table
3. UserFriend table
4. Follow table
