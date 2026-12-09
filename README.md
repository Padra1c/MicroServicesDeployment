# Microservices Deployment

<img width="1916" height="1018" alt="Screenshot 2026-12-09 122256" src="https://github.com/user-attachments/assets/c062e1ed-43ee-46d7-9917-feb130007858" />

<img width="1121" height="252" alt="Screenshot 2026-12-09 122236" src="https://github.com/user-attachments/assets/0ce4ecf3-6098-411f-a606-1cb0beebccbf" />

<img width="1812" height="868" alt="Screenshot 2026-12-09 122110" src="https://github.com/user-attachments/assets/2f7235a5-dc9f-40cf-82d2-98efd0423b88" />


## Why does the workflow run Maven before building the Docker image?
Since the dockerfile workflow copies from target, the JAR file has to be built first.

## Why can the deployment repository run the application without source code?
Each image in the container has source code that gets pulled

## Why does Order use catalog rather than localhost?
Because each container has its own localhost.
