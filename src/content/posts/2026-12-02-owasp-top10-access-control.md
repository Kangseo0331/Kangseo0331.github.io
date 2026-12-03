---
title: OWASP Top10 -Access Control
date: 2026-12-03
category: techblog
---

# •OWASP (The Open Web Application Security Project)
- 비영리 국제 단체
- web server 보안 공신력 있는 기관

```
    Top 10:2025 List
    A01:2025 - Broken Access Control
    A02:2025 - Security Misconfiguration
    A03:2025 - Software Supply Chain Failures
    A04:2025 - Cryptographic Failures
    A05:2025 - Injection
    A06:2025 - Insecure Design
    A07:2025 - Authentication Failures
    A08:2025 - Software or Data Integrity Failures
    A09:2025 - Security Logging and Alerting Failures
    A10:2025 - Mishandling of Exceptional Conditions
```



## 1. Brocken Access Control (A01)
Access Control (authorization 의미)
 : 로그인에 성공한 사용자가 행위 하려할 때 → 허용할 지 결정하는 것

절차

식별(identification) → 	인증(authentication) → 인가(authorization)

•인가 : 사용자의 자원에 대한 접근/사용을 허용하는 과정

Broken Access Control
 : 인증된 사용자가 수행할 수 있는 작업에 대한 권한관리 등 적절한 인가 점검 없이 비즈니스 로직 수행

- Access control 적절X (특히 관리자 페이지)
→ 이를 악용: 다른 상요자 계정 접근, 중요 파일 열람,다른 사용자 데이터 수정, 엑세스 권한 변경
- SSH, FTP와 같이 server 접근 가능한 서비스도 access control 필요


### 1) SSRF (Server-Side Request Forgery)
 : 공격자가 서버 속여 공격자 대신 DB에 위조된 요청 보내도록 함
-서버 : client - DB 사이 중간 역할 수행
-취약점 → 일반 사용자 접근 불가한 서버 내부 자원 접근 
	→ 중요데이터 유출, 내부 네트워크 스캔, 임의 코드 실행, 
	   임의 파일 쓰기
-서버가 사용자 입력값으로 URL 받아 처리 하는 서비스
	→ 잠재적으로 SSRF 취약점 존재


### 2) 경로 조작
 : 사용자가 입력하는 입력 값에 대한 유효성 검증X, 그대로 사용할 때 발생가능한 server 시스템 자원 접근에 대한 보안 취약점


ex) ../../../rootfile.txt

- 사용자가 접근해선 안되는 server 중요 파일 내려받거나 삭제 
- 대책 : 입력값 특수문자 검사, 해당 문자 제거 ->  ' " / ₩ ; : -- + 공백


### 3) 위험한 형식 파일 업로드
 : 유효성 점검의 대상이 업로드하려는 파일인 경우

- web shell
: 사용자가 올린 파일이 web server에서 실행 → 공격자가 외부에서 web server 통해 server 원격조종

- 확장자: .asp .jsp .php → SSS (서버에서 실행)


### 보안대책
•authorization check 후 → 로직 수행

•SSRF 대응

- 사용자 입력 최소화
- 입력 값 철저히 검증
- 화이트리스트 방식 → 허용된 확장자만 업로드허용
- server에 upload된 파일 저장 시 : 파일 이름, 경로 임의의 문자열로 변경
- 파일 실행 속성 제거 (서버에서 실행 막기 위해) (rwx의 x)
