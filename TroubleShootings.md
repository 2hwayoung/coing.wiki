## 📖 목차

1. [문제 상황1: 배포 후 HTTPS API 연결 실패 이슈](#문제-상황1-배포-후-https-api-연결-실패-이슈)


---


# 문제 상황1: **배포 후 HTTPS API 연결 실패 이슈**

### 1. 문제 개요

배포 후 프론트엔드와 백엔드 간의 API 통신이 차단되는 문제가 발생했습니다.

- **프론트엔드 배포 환경**: Vercel (HTTPS)
- **백엔드 배포 환경**: AWS EC2 (HTTP)
- **발생한 오류**: `Mixed Content` 에러
- **영향 범위**: 브라우저에서 백엔드 API 요청 차단

브라우저의 보안 정책에 따라 HTTPS 환경에서는 HTTP 자원을 요청할 수 없기 때문에, 프론트엔드에서 백엔드로의 API 호출이 차단되었습니다.

### **2. 오류 메시지 및 원인 분석**

브라우저 개발자 도구(DevTools)에서 확인한 에러 메시지는 다음과 같습니다.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/4c15e8dd-659d-4bfa-a1c5-2bbfe862bf8f" />


- **Mixed Content 정책**
    
    브라우저는 기본적으로 HTTPS 페이지에서 HTTP 요청을 차단합니다. 이는 보안 강화를 위한 정책으로, 공격자가 HTTP 트래픽을 가로채어 악성 코드 삽입 등의 공격을 수행할 수 있기 때문입니다.
    
- **배포 환경 불일치**
    
    프론트엔드는 HTTPS로 배포되었지만, 백엔드는 HTTP로 운영되고 있어 Mixed Content 정책에 의해 차단되었습니다.
    

### 3. 해결 및 고민 과정

| 대안 | 장점 | 단점 |
| --- | --- | --- |
| **A. 프론트엔드를 HTTP로 배포** | 간단한 해결책 | 보안 취약, 사용자 신뢰도 문제 |
| **B. 백엔드를 HTTPS로 전환** | 최적의 해결책, 보안 강화 | SSL 설정 필요, 추가 작업 발생 |

**최종적으로 백엔드를 HTTPS로 전환하기로 결정했습니다.**

### 4. 최종 해결책 : **: Nginx를 이용한 HTTPS 설정**

<img width="256" alt="image" src="https://github.com/user-attachments/assets/0d7b3f31-cf46-4faf-9241-1e812e614979" />


▶️ **Step 1. 도메인 구입 및 설정**

> domain: [https://coing.store/](https://coing.store/)
> 

가비아, Route53 등에서 도메인을 구입하고, AWS EC2의 Public IP로 향하게 레코드를 생성합니다. 

이렇게 하면 `http://[domain].com` 주소로 EC2에 접근할 수 있습니다.

▶️ **Step 2. Nginx를 활용한 Reverse Proxy 설정**

**Nginx 개념**

- **웹 서버이자 리버스 프록시(Reverse Proxy)** 기능을 제공하는 소프트웨어
- HTTPS 종료(SSL Termination), 부하 분산, 정적 파일 서빙 등을 지원
- **프록시(Reverse Proxy)**는 외부 요청을 대신 받아 백엔드 서버로 전달하고 응답을 반환하는 역할 수행

> Nginx가 설치되어 있지 않다면 다음 명령어를 따라 Nginx를 설치할 수 있습니다.
> 
> 
> ```bash
> sudo apt update
> sudo apt install nginx
> # nginx 구동상태 확인
> sudo systemctl status nginx
> ```
> 

ubuntu에서 nginx 설정파일은 기본적으로 `/etc/nginx/` 경로에 위치해 있습니다. 설정 파일을 작성하는 디렉토리 `/etc/nginx/sites-available/` 에 원하는 설정파일을 생성합니다. 파일을 작성한 후 심볼릭 링크로 연결하는 방식(`/sites-enabled/`)으로 활성화합니다.

```bash
sudo vim /etc/nginx/sites-available/test.conf
sudo ln -s /etc/nginx/sites-available/test.conf /etc/nginx/sites-enabled/
```

```bash
# /etc/nginx/sites-avaibale/test.conf

# 80포트 -> 8080포트로 Redirecting
server {
    listen 80;
    listen [::]:80;

    server_name coing.store;

    location / {
         proxy_pass http://coing.store:8080;
    }
}

# https 등록
server {
        ssl on;
        listen 443 ssl;
        server_name coing.store;
        
        location / {
         	proxy_pass http://coing.store:8080;
        	proxy_set_header Host $host;
        	proxy_set_header X-Real-IP $remote_addr;
        	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # WebSocket 관련 헤더 추가
        	proxy_http_version 1.1;
        	proxy_set_header Upgrade $http_upgrade;
        	proxy_set_header Connection "Upgrade";
        }
}
```

해당 설정 파일을 적용합니다.

```bash
# nginx의 설정 파일에 오류가 없는지 검사
sudo nginx -t 

# nginx 설정 reload(활성화 또는 비활성화)
sudo systemctl reload nginx
```

**▶️ Step 3. Let's Encrypt를 활용한 SSL 인증서 적용**

[Let's Encrypt](https://letsencrypt.org/ko/)에서는 인증서를 무료로 발급해주고 있고 SSL 인증서 설치 및 환경설정을 편리하게 해주는 Certbots를 제공해줍니다.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/93ce4b9b-833d-4e2d-bdea-e8bd2442aa1c" />



```bash
# certbot을 설치하기 위한 snap을 설치합니다
sudo apt update
sudo apt install snapd

# certbot을 설치합니다.
sudo snap install --classic certbot
```

설치를 완료한 후, SSL 인증서를 발급받습니다.

```bash
# certbot을 nginx에 연결하기
sudo certbot --nginx
```

발급이 완료되면 작성했던 파일 `test.conf`에 certbot이 SSL 인증서를 적용한 모습을 확인할 수 있습니다.

```bash
# /etc/nginx/sites-avaibale/test.conf

# 80포트 -> 8080포트로 Redirecting
server {
    listen 80;
    listen [::]:80;

    server_name coing.store;

    location / {
         proxy_pass http://coing.store:8080;
    }
}

# https 등록
server {
        ssl on;
        listen 443 ssl;
        server_name coing.store;
		    ssl_certificate /etc/letsencrypt/live/coing.store/fullchain.pem; # managed by Certbot
		    ssl_certificate_key /etc/letsencrypt/live/coing.store/privkey.pem; # managed by Certbot
        
        location / {
         	proxy_pass http://coing.store:8080;
        	proxy_set_header Host $host;
        	proxy_set_header X-Real-IP $remote_addr;
        	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # WebSocket 관련 헤더 추가
        	proxy_http_version 1.1;
        	proxy_set_header Upgrade $http_upgrade;
        	proxy_set_header Connection "Upgrade";
        }
}
```

**▶️ Step 4. EC2 보안 그룹 설정**

AWS EC2의 보안 그룹(인바운드 규칙)에 443(HTTPS) 포트를 열어야 합니다.

**▶️ Step 5. Spring boot 서버 백그라운드 실행**

nohup 및 disown을 이용한 서버 지속 실행 명령어를 실행합니다.

```bash
# 서버 실행
nohup doppler run -- java -jar coing-0.0.1-SNAPSHOT.jar > coing.log 2>&1 &
disown -h

# 실시간 로그 확인
tail -n 100 coing.log # 최근 100줄
tail -f coing.log | grep --color -E "ERROR|WARN|Exception" # 오류 메시지만 필터링
```

**▶️ (선택) Step 6. SSL 인증서 갱신 자동화**

Let's Encrypt에서 발급해주는 인증서는 무료 인증서로 3개월의 유효기간을 가지고 있습니다. 

<img width="586" alt="image 2" src="https://github.com/user-attachments/assets/c98367be-9a67-430b-99e6-a4ec1d3bd201" />


crontab과 certbot을 이용하여 인증서를 주기적으로 자동갱신하는 설정을 했습니다. 스케줄링을 위해 crontab에 작업을 등록합니다.

```bash
# crontab 열기
sudo crontab -e 

# 마지막줄에 해당 명령어를 추가해고 저장하면 매월 1일 오후 12시에 인증서가 갱신됩니다.
0 0 12 * * /usr/bin/certbot renew --renew-hook="sudo systemctl restart nginx"
```

### 5.  결과 및 성능 분석

| 항목 | 문제 해결 전 | 문제 해결 후 |
| --- | --- | --- |
| **API 호출 성공률** | 0% (모든 요청 차단) | 99.9% 이상 |
- 브라우저에서 Mixed Content 경고 없이 서버 API를 호출할 수 있게 되었고, Vercel(HTTPS) → EC2(HTTPS)로 통신을 성공했습니다.
- WebSocket 연결도 `Upgrade` 및 `Connection` 헤더 설정으로 정상적으로 핸드셰이크가 진행되어 실시간 통신이 문제없이 이루어졌습니다.

### 6. 추가 개선점

- **CloudFront + ACM 적용 검토**: AWS의 CloudFront와 ACM을 이용한 SSL 관리.
- **로그 모니터링**: Nginx 로그 및 CloudWatch 활용.

### 7. References

- [Velog.io AWS Http Https 리다이렉트 (무료)](https://velog.io/@junho5336/AWS-Http-Https-%EB%A6%AC%EB%8B%A4%EC%9D%B4%EB%A0%89%ED%8A%B8-%EB%AC%B4%EB%A3%8C)

---