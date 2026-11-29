# OpenAudible Server (in progress)

Run a headless [OpenAudible](https://openaudible.org) server instance to make OpenAudible library available to devices via BookPlayer app.

Note: Using a standard installation of the full OpenAudible application on a desktop to perform all the downloading and conversion tasks.
The library is located in a shared drive hosted on the local NAS.

The concept is that this instance will point to the same NAS library as the full application.

Features that are important:
* Allow mobile devices to connect and playback audible books
* Run in a headless configuration on a Raspberry Pi

### Installation
According to the OpenAudible [download page](https://openaudible.org/download) a Docker image is available that will support a headless setup.

Installed Docker on the RPI_Server.

Install [OpenAudible for Docker](https://hub.docker.com/r/openaudible/openaudible).
Build and run from source:
```
git clone https://github.com/openaudible/openaudible_docker.git
cd openaudible_docker
./run.sh
```
*Ran out of stroage space on the raspberry pi.  Ordered larger SD card and will migrate system and then retry.*
