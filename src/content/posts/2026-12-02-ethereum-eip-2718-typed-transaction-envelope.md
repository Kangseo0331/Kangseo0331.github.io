---
title: "[Ethereum] EIP-2718: Typed Transaction Envelope"
date: 2026-12-03
category: techblog
---
## 1. EIP-2718이란?

EIP-2718(Typed Transaction Envelope)은 Ethereum에서 다양한 유형의 Transaction을 지원할 수 있도록 Transaction 구조를 확장한 제안

Ethereum에서는 새로운 기능이 추가되면서 기존 Transaction 구조에 새로운 필드와 규칙을 도입할 필요 발생

기존 Transaction과의 호환성을 유지하면서 새로운 유형을 추가하는 데에는 한계 존재

EIP-2718은 Transaction Type과 Transaction Payload를 구분하는 구조를 도입하여 이러한 문제를 해결하고자 한 제안

- 제안자: Micah Zoltu
- 제안일: 2020년 6월 13일
- 공식 문서: https://eips.ethereum.org/EIPS/eip-2718

## 2. 등장 배경: 기존 Transaction 구조의 확장성 문제

기존 Ethereum의 Legacy Transaction은 정해진 필드와 인코딩 구조 사용

**Legacy Transaction의 주요 필드**

- `nonce`: 계정의 Transaction 순서
- `gasPrice`: Gas 한 단위당 지불할 수수료
- `gasLimit`: 사용할 수 있는 최대 Gas 양
- `to`: 수신 주소
- `value`: 전송하는 ETH
- `data`: 추가 데이터 또는 Smart Contract 실행 정보
- `v`, `r`, `s`: Transaction의 Signature 정보

**기존 구조의 문제점**

- 새로운 기능 추가 시 기존 Transaction과의 호환성 고려 필요
- Transaction 유형에 따라 서로 다른 필드와 규칙을 적용할 필요 발생
- 다양한 Transaction 유형을 구분하고 처리하기 위한 공통 구조 필요

EIP-2718은 이러한 확장성 문제를 해결하기 위해 제안

## 3. EIP-2718의 핵심 내용

EIP-2718은 Transaction을 Type과 Payload로 구분하는 구조 정의

**기본 구조**

`TransactionType || TransactionPayload`

- `TransactionType`: Transaction의 유형을 구분하는 값
- `TransactionPayload`: 해당 Transaction 유형에 필요한 실제 데이터
- `||`: 두 데이터를 이어 붙이는 연산

Transaction의 첫 부분에 Type을 배치하고, 뒤에 해당 Type에 맞는 Payload 배치

### 3-1. Transaction Type

Transaction Type은 Transaction의 유형을 식별하는 값

- 1바이트 크기의 Type 값 사용
- `0x00`부터 `0x7f`까지의 범위를 Typed Transaction을 위해 예약
- 각 Type에 따라 서로 다른 Transaction 규칙 적용 가능
- 기존 Legacy Transaction과 새로운 Typed Transaction 구분 가능

### 3-2. Transaction Payload

Transaction Payload는 Transaction Type에 따라 해석되는 실제 데이터

- 각 Transaction Type에 필요한 필드 포함
- 모든 Transaction이 동일한 데이터 구조를 사용할 필요 없음
- 새로운 Transaction 유형 추가 시 기존 구조를 유지하면서 확장 가능

예를 들어 EIP-1559의 Type 2 Transaction은 기존 `gasPrice` 대신 `maxFeePerGas`와 `maxPriorityFeePerGas` 사용

### 3-3. 실제 적용 사례: EIP-1559

EIP-2718의 Typed Transaction 구조는 2021년 4월 Berlin 업그레이드에서 도입됐고, 이때 첫 활용 사례인 EIP-2930(Type 1, 0x01)이 접근할 주소와 Storage Key를 미리 적는 Access List 방식을 추가했다. 
EIP-1559(Type 2, 0x02)는 그 뒤 2021년 8월 London 업그레이드에서 적용된 사례로, Access List를 포함하면서 Base Fee와 Priority Fee 기반의 수수료 방식을 도입했다.

**Type 2 Transaction의 구조**

`0x02 || rlp([chain_id, nonce, max_priority_fee_per_gas, max_fee_per_gas, gas_limit, destination, amount, data, access_list, signature_y_parity, signature_r, signature_s])`



**주요 필드**

- `0x02`: EIP-1559 방식의 Transaction을 나타내는 Type 값
- `chain_id`: Transaction이 속한 네트워크 식별자
- `nonce`: 계정의 Transaction 순서
- `max_priority_fee_per_gas`: gas 당 최대 Priority Fee
- `max_fee_per_gas`: gas 당 지불할 최대 금액
- `gas_limit`: 사용할 수 있는 최대 Gas 양
- `destination`: 수신 주소
- `amount`: 전송하는 ETH의 양
- `data`: 추가 데이터
- `access_list`: Transaction 실행 과정에서 접근할 주소와 Storage Key 목록
- signature_y_parity: 서명에서 공개키를 복구할 때 쓰는 y 좌표의 홀짝 값 (0 또는 1)
- signature_r, signature_s: ECDSA 서명값

**Legacy Transaction과 Type 2 Transaction의 차이**

- Legacy Transaction: 정해진 기존 필드 구조 사용
- Type 2 Transaction: 별도의 Type 값과 EIP-1559 수수료 필드 사용
- Transaction Type에 따라 서로 다른 Payload 해석 가능

### 3-4. Typed Transaction의 확장성

EIP-2718은 특정 Transaction 유형에 종속되지 않는 공통 구조 제공

- 새로운 Transaction Type 추가 가능
- 각 Type에 독립적인 Payload 구조 정의 가능
- 기존 Legacy Transaction과 새로운 Typed Transaction의 공존 지원
- 새로운 기능을 도입할 때 기존 Transaction 구조 전체를 변경해야 하는 부담 감소

## 4. EIP-2718의 의의

EIP-2718을 통해 Ethereum Transaction의 확장성을 높일 수 있는 기반 마련

주요 특징

- Transaction Type과 Payload를 분리하여 구조 확장
- 새로운 Transaction 유형을 독립적으로 정의 가능
- 기존 Transaction과 새로운 Transaction의 호환성 고려
- 이후 등장하는 다양한 Transaction 기능을 수용할 수 있는 기반 제공

EIP-1559뿐 아니라 다른 Typed Transaction도 EIP-2718의 구조를 활용

## 5. 정리

EIP-2718은 Transaction Type과 Transaction Payload를 구분하여 다양한 Transaction 유형을 지원할 수 있도록 만든 제안

기존에 학습했던 Ethereum Transaction의 필드들이 모든 Transaction에서 동일하게 사용되는 것이 아니라, Transaction Type에 따라 서로 다른 구조로 확장될 수 있다는 점을 이해할 수 있었음

EIP-1559가 EIP-2718의 구조를 활용하여 새로운 Transaction Type으로 구현되었다는 점에서 두 EIP의 연관성 확인 가능

### Reference
- EIP-2718: https://eips.ethereum.org/EIPS/eip-2718
- EIP-1559: https://eips.ethereum.org/EIPS/eip-1559
