# Project Setup

## Set up Repo
In Github:
Create new repo called assignment_9 and make sure it is public

In WSL/VS Code Terminal:
```bash
mkdir assignment_9
cd assignment_9/
git init
git branch -m main
git remote add origin git@github.com:mbel12345/assignment_9.git
vim README.md
git add . -v
git commit -m "Initial commit"
git push -u origin main
```

## Build image and start container
In WSL/VS Code Terminal:
```bash
docker rm -f /fastapi_calculator && docker compose up --build
```

In Browser, go to:
http://localhost:5050/
