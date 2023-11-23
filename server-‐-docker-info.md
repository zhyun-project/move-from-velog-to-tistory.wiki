# network 생성
```bash
docker network create -d bridge move-blog-network
```

<br>

# config service 실행
```bash
docker run -d -p 8888:8888 --network move-blog-network --restart always -e "spring.profile.active=default" --name move-config zhyun/move-config:1.0
```

<br>

# tistory service 실행
```bash
docker run -d -p 8880:8080 --network move-blog-network --restart always -e "spring.cloud.config.uri=http://move-config:8888"  --name move-tistory zhyun/move-tistory:1.0
```

<br>


