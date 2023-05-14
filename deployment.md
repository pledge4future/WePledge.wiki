### Backend

Check if backend is running: `curl -g -X POST -H "Content-Type: application/json" -d '{"query":"query{me {username}}"}' localhost:8001/graphql/` 