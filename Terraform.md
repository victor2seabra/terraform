It is a tool used to manage resources and infrastructure via code, allowing for developers to track changes and simplify the governance and upload of resources. 

It operates in a declarative approach, that is, it is idempotent and if some changes occur they are detected and made. It describes an intended goal rather than the steps to reach that goal

The file that stores infrastructure's historic data it is named .tfstate

We can store the .tfstate in a remote repo or object store such as AWS S3 in a encoding way using, for example AWS KMS, making it safer once sensitive data are stored in it

The main purpose of Terraform is to declare resources and to achieve that we can make use of plugins named providers. With providers, such as the AWS one, a developer can interact with the AWS API in order to modify, create, destroy and update resources configurations. 

Providers are a way to interact with other services' API in a standard way using the HCL language

# General Syntax
```go
resource "aws_vpc" "main" {
  cidr_block = var.base_cidr_block
}

<BLOCK TYPE> "<BLOCK LABEL>" "<BLOCK LABEL>" {
  # Block body
  <NAME> = <EXPRESSION> # Argument
}
```

The Block Type defines a structure of configuration specific to its kind. It may be:
+ resource
+ data
+ variable
+ module
+ check
+ ephemeral
+ import
+ locals
+ moved
+ removed
+ output
+ provider
+ terraform

The Block Labels may be not present depending on the Block Type and use case

Name it is the field that will have a value (Expression) assigned to it

An expression may be a literal value, a reference to another block name, a reference to a variable and other expressions
# Style Guide

It is suggested by the Terraform docs:
+ Run `terraform fmt` and `terraform validate` before committing your code to version control.
- Use a linter such as [TFLint](https://github.com/terraform-linters/tflint) to enforce your organization's own coding best practices.
- Use `#` for single and multi-line comments.
- Use nouns for resource names and **do not include the resource type in the name.**
- Use underscores to separate multiple words in names. Wrap the resource type and name in double quotes in your resource definition.
- **Let your code build on itself: define dependent resources after the resources they reference.**
- Include a type and description for every variable.
- Include a description for every output.
- **Avoid overuse of variables and local values.**
- **Always include a default provider configuration.**
- **Use `count` and `for_each` sparingly.**