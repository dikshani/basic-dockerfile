# Basic Dockerfile

A minimal Dockerfile built to practice Docker fundamentals — writing a Dockerfile, building an image, and running a container.

## What it does

When the Docker image is built and run, it prints `Hello, Captain!` to the console and then exits.

## Files

- `Dockerfile` — uses `alpine:latest` as the base image and a single `CMD` instruction to print the message

## Usage

```bash
# Build the image
docker build -t hello-captain .

# Run the container
docker run hello-captain
```

Expected output:
Hello, Captain!

## Key Concepts Learned

- Writing a basic `Dockerfile`
- Choosing a lightweight base image (`alpine:latest`)
- Using `CMD` to define the default command a container runs
- Building an image with `docker build`
- Running a container with `docker run`

## Advanced Variation

A follow-up version of this project accepts a name as a build argument and greets that name instead of "Captain":

```dockerfile
FROM alpine:latest

ARG NAME=Captain
CMD echo "Hello, $NAME!"
```

```bash
docker build -t hello-captain --build-arg NAME=YourName .
docker run hello-captain
```


https://roadmap.sh/projects/basic-dockerfile
