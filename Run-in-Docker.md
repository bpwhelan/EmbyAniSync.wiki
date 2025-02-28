# Running EmbyAniSync with Docker
Follow these steps to run EmbyAniSync in a Docker container:
1. **Build the Docker Image** - Run `docker build -t embyanisync .`
2. **Run the Container Detached** - Run `docker run -d embyanisync`
That's it! Your EmbyAniSync project will now run in a detached Docker container.
**Notes:** Make sure you're in the project directory with the Dockerfile before running these commands. The `-d` flag runs the container in detached mode (in the background).

That should be it, but It's been a long time since I've actually done it.