## 概要

* 仮想通貨関連プロジェクトではdockerがよく使われているので、それに関するTips。
  * 公式は内容が多すぎるのでチートシートとかコンパクトにまとまってる資料みるのがオススメ

* link
  * https://docs.docker.com/
  * https://hub.docker.com/
  * https://github.com/wsargent/docker-cheat-sheet
  * https://medium.com/statuscode/dockercheatsheet-9730ce03630d
  * https://www.docker.com/sites/default/files/Docker_CheatSheet_08.09.2016_0.pdf
  * http://files.zeroturnaround.com/pdf/zt_docker_cheat_sheet.pdf
  * https://devhints.io/docker
  * https://github.com/eon01/DockerCheatSheet

## 基本的な使い方

* docker runが基本コマンド
  * https://docs.docker.com/engine/reference/run/

```bash
docker container run --name infinite -it -p 3000:80 -v ${PWD}:/data ubuntu:latest

> Start an ubuntu:latest image
> Bind the port 80 from the CONTAINER to port 3000 on the HOST
> Mount the current directory to /data on the CONTAINER
> Note: on windows you have to change -v ${PWD}:/data to -v "C:\Data":/data

```

```
In foreground mode (the default when -d is not specified), docker run can start the process in the container and attach the console to the process’s standard input, output, and standard error. It can even pretend to be a TTY (this is what most command line executables expect) and pass along signals. All of that is configurable:

-a=[]           : Attach to `STDIN`, `STDOUT` and/or `STDERR`
-t              : Allocate a pseudo-tty
--sig-proxy=true: Proxy all received signals to the process (non-TTY mode only)
-i              : Keep STDIN open even if not attached

If you do not specify -a then Docker will attach to both stdout and stderr . You can specify to which of the three standard streams (STDIN, STDOUT, STDERR) you’d like to connect instead, as in:

$ docker run -a stdin -a stdout -i -t ubuntu /bin/bash

For interactive processes (like a shell), you must use -i -t together in order to allocate a tty for the container process. -i -t is often written -it as you’ll see in later examples. Specifying -t is forbidden when the client is receiving its standard input from a pipe, as in:
```

* https://docs.docker.com/engine/reference/run/#foreground

## 各種コマンド

* commands
  * [`docker start`](https://docs.docker.com/engine/reference/commandline/start) starts a container so it is running.
  * [`docker stop`](https://docs.docker.com/engine/reference/commandline/stop) stops a running container.
  * [`docker restart`](https://docs.docker.com/engine/reference/commandline/restart) stops and starts a container.
  * [`docker pause`](https://docs.docker.com/engine/reference/commandline/pause/) pauses a running container, "freezing" it in place.
  * [`docker unpause`](https://docs.docker.com/engine/reference/commandline/unpause/) will unpause a running container.
  * [`docker wait`](https://docs.docker.com/engine/reference/commandline/wait) blocks until running container stops.
  * [`docker kill`](https://docs.docker.com/engine/reference/commandline/kill) sends a SIGKILL to a running container.
  * [`docker attach`](https://docs.docker.com/engine/reference/commandline/attach) will connect to a running container.

  * [`docker ps`](https://docs.docker.com/engine/reference/commandline/ps) shows running containers.
  * [`docker logs`](https://docs.docker.com/engine/reference/commandline/logs) gets logs from container.  (You can use a custom log driver, but logs is only available for `json-file` and `journald` in 1.10).
  * [`docker inspect`](https://docs.docker.com/engine/reference/commandline/inspect) looks at all the info on a container (including IP address).
  * [`docker events`](https://docs.docker.com/engine/reference/commandline/events) gets events from container.
  * [`docker port`](https://docs.docker.com/engine/reference/commandline/port) shows public facing port of container.
  * [`docker top`](https://docs.docker.com/engine/reference/commandline/top) shows running processes in container.
  * [`docker stats`](https://docs.docker.com/engine/reference/commandline/stats) shows containers' resource usage statistics.
  * [`docker diff`](https://docs.docker.com/engine/reference/commandline/diff) shows changed files in the container's FS.

  * [`docker images`](https://docs.docker.com/engine/reference/commandline/images) shows all images.
  * [`docker import`](https://docs.docker.com/engine/reference/commandline/import) creates an image from a tarball.
  * [`docker build`](https://docs.docker.com/engine/reference/commandline/build) creates image from Dockerfile.
  * [`docker commit`](https://docs.docker.com/engine/reference/commandline/commit) creates image from a container, pausing it temporarily if it is running.
  * [`docker rmi`](https://docs.docker.com/engine/reference/commandline/rmi) removes an image.
  * [`docker load`](https://docs.docker.com/engine/reference/commandline/load) loads an image from a tar archive as STDIN, including images and tags (as of 0.7).
  * [`docker save`](https://docs.docker.com/engine/reference/commandline/save) saves an image to a tar archive stream to STDOUT with all parent layers, tags & versions (as of 0.7).

### よくある利用方法

```

```

## Dockerfile

基本的なDockerfile

## docker-compose

## 有用なdocker image