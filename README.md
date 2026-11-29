# Online Book Store on AWS

**A Spring Boot web app on a production-style AWS stack.** It runs on an auto-scaled EC2 fleet behind a load balancer, built from Packer golden images, deployed with CircleCI and CodeDeploy, monitored with CloudWatch, and uses a serverless password-reset flow (SNS → Lambda → SES, with DynamoDB).

> Built for Northeastern University's CSYE 6225 cloud computing course (Summer 2020).

## Architecture

```mermaid
flowchart LR
    user(["Users"]) -->|"HTTPS"| r53["Route 53"]
    r53 --> alb

    subgraph vpc["VPC (Terraform)"]
        direction LR
        alb["Application Load Balancer<br/>HTTPS listener"] --> app["EC2 Auto Scaling group<br/>Spring Boot app<br/>(public subnets)"]
        app --> rds[("RDS MySQL, encrypted<br/>(private subnet)")]
    end

    app <--> s3[("S3 bucket")]
    app -.->|"StatsD metrics, logs"| cw["CloudWatch"]
    cw -.->|"CPU alarms:<br/>scale in / out"| app

    subgraph reset["Password reset (serverless)"]
        direction LR
        sns["SNS topic"] --> lambda["Lambda"]
        lambda -->|"token, 15 min TTL"| ddb[("DynamoDB")]
        lambda --> ses["SES"]
    end
    app -->|"reset request"| sns
    ses -.->|"reset link email"| user
```

| Area | Services and tools |
| --- | --- |
| Web application | Java, Spring Boot, Hibernate ORM, MySQL on RDS (encrypted), Bcrypt, Basic auth, Mockito |
| Infrastructure | Terraform: custom VPC and networking, Elastic Load Balancer, Auto Scaling group, RDS, IAM roles and policies, Route 53, SNS, SES |
| Golden images | HashiCorp Packer AMIs with the JDK, CodeDeploy agent and CloudWatch agent, shared across AWS accounts |
| CI/CD | CircleCI runs the tests and builds the artifact, uploads it to S3, and triggers an in-place AWS CodeDeploy rollout across the Auto Scaling group |
| Observability | StatsD metrics (API hit counts, response times), application logs shipped to CloudWatch, CPU alarms that scale the Auto Scaling group |
| Serverless | Password reset: the app publishes to SNS, a Lambda function emails the reset link via SES and stores the token in DynamoDB with a 15-minute TTL |
| Security | SSL/TLS, encrypted RDS storage, no credentials in code (instances receive DB settings as environment variables from Terraform) |

## Repository layout

| Folder | Contents |
| --- | --- |
| [`webapp`](webapp) | Spring Boot application, CodeDeploy `appspec.yml` and hooks, JMeter load-test plan |
| [`infrastructure`](infrastructure) | Terraform for the whole AWS environment |
| [`ami`](ami) | Packer template and its CircleCI pipeline |
| [`faas`](faas) | Password-reset Lambda function and its CircleCI pipeline |

## Deployment pipeline

```mermaid
flowchart LR
    commit(["Code commit"]) --> gh["GitHub"]
    gh -->|"trigger"| ci["CircleCI<br/>run tests, build artifact"]
    ci -->|"upload artifact"| s3[("S3 bucket")]
    ci -->|"create deployment"| cd["AWS CodeDeploy"]
    s3 --> cd
    cd -->|"in-place rollout,<br/>lifecycle hooks"| asg

    subgraph asg["Auto Scaling group"]
        e1["EC2"]
        e2["EC2"]
    end
```

1. A merge to the web app triggers CircleCI, which runs the tests in a Docker build container and produces the artifact.
2. The artifact is copied to S3, and a CodeDeploy deployment rolls it out in place to the instances in the Auto Scaling group. Lifecycle hooks manage traffic during the rollout.
3. The AMI and Lambda function have their own CircleCI pipelines.

## Configuration

The app reads its database settings from environment variables, which Terraform's launch configuration writes on each instance: `DBendpoint`, `DBname`, `DBusername`, `DBpassword`. CircleCI pipelines take AWS credentials from project environment variables (`ACCESS_KEY`, `SECRET_KEY`).

## Load testing

The JMeter plan is in [`webapp/jmeter`](webapp/jmeter). Open it in JMeter and point it at the load balancer.

## License

[MIT](LICENSE)
