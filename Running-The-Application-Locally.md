## Run From Source

If you have [Go installed](https://golang.org/) (1.24 or later), you can run the application with the following command:

```bash
go run .
```

The applications listens for browser requests at
[http://localhost:8080](http://localhost:8080).

If you anticipate experimenting with the source code you may want to launch 
using the [Air live reload tool](https://github.com/cosmtrek/air).  With live
reloading enabled source code changes will be automatically reloaded in 
the application without requiring the application to be explicitly restarted.
Saving changes to the filesystem will trigger a reload of the system.

```bash
go tool air
```

## Run In A Docker Container

The project provides a [Dockerfile](https://www.docker.com/) for containerizing the application. 

Images are published to dockerhub:

```bash
docker run -p 8080:8080 docker.io/jeffscottbrown/gratefuldeadshows:latest
```
