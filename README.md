# Vote Application – Docker Image Smoke Test

A small CI improvement to catch Docker image issues before they make it into the main branch.

## Why I built this

A Docker image building successfully doesn't always mean the application inside it will run properly. The container might fail during startup, or the application might not be ready to handle requests.

For this assessment, I added a GitHub Actions workflow that goes one step further than building the image. It starts the actual Vote application container and checks that it can serve an HTTP request successfully.

## How it works

The workflow lives in `.github/workflows/vote-image-smoke-test.yml` and runs automatically whenever a pull request is opened or updated.

The job:

1. Checks out the code submitted in the pull request.
2. Builds the existing `vote/Dockerfile` using `./vote` as the build context.
3. Starts a container from the image that was just built.
4. Maps container port `80` to host port `18080`.
5. Sends an HTTP GET request to the application's root endpoint (`/`).
6. Retries the request while the application starts, allowing up to 60 seconds for it to become ready.
7. Passes only when the application returns HTTP `200`.

If the application fails to start or does not return the expected response, the job fails. Container logs are captured before the container is removed to make troubleshooting easier.

## Running the test locally

You can reproduce the same basic check from the root of the repository:

```bash
docker build -t vote-smoke-test ./vote

docker run -d \
  --name vote-smoke-test \
  -p 127.0.0.1:18080:80 \
  vote-smoke-test

curl --retry 30 \
  --retry-delay 2 \
  --retry-connrefused \
  --fail http://127.0.0.1:18080/

docker logs vote-smoke-test

docker rm -f vote-smoke-test
```

A successful request should return HTTP 200.

## A few implementation decisions

I kept this as one focused GitHub Actions job rather than introducing a larger CI/CD pipeline.

- **Runner:** GitHub-hosted `ubuntu-24.04`.
- **Trigger:** `pull_request`.
- **Permissions:** `contents: read`.
- **Build:** Uses the application's existing Dockerfile rather than introducing another one.
- **Readiness:** Uses retries instead of assuming the application is ready immediately after `docker run`.
- **Failure handling:** Prints container logs when the smoke test fails.
- **Cleanup:** Removes the test container after execution.

No deployment credentials, application secrets, image publishing or external infrastructure are required.

## Scope and limitation

This check is intentionally limited to the Vote application.

It verifies that the container starts and serves its root page. It does not submit votes, test Redis connectivity or validate the complete multi-service voting application.

## Assessment details

| Item | Value |
|---|---|
| Repository | `gochewhite/example-voting-app` |
| Assessment branch | `assessment-ci` |
| Baseline commit | `63e9150ca17af4ed05880d4245e486481f73fcb4` |
| Workflow | `.github/workflows/vote-image-smoke-test.yml` |
| Runner | `ubuntu-24.04` |
| Pull request | [Assessment CI #1](https://github.com/gochewhite/example-voting-app/pull/1) |
| Final tested commit | Record from successful Actions run |
| Docker version | Record from Actions logs |

## Result

The pull-request workflow completed successfully. The Vote image built, the container started, and the application returned HTTP 200 from its root endpoint.

The goal was simple: give anyone reviewing a change to the Vote application a quick, repeatable signal that the Docker image actually runs, not just that it builds.
