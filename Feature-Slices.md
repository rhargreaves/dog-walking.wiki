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
- Unit tests for CRUD operations
- API Gateway configuration in Terraform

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

## Slice 8: Documentation and Demo
- API documentation
- Infrastructure diagram
- Demo script
- Portfolio write-up with architectural decisions

## Slice 9: Dog Listing with Basic Filtering
- Create GET /dogs endpoint with pagination
- Implement optional query parameters for breed and size filtering
- Update DynamoDB configuration with an appropriate index for efficient filtering
- Add proper error handling and response formatting
- Update API documentation for listing endpoint
- Add integration tests for the listing functionality