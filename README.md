[![CMake CI](https://github.com/Wartheree/lab08/actions/workflows/ci.yml/badge.svg)](https://github.com/Wartheree/lab08/actions/workflows/ci.yml)
## Отчёт к lab08
В рамках выполнения данной лабораторной работы мною были выполнены команды из tutorial с некоторыми изменениями:
1) Скопирован репозиторий из lab07.
2) Написан Dockerfile:
```dockerfile
FROM ubuntu:20.04

ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=Etc/UTC

RUN apt update
RUN apt install -yy gcc g++ cmake git

COPY . print/
WORKDIR print

RUN cmake -H. -B_build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=_install
RUN cmake --build _build
RUN cmake --build _build --target install

ENV LOG_PATH /home/logs/log.txt

VOLUME /home/logs

WORKDIR _install/bin

ENTRYPOINT ./demo
```
Версия 18:04 заменена на 20:04 для совместимости в FetchContent

Так же были добавлены
```cmake
ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=Etc/UTC
```
т.к. сборка прерывалась на выборе региона, выбрать который не удавалось


3) Произведена сборка Docker-образа
```bash
 sudo docker build --no-cache -t logger .
[+] Building 115.2s (14/14) FINISHED                     docker:default
 => [internal] load build definition from Dockerfile               0.1s
 => => transferring dockerfile: 434B                               0.0s
 => [internal] load metadata for docker.io/library/ubuntu:20.04    1.2s
 => [internal] load .dockerignore                                  0.1s
 => => transferring context: 2B                                    0.0s
 => CACHED [1/9] FROM docker.io/library/ubuntu:20.04@sha256:8feb4  0.0s
 => [2/9] RUN apt update                                          10.0s
 => [internal] load build context                                  2.2s
 => => transferring context: 3.56MB                                1.9s
 => [3/9] RUN apt install -yy gcc g++ cmake git                   52.3s
 => [4/9] COPY . print/                                            0.7s
 => [5/9] WORKDIR print                                            0.2s
 => [6/9] RUN cmake -H. -B_build -DCMAKE_BUILD_TYPE=Release -DCMA  9.1s
 => [7/9] RUN cmake --build _build                                24.1s
 => [8/9] RUN cmake --build _build --target install                1.3s
 => [9/9] WORKDIR _install/bin                                     0.2s
 => exporting to image                                            15.6s
 => => exporting layers                                           15.5s
 => => writing image sha256:3d848bcfd7e3cf5f896f867e8baab67c12be7  0.0s
 => => naming to docker.io/library/logger                          0.0s
```
Результат сборки:
```bash
$ sudo docker images
REPOSITORY   TAG       IMAGE ID       CREATED              SIZE
logger       latest    3d848bcfd7e3   About a minute ago   530MB
```
4) Запущен контейнер
```bash
$ docker run -it -v "$(pwd)/logs/:/home/logs/" logger
text1
text2
text3
```
Результат:
```bash
$ sudo docker inspect logger
[
    {
        "Id": "sha256:3d848bcfd7e3cf5f896f867e8baab67c12be747479a45ad182e2eb7a780c91cd",
        "RepoTags": [
            "logger:latest"
        ],
        "RepoDigests": [],
        "Parent": "",
        "Comment": "buildkit.dockerfile.v0",
        "Created": "2026-05-06T09:19:23.499525409+03:00",
        "DockerVersion": "",
        "Author": "",
        "Config": {
            "Hostname": "",
            "Domainname": "",
            "User": "",
            "AttachStdin": false,
            "AttachStdout": false,
            "AttachStderr": false,
            "Tty": false,
            "OpenStdin": false,
            "StdinOnce": false,
            "Env": [
                "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "DEBIAN_FRONTEND=noninteractive",
                "TZ=Etc/UTC",
                "LOG_PATH=/home/logs/log.txt"
            ],
            "Cmd": null,
            "Image": "",
            "Volumes": {
                "/home/logs": {}
            },
            "WorkingDir": "/print/_install/bin",
            "Entrypoint": [
                "/bin/sh",
                "-c",
                "./demo"
            ],
            "OnBuild": null,
            "Labels": {
                "org.opencontainers.image.ref.name": "ubuntu",
                "org.opencontainers.image.version": "20.04"
            }
        },
        "Architecture": "amd64",
        "Os": "linux",
        "Size": 530393832,
        "GraphDriver": {
            "Data": {
                "LowerDir": "/var/lib/docker/overlay2/pnakjjtcxhr8piqcy6gizjl8d/diff:/var/lib/docker/overlay2/x9l8fr80e5t9na35g95igll3k/diff:/var/lib/docker/overlay2/xk4gbh8a3kkfruma8lejvdrhv/diff:/var/lib/docker/overlay2/h7v37fqbhjq8nehlaqxn54t32/diff:/var/lib/docker/overlay2/tfcyiosvudfiqj3ojc3i23sf4/diff:/var/lib/docker/overlay2/rczorn8eftlq7uh8r87yvppp4/diff:/var/lib/docker/overlay2/mr8xzgo8t3l6km6g06qhh8o7h/diff:/var/lib/docker/overlay2/c99ae46e32211b1d6ca87fc0bd179040d6459fd9de40b6125829ae2ff3a057a4/diff",
                "MergedDir": "/var/lib/docker/overlay2/m8xyvd6436a9vp13vofx2s593/merged",
                "UpperDir": "/var/lib/docker/overlay2/m8xyvd6436a9vp13vofx2s593/diff",
                "WorkDir": "/var/lib/docker/overlay2/m8xyvd6436a9vp13vofx2s593/work"
            },
            "Name": "overlay2"
        },
        "RootFS": {
            "Type": "layers",
            "Layers": [
                "sha256:470b66ea5123c93b0d5606e4213bf9e47d3d426b640d32472e4ac213186c4bb6",
                "sha256:335af9d60c435314b315d8e971431e7f3d5b1216d96dd00a9b72d39b01647759",
                "sha256:ee65f6b73de06bd6690486ca95eb211d9dcf0dcee0218c492a87fd0d11ce310f",
                "sha256:fa7d784f4dd54e7999180f8f9bae73e0db708a3159efe6d57761ade9889932a8",
                "sha256:5f70bf18a086007016e948b04aed3b82103a36bea41755b6cddfaf10ace3c6ef",
                "sha256:ce84d78df5a4b88068d9b1a88ce7dbda99cddd63909cb18a7e0e5e06f446353e",
                "sha256:85441d7436f916244afa5ed4c1874b404692277854c89f7988b9047a1643812c",
                "sha256:d293240f07e3493d73677f72d0cdaa71511b1065b2c3e75531b34ff2c8e0c55e",
                "sha256:5f70bf18a086007016e948b04aed3b82103a36bea41755b6cddfaf10ace3c6ef"
            ]
        },
        "Metadata": {
            "LastTagTime": "2026-05-06T09:19:39.060503382+03:00"
        }
    }
]
```
```bash
$ cat logs/log.txt
text1
text2
text3
```
5) В ci.yml добавлена часть кода про docker
```cmake
...

 docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build Docker image
        run: docker build -t logger .
```

6) Изменения в ci.yml и Dockerfile запушены в репозиторий
