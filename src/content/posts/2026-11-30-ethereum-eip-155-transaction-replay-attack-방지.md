---
title: "[Ethereum] EIP-155: Transaction Replay Attack 방지"
date: 2026-12-01
category: techblog
---
## 1. EIP-155

EIP-155(Simple Replay Attack Protection)는 Ethereum Transaction이 서로 다른 Blockchain Network에서 재사용되는 Replay Attack을 방지하기 위해 제안된 개선안

Ethereum은 하나의 네트워크만 존재하는 것이 아니라 Mainnet, Testnet 및 별도의 Chain ID를 사용하는 다양한 네트워크로 구성되어 있다. 이때 서로 다른 네트워크가 동일하거나 호환되는 Transaction 구조를 사용한다면 한 네트워크에서 생성한 Transaction이 다른 네트워크에서도 유효하게 처리될 가능성이 있다.

EIP-155는 이러한 문제를 해결하기 위해 Transaction의 Signature 생성 과정에 Chain ID를 포함하는 방식을 제안했다.

- 제안자: Vitalik Buterin
- 제안일: 2016년 10월 14일
- 적용 Hard Fork: Spurious Dragon
- 공식 문서: https://eips.ethereum.org/EIPS/eip-155

## 2. 등장 배경: Replay Attack

Replay Attack: 이미 유효하게 생성된 Transaction이나 인증 정보를 다른 환경에서 다시 사용하여 동일한 동작을 발생시키는 공격

예) Ethereum과 Ethereum Classic처럼 네트워크가 분리된 상황

두 네트워크가 Transaction을 검증하는 방식과 계정 구조를 공유한다면, 한 네트워크에서 생성하고 서명한 Transaction이 다른 네트워크에서도 유효한 것으로 인정될 가능성이 있다.

이 경우 사용자가 Ethereum에서 ETH를 전송하기 위해 생성한 Transaction이 Ethereum Classic에서도 재사용될 수 있다. 즉, 사용자는 하나의 네트워크에서만 Transaction을 실행하려고 했지만 다른 네트워크에서도 동일한 동작이 발생할 수 있는 것이다.

이를 방지하기 위해서는 Transaction이 어느 네트워크를 대상으로 생성되었는지 구분할 수 있어야 한다.

## 3. 핵심 내용

EIP-155는 Transaction의 Signature를 생성할 때 Chain ID를 함께 포함하도록 변경했다.

기존 Transaction 정보 기반의 서명 데이터 구성: 

`(nonce, gasPrice, startgas, to, value, data)`

EIP-155: Chain ID와 두 개의 0 값 추가



`(nonce, gasPrice, startgas, to, value, data, chainId, 0, 0)`

*Chain ID: Transaction이 실행될 네트워크를 식별하는 값

예) Ethereum Mainnet의 Chain ID는 1이다.

이처럼 Signature 생성 과정에 Chain ID를 포함하면 서로 다른 Chain에서 동일한 Transaction을 그대로 재사용하기 어려워진다.

또한 EIP-155는 Signature의 v 값에도 Chain ID를 반영한다.

`v = {0,1} + CHAIN_ID * 2 + 35`

이를 통해 Transaction의 서명을 복구하고 검증하는 과정에서 해당 Transaction이 어떤 Chain을 대상으로 생성되었는지 구분할 수 있다.

## 4. 의의

EIP-155의 핵심은 단순히 Transaction에 Chain ID라는 정보를 추가했다는 것에 그치지 않는다.

기존에는 Transaction의 서명이 유효하다면 다른 호환 네트워크에서도 재사용될 가능성이 있었지만, 이제는 서명 과정에서 네트워크 정보를 함께 고려하게 되었다.

이를 통해 서로 다른 Blockchain Network 간 Transaction의 독립성을 높이고 Replay Attack을 방지할 수 있게 되었다.

특히 이후 등장한 다양한 Ethereum 호환 네트워크에서도 Chain ID를 활용하여 각 네트워크의 Transaction을 구분하는 방식이 중요하게 사용되고 있다.

## 5. 정리

EIP-155는 Transaction의 Signature 생성 과정에 Chain ID를 포함하여 Replay Attack을 방지하는 개선안이다.

기존에 학습했던 Transaction의 Signature가 단순히 사용자의 소유권을 증명하는 역할뿐 아니라, 어느 네트워크에서 유효한 Transaction인지 구분하는 데에도 활용된다는 점을 이해할 수 있었다.

이를 통해 Ethereum의 Transaction은 단순한 데이터 전송이 아니라, 네트워크의 특성까지 고려하여 검증되는 구조라는 점을 알 수 있었다.

### Reference
- EIP-155: https://eips.ethereum.org/EIPS/eip-155
- 블록체인 응용 수업 중 replay attack 보고서 : 
