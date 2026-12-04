---
title: Fuzzing과 Fuzzer의 종류 및 특징
date: 2026-12-04
category: techblog
---
## 1. Fuzzing

- **Fuzzing(Fuzz Testing)**: 프로그램에 다양한 입력값을 반복적으로 전달하고, 실행 과정에서 발생하는 오류나 예상하지 못한 동작을 탐지하는 Software Testing 기법
- 자동으로 입력을 생성하거나 기존 입력을 변형하여 테스트하는 방식
- 개발자가 미리 예상하지 못한 입력 상황까지 확인할 수 있다는 특징

### Fuzzing의 목적

- 프로그램의 Crash 탐지
- Memory 오류 탐지
- 예상하지 못한 동작 및 예외 상황 탐지
- 프로그램의 안정성과 신뢰성 검증
- Security Vulnerability 발견

### Fuzzing의 기본 동작 과정

1. **Input 준비**
   - 테스트 대상 프로그램에 전달할 초기 입력값 준비
   - 기존에 정상적으로 처리되는 입력값을 Seed로 활용 가능

2. **Input 생성 및 변형**
   - 기존 입력값을 변형하거나 새로운 입력값 생성
   - 입력값의 크기, 구조, 데이터 등을 변경

3. **Target 실행**
   - 생성된 입력값을 테스트 대상 프로그램에 전달
   - 프로그램의 실행 결과 확인

4. **결과 분석**
   - Crash, Hang, Memory Error 등의 비정상적인 동작 확인
   - 새로운 Code Coverage가 발견된 입력값을 저장하는 방식도 존재

5. **반복 수행**
   - 새로운 입력값을 생성하고 테스트하는 과정 반복

## 2. Fuzzing의 종류

Fuzzing은 입력값을 생성하는 방식과 프로그램을 분석하는 방식에 따라 구분 가능

### 2-1. 입력값 생성 방식에 따른 분류

**1) Mutation-based Fuzzing**

- 기존에 존재하는 입력값을 변형하여 새로운 Test Case 생성
- 기존 입력값을 Seed로 활용
- 입력값의 일부를 변경하거나 삭제, 추가하는 방식
- 기존 입력의 구조를 어느 정도 유지하면서 다양한 입력을 생성할 수 있음

**2) Generation-based Fuzzing**

- 미리 정의된 규칙이나 입력 형식을 기반으로 새로운 Test Case 생성
- 기존 입력값을 반드시 필요로 하지 않음
- Protocol, File Format 등의 구조를 반영한 입력 생성에 활용 가능
- 복잡한 입력 구조를 고려할 수 있지만, 생성 규칙이나 모델을 준비해야 한다는 특징

### 2-2. 프로그램 분석 방식에 따른 분류

**1) Black-box Fuzzing**

- 프로그램 내부 구조나 Source Code에 대한 정보 없이 테스트 수행
- 외부에서 입력값을 전달하고 실행 결과를 관찰하는 방식
- 내부 Code Coverage를 확인하지 않는 일반적인 형태
- 프로그램의 내부 구현을 알 수 없는 상황에서도 적용 가능

**2) White-box Fuzzing**

- 프로그램의 Source Code와 내부 구조를 활용하는 방식
- 코드 분석을 통해 입력값에 따른 실행 경로를 파악
- Symbolic Execution 등의 기법을 활용할 수 있음
- 내부 구조를 활용할 수 있지만 분석 과정에서 높은 연산 비용이 발생할 수 있음

**3) Grey-box Fuzzing**

- 프로그램 내부의 일부 정보를 활용하는 방식
- Code Coverage 등의 실행 정보를 수집하여 입력값 생성에 활용
- 새로운 실행 경로를 발견한 입력값을 저장하고 추가 변형에 활용
- Black-box와 White-box의 중간적인 접근 방식

### 2-3. Coverage-guided Fuzzing

- **Coverage-guided Fuzzing**: 프로그램의 Code Coverage 정보를 활용하여 입력값 생성 과정을 개선하는 Fuzzing 방식
- 입력값을 실행했을 때 새로운 Code Coverage가 발견되면 해당 입력값을 Corpus에 추가
- 저장된 입력값을 다시 변형하여 새로운 실행 경로 탐색
- 반복적인 Feedback을 통해 테스트 범위를 확장하는 방식

**Corpus**
- Fuzzing에 사용되는 입력값들의 집합
- 초기 Seed뿐만 아니라 새로운 Coverage를 발견한 입력값도 포함 가능

**Code Coverage**
- 테스트 과정에서 프로그램의 코드가 얼마나 실행되었는지를 나타내는 지표
- Line Coverage, Branch Coverage 등의 측정 방식 존재

Coverage-guided Fuzzing은 Mutation-based Fuzzing과 함께 사용되는 경우가 많음

## 3. 대표적인 Fuzzer

### 3-1. AFL++

- **AFL++(American Fuzzy Lop Plus Plus)**: Coverage-guided Fuzzer
- 기존 AFL을 기반으로 다양한 기능과 개선 사항을 추가한 프로젝트
- 주로 C/C++ 프로그램의 Fuzzing에 활용
- Instrumentation을 통해 프로그램의 실행 경로 정보 수집
- 기존 입력값을 변형하고 새로운 Coverage를 발견한 입력값을 Corpus에 추가하는 방식

*Instrumentation: 프로그램의 실행 과정에서 어떤 일이 일어나는지 확인할 수 있도록 프로그램 코드나 실행 파일에 추가적으로 코드를 삽입하거나 실행환경을 설정하는 것
- 특히 그레이 박스에서 역할이 두드러짐 
- 주요 기능
    - 분기마다 추적 코드를 심기
    - 어떤 코드 블록과 분기가 실행되었는지 실시간으로 기록해 퍼저에 전달


**주요 특징**

- Coverage-guided Mutation 지원
- 다양한 Instrumentation 방식 지원
- Seed Corpus를 기반으로 입력값 변형
- Crash 및 Hang 탐지
- Parallel Fuzzing 지원

**활용 분야**

- C/C++ 프로그램 및 Library 테스트
- File Parser 테스트
- Binary 및 Network Service 테스트 등

### 3-2. Jackalope

- **Jackalope**: Google Project Zero에서 공개한 Binary Coverage-guided Fuzzer
- Source Code가 없는 Black-box Binary를 대상으로도 Fuzzing 가능
- Windows, macOS, Linux, Android 지원

**주요 특징**

- Binary Instrumentation에 TinyInst 활용
- Coverage 정보를 수집하여 새로운 실행 경로 탐색
- File 및 Shared Memory를 통한 입력값 전달 지원
- Custom Mutator 및 Instrumentation 구성 가능
- 여러 Thread와 여러 Machine을 활용한 Parallel Fuzzing 지원

**활용 분야**

- Source Code가 제공되지 않는 Binary 테스트
- 다양한 운영체제 환경의 프로그램 테스트
- 별도의 Customization이 필요한 Fuzzing 환경

### 3-3. libFuzzer

- **libFuzzer**: LLVM에서 제공하는 In-process, Coverage-guided Fuzzing Engine
- 프로그램 전체를 외부 프로세스로 반복 실행하는 대신, 특정 함수에 입력값을 전달하는 방식
- Target Function을 정의하고 해당 함수에 다양한 입력값 전달
- Code Coverage 정보를 활용하여 새로운 실행 경로 탐색

**주요 특징**

- In-process Fuzzing 지원
- Coverage-guided Input Mutation
- LLVM Sanitizer와 함께 활용 가능
- 특정 함수나 Library를 대상으로 테스트 가능
- 별도의 Fuzz Target 작성 필요

**활용 분야**

- C/C++ Library 테스트
- Parser 및 API 테스트
- 특정 함수의 입력 처리 과정 검증

## 4. Fuzzer 비교

| 구분 | AFL++ | Jackalope | libFuzzer |
|---|---|---|---|
| 주요 방식 | Coverage-guided | Coverage-guided | Coverage-guided |
| 실행 방식 | Fork server | 별도 Target 프로세스 | In-process |
| 계측 방식 | 컴파일 타임 계측 | TinyInst 기반 동적 Binary 계측 | 컴파일 타임 계측 |
| 주요 대상 | Source Code 및 Binary 등 | Binary | 특정 함수 및 Library |
| 주요 특징 | 다양한 Instrumentation과 Mutation | Binary Fuzzing 및 Customization | 함수 단위 Fuzzing |
| 주요 환경 | 여러 운영체제 및 Instrumentation 환경 | Windows, macOS, Linux, Android | LLVM 기반 개발 환경 |

*TinyInst : 소스코드 없이 실행 파일에서 어느 코드가 실행됐는지 확인하는 도구

### 차이점 정리

**AFL++**
- 다양한 Instrumentation 방식을 제공
- Source Code가 있는 프로그램을 대상으로 활용하기 편리
- Binary-only Fuzzing을 위한 별도 Mode도 지원

**Jackalope**
- Source Code가 없는 Binary를 대상으로 하는 데 초점
- TinyInst 기반 Instrumentation 활용
- Customization 및 Distributed Fuzzing 지원

**libFuzzer**
- In-process 방식으로 특정 함수에 입력값 전달
- Fuzz Target을 직접 작성해야 함
- LLVM Sanitizer와 함께 활용하기 적합

세 도구 모두 Coverage-guided Fuzzing을 지원하지만, Target을 실행하는 방식과 적용 환경에 차이가 있음
