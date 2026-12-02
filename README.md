# Cart Service

The Cart Service stores and retrieves shopping-cart items using Redis.

## Build and test

From the repository root:

```sh
docker build -f src/Dockerfile -t cartservice:local src
dotnet test cartservice.sln
```
