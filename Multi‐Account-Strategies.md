The practice of using multiple accounts has many advantages:
1. group workloads based on business purposes and ownership
1. centralize logging
1. constrain access to sensitive data
1. limit the scope of impact from adverse events
1. manage costs better
1. distribute AWS service quotas and API request rate limits


Businesses need to ensure they have a [foundation on AWS](https://docs.aws.amazon.com/whitepapers/latest/establishing-your-cloud-foundation-on-aws/welcome.html) for their cloud environment. One important aspect of their foundation is to organize their AWS environment by following a multi-account strategy.

By using multiple AWS accounts to help isolate and manage your business applications and data, you can optimize across most of the 
[AWS Well-Architected Framework](http://aws.amazon.com/architecture/well-architected/) pillars—including operational excellence, security, reliability, and cost optimization.

# IAM Roles, Trust Relationships and Permissions


AWS Identity and Access Management (IAM) roles support the multi-account strategy. IAM roles facilitate cross-account access for the other accounts. The roles provide cross-account access without needing to create static credentials for each account, such as IAM users.


## IAM Role

- An IAM role is an identity that you can create in your account, and it has specific permissions
- An IAM role has some similarities to an IAM user. Roles and users are both AWS identities with permissions policies that determine what the identity can or can’t do in AWS
- Instead of being uniquely associated with one person, a role can be assumed by anyone who needs it
- A role doesn’t have standard long-term credentials (such as a password or access keys) associated with it. Instead, when you assume a role, it provides you with temporary security credentials for your role session.

Roles can be used by the following entities:
  - An IAM user in the same AWS account as the role
  - An IAM user in a different AWS account than the role
  - An AWS service, such as EC2 or Lambda
  - An external user who was authenticated by an external identity provider (IdP) service that’s compatible with Security Assertion Markup Language (SAML) 2.0, OpenID Connect (OIDC), or a custom-built identity broker.

When you work with AWS, you should also be familiar with the following terms, which are related to IAM roles.


### AWS service role

An AWS service role is a role that a service assumes to perform actions in your account on your behalf. When you set up some AWS service environments, you must define a role for the service to assume. This service role must include all the permissions that the service needs to access the AWS resources that it must work with. Service roles vary from service to service, but many allow you to choose your permissions if you meet the documented requirements for that service. You can create, modify, and delete a service role from within IAM.

### AWS service-linked role

An AWS service-linked role is a unique type of service role that’s linked directly to an AWS service. Service-linked roles are predefined by the service, and they include all permissions that the service needs to call other AWS services on your behalf. The linked service also defines how you create, modify, and delete a service-linked role. A service might automatically create or delete the role. It might allow you to create, modify, or delete the role as part of a wizard or process in the service. Or it might require you to use IAM to create or delete the role. Regardless of the method, service-linked roles make setting up a service easier because you don't need to manually add the necessary permissions.

### Delegation

Delegation is the granting of permissions to someone to allow access to resources that you control. Delegation involves setting up a trust between two accounts. The first account is the account that owns the resource (the trusting account). The second account is the account that contains the users that need to access the resource (the trusted account). The trusted and trusting accounts can be any of the following:
 - The same account
 - Separate accounts that are both under your organization's control
 - Two accounts owned by different organizations

To delegate permissions to access a resource, you create an IAM role in the trusting account that has two 
[policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_terms-and-concepts.html#term_policy) attached. The permissions policy grants the user of the role the needed permissions to carry out the intended tasks on the resource. The trust policy specifies which trusted account members are allowed to assume the role.

When you create a trust policy, you can’t specify a wildcard (*) as a principal. 

The trust policy is attached to the role in the trusting account, and comprises half of the permissions. The other half is a permissions policy that’s attached to the user in the trusted account. The permissions policy allows that user to switch to (or assume) the role. A user who assumes a role temporarily gives up his or her own permissions, and instead takes on the role’s permissions. When the user exits (or stops using) the role, their original user permissions are restored. An additional parameter that’s called external ID can help ensure the secure use of roles between accounts that are not controlled by the same organization.

### Federation

Federation is the creation of a trust relationship between an external IdP and AWS. Users can sign in to a web identity provider, such as Login with Amazon, Facebook, Google, or any IdP that is compatible with OIDC. Users can also sign in to an enterprise identity system that’s compatible with SAML 2.0, such as Microsoft Active Directory Federation Services. When you use OIDC and SAML 2.0 to configure a trust relationship between these external IdPs and AWS, the user is assigned to an IAM role. The user also receives temporary credentials that allow the user to access your AWS resources.

### Federated user

Instead of creating an IAM user, you can use existing identities from AWS Directory Service, your enterprise user directory, or a web identity provider. These identities are known as federated users. AWS assigns a role to a federated user when access is requested through an identity provider.

### Trust policy

A trust policy is a JSON policy document where you define the principals that you trust to assume the role. A role trust policy is a required, resource-based policy that’s attached to a role in IAM. The principals that you can specify in the trust policy include users, roles, accounts, and services.

### Permissions boundary

A permissions boundary is an advanced feature where you use policies to limit the maximum permissions that an identity-based policy can grant to a role. You can’t apply a permissions boundary to a service-linked role.

### Principal
A principal is an entity in AWS that can perform actions and access resources. A principal can be an AWS account root user, an IAM user, or a role.

For more information, see : [Roles terms and concepts](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_terms-and-concepts.html)
