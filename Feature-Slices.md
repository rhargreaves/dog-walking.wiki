## Slice 1: Basic Infrastructure Setup
- Terraform configuration for minimum AWS resources (IAM roles, Lambda skeleton)
- GitHub repository with basic workflow setup
- "Hello World" Lambda endpoint
- Documentation of infrastructure

## Slice 2: Dog Profile Storage
- DynamoDB table with dog profile schema
- POST /dogs endpoint (Go Lambda) to create a basic profile
- Terraform updates for DynamoDB
- CI/CD workflow updates for deployment

## Slice 3: Dog Profile CRUD Operations
- GET /dogs/{id} endpoint
- PUT /dogs/{id} endpoint
- DELETE /dogs/{id} endpoint

## Slice 4: Image Storage
- S3 bucket configuration in Terraform
- POST /dogs/{id}/image endpoint
- S3 connection from Lambda
- Basic image validation

## Slice 5: Breed Identification
- AWS Rekognition integration
- GET /dogs/{id}/breed endpoint
- Terraform configuration for Rekognition permissions
- Error handling for image processing

## Slice 6: Authentication Layer
- API key implementation
- API Gateway updates in Terraform for auth
- Authentication middleware in Lambda functions

## Slice 7: Monitoring and Logging
- CloudWatch configuration in Terraform
- Lambda logging implementation
- Basic dashboards for API performance
- Alerts for error thresholds

## Slice 8: Additional features
- Anything else that it makes sense to include!
