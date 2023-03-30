# Install Docker on all managed nodes



1. Open the APK repository configuration file:
```
$ su
# vi /etc/apk/repositories
```

2. Add the following line:
```
http://dl-cdn.alpinelinux.org/alpine/latest-stable/community
```

3. To install Docker on Alpine Linux, run `apk add --update docker openrc`.

4. To start the Docker daemon at boot, run `rc-update add docker boot`.

5. To start the Docker daemon manually, run `service docker start`.

6. Execute `service docker status` to ensure the status is running.

7. Add 'docker-compose' in the 'Community' repository:
```
apk add docker-compose
```

8. Check docker-compose version:
```
# docker-compose version
docker-compose version 1.29.2, build unknown
docker-py version: 5.0.3
CPython version: 3.10.9
OpenSSL version: OpenSSL 3.0.7 1 Nov 2022
```
## Verify your installation

1. Run linux-dash docker container to verify

```
# docker run -d --net=host --name busydash husseingalal/busydash
Unable to find image 'husseingalal/busydash:latest' locally
latest: Pulling from husseingalal/busydash
Image docker.io/husseingalal/busydash:latest uses outdated schema1 manifest format. Please upgrade to a schema2 image for better future compatibility. More information at https://docs.docker.com/registry/spec/deprecated-schema-v1/
a3ed95caeb02: Pull complete 
77c6c00e8b61: Pull complete 
61b90c8094ba: Pull complete 
96b542aa9fae: Pull complete 
91e17655d143: Pull complete 
bdd6cb71a978: Pull complete 
03f992b49be8: Pull complete 
64e8468540cc: Pull complete 
14be491579b8: Pull complete 
30f74aaace40: Pull complete 
540b8cc897d9: Pull complete 
9f8716834f9f: Pull complete 
Digest: sha256:84aa3d2cd142e9954abe3a76af1c552d32c7c68ca415a5aa4ea522af3a38118c
Status: Downloaded newer image for husseingalal/busydash:latest
70a785e250ad80563ecc652e94090758d0f008aa6a65f7f7cbf5ebf74ebe7d50
```
2. Verify linux-dash by: `http://<IP_of_machine>`