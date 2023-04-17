This topic matters because as technology advances and being online has been a part of our life to which we would want to be able to use remotely when using these kind of services.

Readings: 
# Cloud Security Principles and Frameworks

Below you will find reading materials and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.
Reading

## [AWS Architecture Blog - Compute Abstractions on AWS: A Visual Story](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)
Bookmark and Review

## [13 Compliance Frameworks for Cloud-based Orgs](https://www.horangi.com/blog/13-compliance-frameworks-for-cloud-based-organizations)
## [Cloud Security Alliance (CSA)](https://cloudsecurityalliance.org/)
## [Cloud Controls Matrix (CCM)](https://cloudsecurityalliance.org/research/cloud-controls-matrix/)
## [CSA Security Guidance for Cloud Computing](https://cloudsecurityalliance.org/research/guidance/)

1. Explain the levels of abstraction in AWS to someone without a technical background.
- The levels of abstraction in AWS is a service that offers a person based on what they need. 
2. What are the control plane and data plane responsible for in container abstraction?
- A containers control plane that is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers. This is also sometimes referred to as the container orchestration layer.
- A containers data plane that is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network. From a practical perspective this is typically a Linux host or less often a Windows host where the containers get started and wired to the network.

3. Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
- At re:Invent 2014, AWS introduced another abstraction layer: [AWS Lambda](https://aws.amazon.com/lambda/). Lambda is an execution environment that allows an AWS customer to run a single function. So instead of having to manage and run a full-blown OS instance to run your code, or having to track all software dependencies in a user-built container to run your code, Lambda allows you to upload your code and let AWS figure out how to run it at scale.<p>What makes Lambda so special is its event-driven model. Not only can you invoke Lambda directly (for example, via the [Amazon API Gateway](https://aws.amazon.com/api-gateway/)), but you can trigger a Lambda function upon an event in another AWS service (for example, an [upload to Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html) or a [change in an Amazon DynamoDB table](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html)).</p><p>The key point about Lambda is that you don’t have to manage the infrastructure underneath the function you are running. No need to track the status of the physical hosts, no need to track the capacity of the fleet, no need to patch the OS where the function will be running. In a nutshell, no need to spend time and money on the undifferentiated heavy lifting.</p>