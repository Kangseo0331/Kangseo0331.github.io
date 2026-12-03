---
title: "[Ethereum] EIP-1559: Ethereum Transaction의 Gas Fee 구조 개선"
date: 2026-12-02
category: techblog
---
## 1. EIP-1559란?

EIP-1559(Fee Market Change)는 Ethereum의 Transaction 수수료 구조를 개선하기 위해 제안된 EIP

Ethereum에서는 Transaction 실행 시 네트워크 자원을 사용하며, 이에 대한 수수료인 Gas Fee 지불 필요

기존에는 사용자가 직접 Gas Price를 설정하고, Block Proposer가 더 높은 수수료를 제시한 Transaction을 우선적으로 처리하는 경매 방식으로 수수료 결정

EIP-1559는 기존 수수료 구조의 문제를 개선하기 위해 Base Fee와 Priority Fee를 도입한 제안

- 제안일: 2019년 4월 13일
- 적용 Hard Fork: London
- 공식 문서: https://eips.ethereum.org/EIPS/eip-1559

## 2. 등장 배경: 기존 Gas Fee 방식의 문제점

기존 Ethereum에서는 Transaction 전송 시 사용자가 Gas Price를 직접 설정

- Gas Price: Gas 한 단위당 지불할 수수료
- Block Proposer는 일반적으로 더 높은 Gas Price를 제시한 Transaction을 우선적으로 처리
- 사용자는 Transaction의 빠른 처리를 위해 더 높은 Gas Price 설정 가능

기존 방식의 주요 문제점

**① 수수료 예측의 어려움**

- 네트워크 혼잡도에 따라 적절한 Gas Price가 달라짐
- 사용자는 Transaction이 처리되기 위해 어느 정도의 수수료를 설정해야 하는지 예측하기 어려움

**② 과도한 수수료 경쟁**

- Transaction을 빠르게 처리하려는 사용자 간 Gas Price 경쟁 발생
- 높은 Gas Price를 제시해야 Transaction이 우선적으로 처리될 가능성 증가
- 사용자의 수수료 부담 증가 가능성

**③ 비효율적인 수수료 시장**

- 적절한 Gas Price를 찾기 위해 사용자가 반복적으로 수수료 조정
- 네트워크 상황에 따른 수수료 변동성 증가

EIP-1559는 이러한 문제를 개선하기 위해 새로운 수수료 결정 구조 제안

## 3. EIP-1559의 핵심 내용

기존 Gas Price 중심의 수수료 구조를 개선하기 위해 Base Fee와 Priority Fee 도입

### 3-1. Base Fee

Base Fee는 Transaction 실행을 위해 기본적으로 지불해야 하는 수수료

- 네트워크의 사용량에 따라 블록마다 조정
- 이전 블록의 Gas 사용량이 목표 사용량보다 높으면 Base Fee 증가
- 이전 블록의 Gas 사용량이 목표 사용량보다 낮으면 Base Fee 감소
- Base Fee는 Block Proposer에게 지급되지 않고 소각(Burn)

**Base Fee 조정 방식**

- Ethereum은 블록의 목표 Gas 사용량을 기준으로 Base Fee 조정
- 네트워크 사용량 증가 시 Base Fee 상승
- 네트워크 사용량 감소 시 Base Fee 하락
- 블록의 목표 Gas 사용량보다 더 많은 Transaction을 수용할 수 있도록 최대 Block Gas Limit을 목표 사용량의 약 2배로 설정

### 3-2. Priority Fee

Priority Fee는 Transaction의 우선적인 처리를 유도하기 위해 추가로 지불하는 수수료

- 사용자가 직접 설정 가능
- Block Proposer에게 지급
- 네트워크 혼잡도가 높거나 빠른 처리가 필요한 경우 높게 설정 가능

Base Fee와 Priority Fee의 역할

- Base Fee: 네트워크 사용에 필요한 기본 수수료
- Priority Fee: Transaction 처리를 위한 추가 보상

### 3-3. Max Fee Per Gas

EIP-1559에서는 사용자가 지불할 수 있는 최대 수수료를 제한하는 필드 도입

**주요 필드**

- `maxFeePerGas`
  - Gas 한 단위당 지불할 의사가 있는 최대 수수료
  - Base Fee와 Priority Fee를 합한 실제 수수료의 상한

- `maxPriorityFeePerGas`
  - Gas 한 단위당 추가로 지급할 의사가 있는 최대 Priority Fee
  - Block Proposer에게 지급되는 추가 수수료의 상한

**실제 수수료 계산**

`Effective Gas Price = Base Fee + Effective Priority Fee`

Effective Priority Fee는 다음 조건에 따라 결정

- `maxPriorityFeePerGas`를 초과할 수 없음
- `maxFeePerGas - Base Fee`를 초과할 수 없음

사용자가 설정한 최대 수수료와 실제 네트워크 상황에 따라 최종 Gas Price 결정

### 3-4. EIP-1559의 Transaction 구조

EIP-1559가 적용된 Transaction은 Type 2 Transaction으로 구분

**Legacy Transaction과 Type 2 Transaction 비교**

| Legacy Transaction | Type 2 Transaction |
|---|---|
| gasPrice | maxFeePerGas |
| gasPrice | maxPriorityFeePerGas |
| gasLimit | gasLimit |
| nonce | nonce |
| to | to |
| value | value |
| data | data |

- Legacy Transaction: `gasPrice` 하나로 Gas 단위당 지불할 수수료 설정
- Type 2 Transaction: 최대 수수료와 추가 수수료를 별도로 설정
- 새로운 수수료 구조를 활용한 Transaction 유형

## 4. EIP-1559의 의의

EIP-1559를 통해 변경된 주요 사항

- 네트워크 사용량에 따라 Base Fee가 자동으로 조정되는 구조 도입
- Priority Fee를 통한 Transaction 처리 추가 보상 제공
- Base Fee 소각을 통한 새로운 수수료 처리 방식 도입
- 사용자가 최대 수수료를 설정할 수 있도록 수수료 구조 개선
- 기존 Gas Price 중심의 경매 방식에서 새로운 수수료 시장 구조로 전환

현재 Ethereum의 Type 2 Transaction에서 EIP-1559의 수수료 구조 사용

## 5. 정리

EIP-1559는 기존 Gas Price 중심의 경매 방식을 개선하고 Base Fee와 Priority Fee를 도입한 제안

기존에 학습했던 `gasLimit`이 Transaction에서 사용할 수 있는 최대 Gas 양을 의미했다면, EIP-1559에서는 `maxFeePerGas`와 `maxPriorityFeePerGas`를 통해 수수료 지불 방식 세분화

Transaction 실행 비용뿐 아니라 네트워크 혼잡도와 수수료 경쟁 문제까지 고려한 개선안이라는 점에서 의미가 있음

### Reference
- EIP-1559: https://eips.ethereum.org/EIPS/eip-1559
