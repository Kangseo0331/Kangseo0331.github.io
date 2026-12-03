---
title: OWASP Top10 -Access Control
date: 2026-12-03
category: techblog
---
# A01:2025 Broken Access Control

## 1. OWASP Top 10이란?

OWASP(Open Worldwide Application Security Project)는 웹 애플리케이션 보안 향상을 위한 오픈소스 프로젝트이다.

OWASP Top 10은 웹 애플리케이션에서 발생할 수 있는 주요 보안 위험 10가지를 정리한 문서이다.

- 2021년에 이어 2025년에도 A01이 1위 유지
- 총 40개의 CWE(Common Weakness Enumeration)가 포함된 항목
- 기존 A10에 포함되었던 SSRF(Server-Side Request Forgery)가 A01에 통합

## 2. Access Control이란?

Access Control(접근 제어)은 사용자가 특정 자원이나 기능에 접근하거나 작업을 수행할 권한이 있는지 확인하는 과정이다.

예를 들어 일반 사용자와 관리자에게 서로 다른 권한을 부여하는 방식이 있다.

- 일반 사용자: 게시글 조회 및 작성
- 관리자: 게시글 관리 및 사용자 관리

사용자의 신원과 권한을 확인하는 과정은 다음과 같이 구분할 수 있다.

1. Identification (식별): 사용자가 누구인지 식별
2. Authentication (인증): 사용자가 주장하는 신원이 실제로 맞는지 확인
3. Authorization (인가): 인증된 사용자가 특정 자원이나 기능을 이용할 권한이 있는지 확인

즉, 로그인에 성공했다고 해서 모든 기능을 사용할 수 있는 것은 아니다. 로그인은 인증 과정이며, 실제 기능 사용 가능 여부는 별도의 인가 과정을 통해 결정된다.

## 3. Broken Access Control이란?

Broken Access Control(불충분한 접근 제어)은 사용자가 자신에게 허용된 권한을 넘어서는 작업을 수행할 수 있는 취약점이다.

접근 제어가 제대로 적용되지 않으면 다음과 같은 문제가 발생할 수 있다.

- 다른 사용자의 개인정보나 데이터 조회 및 수정
- 일반 사용자의 관리자 기능 접근
- 허용되지 않은 비즈니스 기능 수행

### 대표적인 취약점

**1) IDOR (Insecure Direct Object Reference)**

- 사용자가 전달하는 객체의 식별자를 제대로 검증하지 않아 발생하는 취약점
- URL이나 요청 파라미터의 ID를 변경했을 때 다른 사용자의 데이터에 접근할 수 있는 문제
- 예: `/users/100`에서 사용자 ID를 변경하여 타인의 정보 조회

**2) 관리자 페이지 접근 제어 실패**

- 관리자만 접근할 수 있어야 하는 페이지에 일반 사용자도 접근할 수 있는 문제
- 프론트엔드에서 관리자 메뉴를 숨기는 것만으로는 충분하지 않으며, 서버에서도 권한 확인 필요

**3) Path Traversal**

- 파일 경로에 대한 검증이 부족하여 허용된 디렉터리 외부의 파일에 접근할 수 있는 취약점

**4) SSRF (Server-Side Request Forgery)**

- 사용자가 서버로 하여금 공격자가 지정한 URL이나 목적지에 요청을 보내도록 유도하는 취약점
- 서버가 접근할 수 있는 내부 네트워크나 외부 서비스에 의도하지 않은 요청이 전달될 수 있음

## 4. 대응 방안

**1) 서버 측에서 권한 검사**

- 프론트엔드에서 버튼이나 메뉴를 숨기는 것만으로는 충분하지 않음
- 실제 API 요청을 처리하는 서버에서 사용자의 권한을 확인해야 함
- GET, POST, PUT, DELETE 등 각 요청에 대해 필요한 권한 검사 수행
- 사용자가 요청한 데이터의 소유자와 접근 권한 확인

**2) 최소 권한 원칙 (Principle of Least Privilege)**

- 사용자에게 업무 수행에 필요한 최소한의 권한만 부여
- 일반 사용자와 관리자 등 역할에 따라 접근 가능한 기능 구분

**3) 기본 거부 정책 (Deny by Default)**

- 별도로 접근이 허용되지 않은 요청은 기본적으로 거부
- 권한이 명시적으로 확인된 경우에만 접근 허용

**4) 접근 제어 실패 기록 및 모니터링**

- 권한이 없는 사용자의 접근 시도를 로그로 기록
- 반복적인 접근 실패가 발생하면 관리자에게 알림
- API 요청에 대한 Rate Limit을 적용하여 자동화된 접근 시도로 인한 피해 감소

**5) 접근 제어 테스트**

- 일반 사용자와 관리자 등 서로 다른 권한을 가진 계정으로 접근 테스트 수행
- 권한이 없는 페이지와 데이터에 접근할 수 없는지 확인
- Unit Test와 Integration Test에 접근 제어 검사 포함



Broken Access Control은 단순히 로그인을 하지 않은 사용자의 접근만 막는다고 해결되는 문제가 아니다.

인증된 사용자라도 자신의 권한을 넘어서는 작업을 수행할 수 없도록 서버 측에서 일관된 권한 검사를 수행해야 한다.

따라서 최소 권한 원칙과 기본 거부 정책을 적용하고, 접근 제어 실패를 기록하고 테스트하는 과정이 중요하다.

## 참고 자료

1. Cybersecurity Introduction 강의 자료
2. [OWASP Top 10:2025 - A01 Broken Access Control](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/)
3. [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
4. [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
5. [OWASP Web Security Testing Guide - Authorization Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/README)
