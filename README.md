# Web-Server

## 프로젝트 소개
`Web-Server`는 `NGNIX`의 동작 방식을 기반으로 HTTP 서버를 C++를 이용하여 구현하는 팀 프로젝트입니다.
서버 설정 파일에 따라 서버를 구성하고, 클라이언트 요청을 처리하여 정적/동적 콘텐츠를 제공합니다.

### 주요 기능
- `HTTP/1.1` 지원 (`GET`, `POST`, `DELETE` 매서드)
- 설정 파일을 통한 서버 설정 (포트, 서버명, 루트 디렉토리, 에러 페이지 등)
- 리다이렉션(Redirection) 지원
- 에러 처리 (400, 403, 404, 500 등)
- 다중 클라이언트 동시 접속 처리 (Non-Blocking I/O)
- `CGI`(Common Gateway Interface)를 통한 동적 콘텐츠 제공 (Python 스크립트)

![웹서버 실행화면](./assets/web_play.gif)

## 설정 파일 구조
설정 파일은 다음과 같이 작성되며, `NGINX`의 설정 파일 구조를 따릅니다.

```
http {
	include 			/Users/jaeblee/Webserv/file/mime.types;
	default_type		application/octect-stream;

	keepalive_timeout	60;

	# CGI 제공 서버
	server {
		listen 		4242;
		server_name	localhost;
		root		/Users/jaeblee/Webserv/html;

		client_max_body_size	2024;

		error_page	400 401 403 404		/error_page/40x.html;
		error_page	500 501 502 503 504	/error_page/50x.html;

		location / {
			index	index.html index2.html index3.html;
			autoindex	on;
		}
		location /favicon.ico {
			root	/Users/jaeblee/Webserv/html/assets;
			index	favicon.ico;
		}
		location .py$ {
			cgi_pass	/usr/bin/python3;
		}
	}

	# CGI 미제공 서버
	server {
		listen 		8080;
		server_name	localhost;
		root		/Users/jaeblee/Webserv/html;

		client_max_body_size	1024;

		location / {
			index	index.html;
			autoindex	on;
		}
		location /return {
			index	index.html index2.html index3.html;
			return	301	/autoindex.html;
		}
		location /post {
			autoindex on;
			return	301	/feature/post.html;
		}
		location /delete {
			return	301	/feature/delete.html;
		}
		location /text {
			return	200 "Hello, \"World\"";
		}
	}
}
```

## 실행 방법
```bash
# 저장소 클론
git clone https://github.com/OortC/Web-Server.git
cd Web-Server

#빌드 (macOS만 지원함)
make

#실행 (설정 파일 입력)
./Webserv example.conf
```

## 기술 스택 & 구현
- **언어:** C++98
- **운영체제 환경:** macOS
- **네트워킹:** BSD Socket API(`socket`, `bind`, `listen`, `accept` 등), IPv4 기반 통신
- **I/O 멀티플렉싱:** Kqueue 기반 이벤트 멀티플렉싱(`EVFILT_READ`, `EVFILT_WRITE` 등)

## 프로젝트 성과
- HTTP 프로토콜의 구조와 웹서버 동작 원리 이해
- 논블로킹 I/O 및 I/O 멀티플렉싱(Kqueue) 활용 경험
- 실제 웹 서버 소프트웨어와 유사한 구조 설계 경험
- 여러가지 보안(에러 처리, 요청 제한, 경로 탐색 제한 등) 고려 필요성 습득