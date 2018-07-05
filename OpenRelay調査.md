## 概要

0xのopen relayer

## 動かし方

### ビルド

certが必要になる
```
cp /etc/ssl/cert.pem ~/target_folder/docker_cfg/
openssl x509 -outform der -in cert.pem -out ca-certificates.crt
```

Some time ago, we used to deploy to production based on the :latest tag for each image. At times, this made upgrades difficult, because docker wouldn't always pick up the latest version of the "latest" tag.

So we set it to specify the tags with an environment variable. When we do a deployment, we run:

```
TAG=$(date +"%s") docker-compose -f docker-compose-testrpc.yml build

TAG=1527786153 docker-compose -f docker-compose-testrpc.yml build
```

To build, then check the tag that was created, and do something like:

```
TAG=1526503938 docker-compose -f docker-compose-testrpc.yml push
```

to push out a specifically named version. Then in our production environment we can drop in that tag number to change our deployments to that specific tag.

If not set, the environment variable defaults to "latest", which we don't actually build or push.

You have a couple of options:

You could grab the latest build number from dockerhub, and pull that. Here you can see that the latest version of fundcheckrelay is 1527786153. We update all our tags at once, so you can do:

```
TAG=1527786153 docker-compose -f docker-compose-testrpc.yml pull
```

to get that specific version.

Alternatively, you could build your own with:

```
docker-compose -f docker-compose-testrpc.yml build
```

Which will build the docker files on your local system.


* https://docs.docker.com/compose/gettingstarted/#step-8-experiment-with-some-other-commands

### 起動

```
TAG=1527786153 docker-compose  -f docker-compose-testrpc.yml up
TAG=1527786153 docker-compose  -f docker-compose-testrpc.yml up --build
docker-compose run
```

## Tips


### crtがない

ca-certificates.crtがない場合

update-ca-certificatesを使う？

* https://manuals.gfi.com/en/kerio/connect/content/server-configuration/ssl-certificates/adding-trusted-root-certificates-to-the-server-1605.html

* https://docs.docker.com/compose/overview/#features
* https://superuser.com/questions/437330/how-do-you-add-a-certificate-authority-ca-to-ubuntu

* https://stackoverflow.com/questions/24675167/ca-certificates-mac-os-x

* https://gist.github.com/1stvamp/2158128

### ERROR: Cannot locate specified Dockerfile: Dockerfile.blockmonitor

blockmonitorとblockmonitorngのイメージがあるが、blockmonitorngイメージはないっぽいので、blockmonitorのイメージを使う

## docker tips

### container tips

```
stop all containers:
docker kill $(docker ps -q)

remove all containers
docker rm $(docker ps -a -q)

remove all docker images
docker rmi $(docker images -q)

docker rmi --force $(docker images -q)
```


### General tips

```bsh
docker-compose up -d

$ docker-compose stop

You can bring everything down, removing the containers entirely, with the down command. Pass --volumes to also remove the data volume used by the Redis container:

$ docker-compose down --volumes

```

* https://docs.docker.com/compose/gettingstarted/#step-8-experiment-with-some-other-commands
* https://docs.docker.com/compose/reference/

## link

* https://github.com/NoteGio/openrelay
* https://hub.docker.com/r/openrelay/fundcheckrelay/tags/
* https://github.com/NoteGio/openrelay/issues/9

* https://docs.docker.com/compose/production/#compose-documentation