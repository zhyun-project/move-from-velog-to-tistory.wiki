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

# tistory service - h2 db 백업본 생성 
0시 1분에 게시글 포스팅이 진행되고, retry가 발생할 경우를 생각하여 0시 30분에 h2 db의 백업본을 만들도록 설정  
```bash
crontab -e
```
```bash
30 0 * * * docker cp move-tistory:/_h2 /var/www/project/move-tisotry/h2_backup_$(date +"%Y-%m-%d_%H:%M:%S")
```