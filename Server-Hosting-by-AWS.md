# Introduction
[Amazon Web Services (AWS)](https://aws.amazon.com) is a platform with a variety of products. The AccessMyResearch project uses a variety of these products for website hosting, account authentication, and other features. It all starts with the [Amazon Web Services SDK](https://aws.amazon.com/sdk-for-node-js), the core for all of the AWS products utilized in the project. In addition to the [AWS-SDK](https://aws.amazon.com/sdk-for-node-js), [Amplify](https://aws.amazon.com/amplify), [Amplify-Vue](https://docs.amplify.aws/start/q/integration/vue), & [Cognito-Auth](https://aws.amazon.com/cognito/getting-started) are used to implement all of the AWS features.
# Amazon Web Services SDK
This is the core dependency for the rest of the AWS dependencies. It is not used for much on its own, but its a good starting point for understanding how AWS integration works.
> See the [AWS SDK for Node.js documentation](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/getting-started-nodejs.html)
# Amplify
[AWS Amplify](https://aws.amazon.com/amplify) is a set of products and tools that enables mobile and front-end web developers to build and deploy secure, scalable full stack applications, powered by AWS. Because AccessMyResearch is a browser-based web application, [AWS Amplify](https://aws.amazon.com/amplify) is used to extend the [AWS SDK](https://aws.amazon.com/sdk-for-node-js), providing a declarative interface.
> See the [Amplify for Vue.js (legacy version) documentation](https://docs.amplify.aws/ui-legacy/q/framework/vue)

[Amplify-Vue](https://docs.amplify.aws/start/q/integration/vue) is a UI toolkit that encapsulates the [AWS-Amplify](https://aws.amazon.com/amplify) workflows into Vue.js components. It is useful for quickly creating Vue.js components that interact with AWS.
> However, this dependency has been **deprecated** and it should eventually be replaced by [@aws-amplify/ui-vue](https://docs.amplify.aws/ui/q/framework/vue).
# Cognito
Cognito is used to easily allow users to create accounts and sign-in directly within in application.
> See the documentation with the [Amazon Cognito Developer Guide](https://aws.amazon.com/cognito/getting-started)
# Certificate Manager
# What's Next?
1. **[Elasticsearch](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Elasticsearch)**
1. **[Testing with Jest](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest)**
1. **[Solving Common Issues](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues)**