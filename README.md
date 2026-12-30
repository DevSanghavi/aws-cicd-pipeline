# AWS CI/CD Pipeline
GitHub -> CodePipeline -> CodeBuild -> S3 static website.

## Workflow
1. Push to `main`.
2. CodeBuild runs `buildspec.yml`.
3. Files in `site/` are deployed to S3.
