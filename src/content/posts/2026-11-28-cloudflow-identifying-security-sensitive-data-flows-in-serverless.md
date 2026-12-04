---
title: "CloudFlow: Identifying Security-sensitive Data Flows in Serverless"
date: 2026-11-29
category: papers
---


- **제목**: CloudFlow: Identifying Security-sensitive Data Flows in Serverless Applications
- **저자**: Giuseppe Raffa, Jorge Blasco, Dan O’Keeffe, Santanu Kumar Dash
- **Conference**: 34th USENIX Security Symposium (2025)
- https://www.usenix.org/conference/usenixsecurity25/presentation/raffa

---
## 0. 논문을 선택한 이유

최근에 개발에 대해 공부하면서 배포까지 경험할 기회가 있었다. 말로만 듣던 클라우드를 처음 경험해보았는데, 로컬이 아닌 곳에서 직접 만든 것을 띄우고 실행시킬 수 있다는 것이 굉장히 신기하게 다가왔다. 여기에는 어떤 보안 요소가 필요할지 궁금증이 생겨 논문을 선택하였다. 

## 1. 문제 의식

### 1.1 문제의 배경

최근 Cloud Computing 환경에서는 개발자가 직접 서버를 구축하고 관리하는 대신, 클라우드 제공자가 인프라를 관리하는 Serverless Computing 방식이 널리 활용됨

Serverless 환경에서는 개발자가 서버의 Provisioning, Scaling, Maintenance 등의 작업을 직접 처리하지 않고 애플리케이션의 비즈니스 로직에 집중 가능

> **Serverless와 FaaS**
>
> Serverless는 개발자가 서버 인프라를 직접 관리하지 않고 클라우드 제공자가 제공하는 실행 환경과 서비스를 활용하는 Computing Paradigm임
>
> 여기서 Serverless가 서버 자체가 존재하지 않는다는 의미는 아님. 실제 서버와 인프라는 존재하지만, 이를 생성하고 관리하는 책임을 클라우드 제공자가 담당한다는 의미에 가까움
>
> **FaaS(Function as a Service)** Function 단위로 코드를 배포하고 특정 이벤트가 발생했을 때 실행하는 방식 (AWS Lambda, Google Cloud Functions, Azure Functions 등이 대표적인 예)
>
> 개발자는 Function을 작성하고 실행 조건을 설정하며, 서버의 운영과 관리는 클라우드 제공자가 담당
>
> Serverless와 FaaS는 밀접한 개념이지만 완전히 동일한 용어는 아님. FaaS는 Serverless Computing을 구현하는 대표적인 방식이며, Serverless 환경에는 데이터베이스나 스토리지와 같은 관리형 서비스도 포함됨

Serverless Application은 일반적으로 여러 개의 짧게 실행되는 Stateless Function으로 구성되며, 각 Function은 특정 이벤트를 Trigger로 실행됨

이러한 구조에서는 Function 간 연결이 일반적인 함수 호출이 아니라 SQS, S3 등의 Cloud Service를 통해 이루어질 수 있음

> **Serverless Application의 예시 흐름**
>
> 사용자가 이미지 업로드 기능을 사용하는 상황을 가정
>
> 1. 사용자가 HTTP Request 전송
> 2. 첫 번째 Function이 요청을 처리하고 작업 내용을 SQS에 전달
> 3. SQS에 메시지가 도착하면 두 번째 Function 실행
> 4. 두 번째 Function이 이미지를 처리하고 S3에 저장
> 5. S3에 파일이 업로드되면 세 번째 Function 실행
>
> ```text
> HTTP Request
>      |
>      v
>  Function 1
>      |
>      v
>     SQS
>      |
>      v
>  Function 2
>      |
>      v
>     S3
>      |
>      v
>  Function 3
> ```
>
> 이 구조에서는 Function 1이 Function 2를 직접 호출하지 않음
>
> Function 1이 SQS에 메시지를 전달하면 SQS가 이벤트를 발생시키고, 이를 Trigger로 Function 2가 실행되는 방식임
>
> 이처럼 이벤트를 중심으로 구성된 구조 -> **Event-driven Architecture**

### 1.2 발생한 문제

Serverless Application은 여러 Function과 Cloud Service가 연결된 구조이므로, 전체 데이터 흐름을 파악하기 어려움

특히 기존 Static Analysis 도구는 일반적인 함수 호출 관계를 분석하는 데 적합하지만, 클라우드 서비스에서 발생하는 이벤트와 그에 따른 Function 실행 관계까지 파악하기 어려움

문제의 원인은 크게 세 가지로 구분됨

**① Event-driven Execution**

- Function 간 연결이 일반적인 함수 호출이 아니라 Cloud Service의 이벤트를 통해 이루어짐
- Application Code만 분석하면 어떤 API 호출이 다음 Function의 실행을 유발하는지 파악하기 어려움
- 이벤트를 통해 전달되는 Event Object 역시 서비스마다 구조가 다름

**② Infrastructure Information**

- Function의 실행 조건, Event Trigger, IAM Permission 등의 정보가 Infrastructure Code에 존재
- Application Code만 분석하는 경우 이러한 정보를 놓칠 수 있음
- 실제로 허용된 Cloud API와 실행 가능한 Function의 관계도 함께 고려할 필요가 있음

**③ Cloud Service의 Black-box 특성**

- SQS, S3 등의 Cloud Service 내부 동작은 개발자가 직접 분석할 수 없는 영역
- 클라우드 서비스가 데이터를 어떻게 전달하고 다음 Function을 실행하는지 파악하기 어려움
- 따라서 Static Analysis 과정에서 Cloud Service의 동작을 표현할 별도의 Model이 필요함

> **Static Analysis와 Taint Analysis**
>
> **Static Analysis**는 프로그램을 실제로 실행하지 않고 소스 코드나 프로그램 구조를 분석하는 기법임
>
> **Taint Analysis**는 특정 출처에서 유입된 데이터가 프로그램 내부에서 어떻게 전달되는지 추적하는 분석 기법임
>
> - **Source**: 사용자 입력 등 데이터가 유입되는 지점
> - **Sink**: 보안상 주의가 필요한 데이터 사용 지점
>
> 예를 들어 HTTP Request로 들어온 사용자 입력이 여러 Function을 거쳐 명령 실행이나 데이터 저장에 사용되는지 추적 가능
>
> CloudFlow는 이러한 Data Flow Analysis를 Serverless 환경에서도 수행할 수 있도록 실행 구조와 분석 정보를 변환하는 접근을 제안함

기존 연구에서도 Serverless 환경의 보안 문제를 해결하기 위한 다양한 접근이 존재했지만, Dynamic Analysis나 Runtime Information에 의존하거나 Infrastructure Code의 정보를 충분히 활용하지 못하는 한계가 있었음

따라서 이 논문은 다음과 같은 문제에 집중함

**클라우드 서비스의 이벤트를 통해 연결된 Serverless Function 사이에서 발생하는 Security-sensitive Data Flow를 어떻게 Static Analysis로 탐지할 수 있는가?**

---

## 2. 핵심 아이디어

### 2.1 문제에 접근한 방식

논문에서 제안하는 핵심 아이디어는 기존 Static Analysis 도구가 이해할 수 있도록 Serverless Application의 실행 구조를 변환하는 것임

새로운 Taint Analysis 알고리즘을 제안하기보다는, Infrastructure Code와 Application Code를 함께 분석하여 이벤트 기반 실행 관계를 명시적인 함수 호출 형태로 표현하는 접근을 선택함

이를 통해 기존 Static Analysis 도구를 활용하면서도 Serverless 환경의 Data Flow를 분석할 수 있도록 설계

### 2.2 방법론 및 시스템 구성

CloudFlow의 동작은 크게 세 단계로 구성됨

**① Infrastructure Code와 Application Code 분석**

먼저 Infrastructure Code와 Application Code를 분석하여 애플리케이션의 실행 구조와 데이터 흐름에 필요한 정보를 추출함

- **Infrastructure Code**
  - Function의 실행 설정
  - Event Trigger
  - Function 간 연결 관계
  - IAM Permission
  - 사용자 입력이 유입되는 Source와 보안상 중요한 Sink

- **Application Code**
  - 실제 Function의 구현 내용
  - Cloud API Calls
  - API 호출에 전달되는 입력값
  - Function 내부의 데이터 처리 과정

Infrastructure Code만으로는 실제 데이터가 어떻게 처리되는지 알기 어렵고, Application Code만으로는 Cloud Service가 Function을 어떻게 연결하는지 파악하기 어려움

CloudFlow는 두 정보를 함께 활용하여 Event Object Model을 구성하고 Cloud API 호출과 이벤트의 관계를 파악함

**② Synchronous Representation 생성**

CloudFlow의 핵심 아이디어 중 하나는 Event-driven Asynchronous Application을 Static Analysis가 분석할 수 있는 Synchronous Representation으로 변환하는 것임

기존 Serverless Application에서는 클라우드 서비스가 이벤트를 발생시키고, 해당 이벤트를 통해 다음 Function이 실행됨

이러한 관계는 일반적인 함수 호출 관계와 다르기 때문에 기존 Static Analysis 도구가 분석하기 어려움

CloudFlow는 Event Object Model을 기반으로 각 Cloud API가 Trigger하는 Handler에 대해 두 가지 코드를 생성하고 삽입함

- Event Object를 초기화하는 코드
- 해당 Event Object를 입력값으로 전달하는 명시적인 Handler 호출 코드

이를 통해 원래는 클라우드 이벤트를 통해 간접적으로 실행되던 Handler의 관계를 코드상에서 명시적인 함수 호출 형태로 표현

> **Synchronous Representation이 필요한 이유**
>
> 기존 구조에서는 다음과 같이 동작
>
> ```text
> Function 1
>     |
>     v
>    SQS
>     |
>     | Event 발생
>     v
> Function 2
> ```
>
> Function 1이 Function 2를 직접 호출하지 않기 때문에 일반적인 Call Graph에서는 두 함수의 관계가 명확하게 나타나지 않을 수 있음
>
> CloudFlow는 분석을 위해 다음과 같은 명시적인 Handler 호출 관계를 생성
>
> ```text
> Function 1
>     |
>     v
> Event Object 생성
>     |
>     v
> Function 2(Event Object)
> ```
>
> 이는 실제 Serverless Application의 실행 방식을 변경하려는 것이 아니라, Static Analysis가 데이터 흐름을 추적할 수 있도록 분석용 표현을 만드는 과정임

**③ Static Analysis Model 생성 및 Data Flow Identification**

마지막 단계에서는 Static Analysis에 필요한 Model을 생성함

CloudFlow는 두 종류의 Model을 활용

- **Application-specific Model**
  - 분석 대상 애플리케이션에 특화된 Model
  - 예를 들어 애플리케이션의 Public API Endpoint 등을 대상으로 함

- **Cloud API-specific Model**
  - 특정 Cloud API에 적용되는 Model
  - API Documentation을 기반으로 생성하며, 애플리케이션과 독립적으로 활용 가능

또한 Permission 정보를 이용하여 실제 애플리케이션에서 허용된 Cloud API와 관련된 Model을 선택함

이후 생성된 Model과 Synchronous Representation을 기존 Static Analysis 도구에 전달하여 Data Flow를 탐지함

논문에서는 Python Application을 분석하기 위해 **Pysa**를 사용함

> **Pysa**
>
> Pysa는 Python 프로그램을 대상으로 하는 Static Taint Analysis 도구임
>
> Source와 Sink를 Model로 정의하고, Source에서 시작된 데이터가 프로그램 내부를 거쳐 Sink까지 전달되는지 분석 가능
>
> CloudFlow는 새로운 Taint Analysis 알고리즘을 제안하는 것이 아니라, Serverless Application을 Pysa가 분석할 수 있는 형태로 변환하고 필요한 Model을 제공하는 방식으로 기존 도구를 활용함

---

## 3. 실험

### 3.1 실험 결과 및 성과

CloudFlow의 효과를 검증하기 위해 논문에서는 CloudBench를 이용한 Microbenchmark 평가와 실제 Serverless Application 분석을 진행함

**① CloudBench를 이용한 평가**

연구진은 CloudFlow의 분석 정확도를 평가하기 위해 CloudBench라는 새로운 Microbenchmark Suite를 제작

- AWS와 Serverless Framework를 사용하는 Python 기반
- 총 40개의 Microbenchmark로 구성
- Serverless 환경에서 발생하는 보안 관련 Data Flow 분석에 초점

평가 결과 CloudFlow는 40개 중 37개를 통과하여 **92.5%의 성공률**을 기록함

기존 Baseline은 27개를 통과했으며, CloudFlow가 기존 접근보다 더 많은 테스트 사례를 처리할 수 있음을 확인

나머지 3개 중 1개는 False Positive, 2개는 False Negative로 확인됨

**② 실제 Serverless Application 분석**

CloudFlow를 실제 애플리케이션에도 적용하기 위해 AWSomePy Dataset에서 104개의 Python 기반 Serverless Application을 선정하여 분석

분석 결과 총 205개의 Security-sensitive Data Flow를 식별

| 분류 | Data Flow 수 |
|---|---:|
| Vulnerability | 11 |
| Potential Vulnerability | 64 |
| No Vulnerability | 130 |
| **Total** | **205** |

여기서 Security-sensitive Data Flow가 모두 실제 취약점을 의미하는 것은 아님

예를 들어 S3 Bucket 사이에서 데이터를 전달하는 흐름은 민감한 정보가 포함되어 있는지에 따라 정보 유출 문제가 될 수도 있고, 정상적인 데이터 전송일 수도 있음

따라서 연구진은 식별한 Data Flow를 수동으로 검증하고 세 가지 범주로 분류

실제로 확인된 11개의 취약점은 다음과 같이 구분됨

| 취약점 유형 | 개수 | 설명 |
|---|---:|---|
| Code Injection via HTTP | 5 | HTTP 요청을 통해 전달된 입력값이 명령 실행에 사용되는 문제 |
| Code Injection via CLI | 2 | 검증되지 않은 CLI 입력값이 명령 실행에 사용되는 문제 |
| Exception Traceback Leakage | 4 | 예외 처리 과정에서 상세한 Traceback 정보가 사용자에게 노출되는 문제 |

11개의 취약점은 총 5개의 애플리케이션에서 발견됨

이 결과는 실제 Serverless Application에서도 보안상 주의가 필요한 Data Flow가 존재하며, 이를 Static Analysis로 탐지할 수 있음을 보여줌

**③ Performance Evaluation**

CloudFlow의 분석 과정에서 발생하는 성능 오버헤드도 평가

- Median Overhead: 5.7%
- 75%의 애플리케이션: 12.8% 이하
- Maximum Overhead: 33.6%

분석 시간이 증가하는 주요 원인은 Pysa의 Type Inference와 Data Flow Identification으로 확인됨

이를 통해 CloudFlow 자체의 처리 오버헤드는 전반적으로 수용 가능한 수준임을 확인

### 3.2 한계

CloudFlow는 Serverless Application의 Data Flow를 분석할 수 있는 접근을 제안했지만, 현재 구현에는 몇 가지 제약이 존재함

**① 제한된 Infrastructure Code 분석**

- 현재 구현은 애플리케이션당 하나의 YAML Infrastructure File만 처리
- 실제 분석 대상 104개 중 21개 애플리케이션은 여러 Infrastructure File을 포함
- 이 경우 전체 인프라 구성을 반영하지 못해 분석 결과가 부분적일 수 있음

**② 제한된 Cloud API 지원**

- 현재 구현은 4개 AWS Service의 총 9개 API를 지원
- 지원하지 않는 Cloud API를 사용하는 경우 관련 Data Flow를 충분히 분석하지 못할 수 있음
- 실제 분석 대상 중 하나에서는 AWS RDS API Model이 없어 SQL Injection 취약점을 탐지하지 못한 사례도 존재

**③ 제한된 Programming Language 지원**

- 현재 구현은 Python과 Pysa를 중심으로 구성
- JavaScript 등 다른 언어를 분석하려면 해당 언어에 맞는 AST 처리 도구와 Static Analysis 도구, API Model이 필요

**④ Runtime 정보에 대한 한계**

- Static Analysis는 실제 실행 없이 프로그램을 분석하기 때문에 Runtime에서 생성되는 리소스나 동적인 설정을 완벽하게 반영하기 어려움
- 이러한 경우 Static Analysis만으로 Data Flow를 정확하게 파악하기 어려우며, Dynamic Analysis와의 결합 필요

**⑤ API Model 생성의 수작업 의존성**

- Cloud API Model은 현재 API Documentation을 수동으로 분석하여 구성
- 지원 API가 증가할수록 Model 작성과 관리에 필요한 비용도 증가
- 논문에서는 향후 NLP 기반 API Documentation 분석을 통한 자동화 가능성을 제시

---

## 4. 리뷰

### 4.1 느낀 점 및 배운 점

이번 논문에서 가장 인상 깊었던 부분은 새로운 분석 알고리즘을 만드는 것보다, 기존 분석 도구가 이해할 수 있는 형태로 문제를 변환하는 접근이었다. 

CloudFlow는 Serverless 환경에서 발생하는 복잡한 이벤트 연결 관계를 분석하기 위해 Infrastructure Code와 Application Code를 함께 활용했다. 

특히 Event-driven 구조를 Synchronous Representation으로 변환하여 기존 Static Analysis 도구를 활용할 수 있도록 한 점이 핵심이라고 생각한다. 

이를 통해 보안 분석에서는 단순히 취약점 탐지 알고리즘만 중요한 것이 아니라, 분석 대상의 구조와 특성을 이해하고 기존 도구가 처리할 수 있는 형태로 표현하는 과정도 중요하다는 점을 배웠다. 

또한 실제 애플리케이션 분석에서 205개의 Security-sensitive Data Flow 중 11개만 실제 취약점으로 확인되었다는 점도 흥미로웠다. 

단순히 의심스러운 Data Flow를 찾는 것과 실제 취약점을 판별하는 것은 별개의 과정이며, Static Analysis 결과에 대한 추가 검증이 필요하다는 점을 확인했다. 

### 4.2 다른 분야에 적용할 가능성

CloudFlow의 핵심 접근 방식은 Serverless 환경에만 한정되지 않는다.

핵심은 여러 구성 요소가 직접적인 함수 호출이 아닌 외부 서비스나 이벤트를 통해 연결되는 구조를 분석 가능한 형태로 변환하는 것이다. 

**Microservice Architecture**

Microservice 환경에서도 서비스 간 통신에 Message Queue 등을 활용하는 경우가 있다. 

이벤트를 통한 서비스 간 연결 관계를 분석 가능한 형태로 표현한다면, 여러 서비스에 걸친 민감한 데이터의 흐름을 추적하는 데 활용 가능할 것으로 생각한다. 


### 4.3 더 읽어볼 논문

CloudFlow의 핵심 주제인 Serverless 구조 분석과 Asynchronous Program의 Static Analysis를 더 이해하기 위해 다음 연구를 함께 읽어볼 만함

**① Static Call Graph Construction in AWS Lambda Serverless Applications (2019)**

- https://www.usenix.org/conference/hotcloud19/presentation/obetz
- Serverless 환경에서 기존 Call Graph가 Function과 Cloud Service 사이의 연결 관계를 충분히 표현하지 못하는 문제를 다룸. Extended Service Call Graph라는 개념을 제안하며, CloudFlow의 Synchronous Representation과 비교해 보기 좋음

**② Static Analysis for Asynchronous JavaScript Programs (2019)**

- https://doi.org/10.4230/LIPIcs.ECOOP.2019.8
- JavaScript의 Promise, Callback 등 Asynchronous Construct로 인해 명시적으로 드러나지 않는 Data Flow를 분석하는 연구임. CloudFlow를 JavaScript로 확장할 때 고려할 수 있는 Static Analysis 접근을 이해하는 데 도움

두 논문은 각각 Serverless 환경의 실행 관계 표현과 Asynchronous Program의 Data Flow 분석에 초점을 두므로 CloudFlow가 해결하려는 문제의 배경을 더 깊이 이해하기 위한 참고 자료로 적합하다. 

---

#### 참고자료

- Giuseppe Raffa et al., "CloudFlow: Identifying Security-sensitive Data Flows in Serverless Applications", 34th USENIX Security Symposium, 2025.
- Matthew Obetz et al., "Static Call Graph Construction in AWS Lambda Serverless Applications", USENIX HotCloud 2019.
- Thodoris Sotiropoulos and Benjamin Livshits, "Static Analysis for Asynchronous JavaScript Programs", ECOOP 2019.
