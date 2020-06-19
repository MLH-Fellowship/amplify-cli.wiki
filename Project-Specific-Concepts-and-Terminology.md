This page serves as a home for high-level descriptions and explanations for concepts and terms that appear throughout the project.

# ToC

- [Concepts](#concepts)
    - [Resource](#resource)
    - [Provider](#provider)
    - [Plugin](#plugin)
    - [Category](#category)
    - [AWS CloudFormation](#aws-cloudformation)
- [Terminology](#terminology) 

# Concepts

## Resource

Resources are kind of like the "tangibles" that you get as a customer of a cloud service provider.

### Examples

- An S3 bucket
- A DynamoDB table
- An RDS instance
- A lambda function

## Provider

A provider is responsible for provisioning resources in the cloud on your behalf.

Providers stand up resources in the cloud with the IAM user that you create when you initialize a new Amplify project with `$ amplify init`. Amplify can only perform actions and provision resources that the IAM user it's performing actions through has permissions to do. To avoid situations where Amplify can't do what you've asked it to do, when you create a new IAM user with `$ amplify init`, Amplify tries to set that user up with administrator access to all AWS services by default. The roles and permissions attached to that IAM user may be changed at any time, though; after all, the IAM user that Amplify walks you through creating is no different than any other IAM user.

Providers don't stand up resources in any kind of special way. In fact, what providers do under the covers is no different than what you may do manually in the AWS management console as an AWS customer.

### Examples

In the case of this project, there's only one example: **CloudFormation is your provider.**

CloudFormation is just another AWS service that can also be set up and interacted with manually. Amplify just interacts with CloudFormation behind the scenes so that you don't have to learn the nuances of CloudFormation as an Amplify user.

## Plugin

Plugins facilitate Amplify commands that you run in a shell. They are responsible for implementing or supporting functionality that Amplify expects any and every plugin to be able to perform.

Plugins have to conform to particular protocols and interfaces. You can kind of think of plugins as the product of the CLI codebase conforming to a modular organizational scheme. A specific example is that each plugin module must have an `executeAmplifyCommand()` function which expects a `Context` object as an argument.

The CLI ships with some "official" plugins which support all of the CLI's out-of-the-box functionality. Anyone can make their own plugins for the CLI if those plugins conform to all of those aforementioned protocols and interfaces.

### Examples

Take a look at the [docs on plugins](https://docs.amplify.aws/cli/usage/plugin) for a list of the "official" plugins.

## Category

A category describes a collection of [Resources](#resource) offered either by one particular AWS service or a few AWS services that work together. Categories line up with the types of things that Amplify can do for you and your application, like setting up persistent storage (the "storage" category) or making it easy to set up user authentication and authorization (the "auth" category).

### Examples

- analytics
- api
- auth
- function
- hosting
- interactions
- notifications
- predictions
- storage

## AWS CloudFormation

Service that helps by doing the dirty work when it comes to setting up and managing multiple Amazon Web Services. 

This is done by creating "templates", which describe the AWS [Resources](#resource) (and their properties) that you want to manage (e.g. Amazon EC2 instances or Amazon RDS DB instances), and CloudFormation does the job of provisioning and configuring these resources automatically.

AWS Cloudformation works with _templates_ and _stacks_ - you create [Templates](#templates) to describe your AWS resources and their properties and use [Stacks](#stacks) to provide the resources that are described inside of the template.

The complete user guide can be found [here](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html).

### Templates

JSON or YAML formatted text files that AWS CloudFormation uses as a blueprint for building your specified AWS [Resources](#resource).

You can specify multiple resources inside a single template file.

### Stacks

A single unit containing related resources specified on a templates file.

# Terminology

Nothing to talk about yet.