To run Agony Forge for the first time:

1. Make sure you have [Docker](https://www.docker.com/products/docker-desktop) and [OpenJDK 8](https://openjdk.java.net/install/) or later installed.
1. Clone the agony-forge-demo project from GitHub.
1. Open a terminal and type `./gradlew clean build` to compile the project, run the tests, and build the Docker container.
1. Type `docker-compose up`.

You should see it download some containers, then a bunch of logs. When you see a message like `Started AgonyForge in 15.86 seconds` then it's ready to go! Point your web browser at http://localhost:8080 and you'll see the main page.

Try editing some of the files in the starter project. You can make changes to the MUD's website and start overriding the way it looks.

When you're done looking around, you can `Ctrl+C` in your terminal to shut down Agony Forge. To completely delete the Docker containers, type `docker-compose down`.

If you want to skip the tests for a faster build, run `./gradlew clean build -x check`.