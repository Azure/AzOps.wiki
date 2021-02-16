This guide has been created to support the the Developer workflow.

## GitHub

Run the pipelines on new Pull Requests
```
/azp run
```

## Docker

```bash
docker login
```

```bash
docker build -t user/azops:latest .
```

```bash
docker push user/azops:latest
```