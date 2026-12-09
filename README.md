# Microservices Deployment

## Why does the workflow run Maven before building the Docker image?
Since the dockerfile workflow copies from target, the JAR file has to be built first.

## Why can the deployment repository run the application without source code?
Each image in the container has source code that gets pulled

## Why does Order use catalog rather than localhost?
Because each container has its own localhost.
