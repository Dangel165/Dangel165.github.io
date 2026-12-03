---
layout: post
title: "[EIP 공부하기 5] ERC-4337 계정 추상화는 지갑을 어떻게 바꿀까?"
categories: [docs]
tags: [Ethereum, ERC4337, AccountAbstraction, SmartAccount, Wallet, 리서치]
---

# ERC-4337 계정 추상화는 지갑을 어떻게 바꿀까?

일반적인 이더리움 계정은 개인키로 제어되는 외부 소유 계정인 EOA다. EOA는 구조가 단순하지만 개인키를 잃으면 복구하기 어렵고, 모든 거래 수수료를 ETH로 준비해야 하며, 여러 작업을 한 번에 처리하기도 불편하다.

ERC-4337은 이더리움 합의 계층을 변경하지 않고 스마트 컨트랙트 계정을 일반 지갑처럼 사용할 수 있도록 만든 계정 추상화 표준이다.

## 1. 기존 EOA의 한계

EOA의 거래 유효성은 정해진 서명 규칙으로 확인된다. 개발자가 다음과 같은 기능을 추가하려면 별도의 스마트 컨트랙트 지갑과 중계 시스템을 만들어야 했다.

- 여러 명이 함께 승인하는 다중 서명
- 분실한 계정의 소셜 복구
- 패스키나 다른 서명 방식
- 하루 사용 한도와 세션 키
- 여러 호출을 한 거래처럼 실행
- 서비스가 사용자의 가스비 대신 지불
- ERC-20 토큰으로 가스비 결제

ERC-4337은 계정의 검증과 실행 규칙을 스마트 컨트랙트 코드로 옮겨 이런 기능을 표준화된 흐름에서 사용할 수 있게 한다.

## 2. 핵심 구성 요소

### Smart Account

사용자의 자산을 보관하고 서명 검증 및 실행 규칙을 가진 스마트 컨트랙트 계정이다. `validateUserOp`에서 해당 작업을 허용할지 확인한다.

### UserOperation

사용자가 실행하고 싶은 작업을 표현한 객체다. 일반 거래와 비슷하게 nonce, calldata, 가스 한도, 수수료 한도, 서명 등을 포함하지만 일반 트랜잭션 자체는 아니다.

### Bundler

별도의 UserOperation mempool에서 여러 작업을 모아 하나의 이더리움 거래로 만든다. Bundler는 EntryPoint의 `handleOps`를 호출하고 처리한 가스비를 보상받는다.

### EntryPoint

ERC-4337 흐름의 중심이 되는 공용 스마트 컨트랙트다. 각 UserOperation을 검증하고, 실행하고, 가스비를 정산한다. 지갑과 Bundler는 같은 EntryPoint를 기준으로 상호작용한다.

### Paymaster

조건에 맞는 UserOperation의 가스비를 대신 내는 컨트랙트다. 서비스가 신규 사용자의 첫 거래를 지원하거나 ERC-20 결제를 받아 ETH 가스비를 대신 지불하는 구조를 만들 수 있다.

## 3. 동작 과정

ERC-4337의 기본 흐름은 다음과 같다.

```text
사용자
  ↓ UserOperation 작성·서명
별도 UserOperation mempool
  ↓
Bundler가 여러 작업을 묶음
  ↓ handleOps 호출
EntryPoint
  ↓ 검증
Smart Account의 validateUserOp
  ↓ 성공
실제 호출 실행 및 가스비 정산
```

Bundler는 잘못된 작업을 온체인에 제출해 가스비를 잃지 않도록 먼저 시뮬레이션한다. EntryPoint는 계정 또는 Paymaster가 예치한 자금으로 비용을 정산한다.

## 4. 무엇이 가능해질까?

검증 로직을 스마트 컨트랙트가 결정할 수 있으므로 지갑은 서비스에 맞는 기능을 제공할 수 있다.

- 휴대전화 패스키로 로그인하고 거래 승인
- 보호자나 다른 기기를 이용한 계정 복구
- 여러 전송과 승인을 한 번에 실행
- 특정 게임에서만 사용할 수 있는 세션 키
- 사용 한도와 목적지 제한
- 서비스가 첫 거래의 수수료 후원
- ETH 없이 ERC-20 토큰으로 수수료 처리

사용자는 블록체인의 복잡한 가스 구조를 직접 이해하지 않아도 일반 앱과 비슷한 경험을 얻을 수 있다.

## 5. 실제 사용 사례

Safe는 `Safe4337Module`과 Fallback Handler를 이용해 기존 Safe 계정을 ERC-4337 Smart Account로 사용할 수 있게 한다. EntryPoint가 `validateUserOp`를 호출하면 모듈이 Safe 소유자들의 서명을 확인하고, 검증이 끝나면 UserOperation에 담긴 작업을 실행한다.

- [Safe의 ERC-4337 구조](https://docs.safe.global/advanced/erc-4337/4337-safe)
- [ERC-4337 EntryPoint 설명](https://docs.erc4337.io/smart-accounts/entrypoint-explainer.html)

ERC-4337은 하나의 특정 지갑 제품이 아니라 Bundler, Smart Account, Paymaster가 상호운용할 수 있는 기반을 제공한다. 따라서 게임, 결제 앱, 소셜 앱, 다중 서명 지갑에서 서로 다른 인증과 가스 정책을 구현할 수 있다.

## 6. 한계와 보안상 주의점

계정 로직이 스마트 컨트랙트로 이동하면 유연성은 커지지만 코드 버그가 지갑 자산 전체에 영향을 줄 수 있다. 업그레이드 권한, 복구 로직, 서명 검증을 잘못 구현하면 기존 개인키 지갑보다 공격 표면이 넓어질 수 있다.

Bundler와 Paymaster는 제출 전에 UserOperation을 검증해야 한다. 공격자가 검증 과정에서 많은 자원을 쓰게 하거나 실행 단계에서 실패하도록 만들면 서비스 거부와 비용 손실 문제가 생길 수 있다. ERC-4337이 검증 단계의 상태 접근과 동작을 제한하는 이유도 이런 공격을 줄이기 위해서다.

또한 실제 사용 경험은 Bundler와 Paymaster 인프라의 가용성에 영향을 받는다. 표준 자체는 개방되어 있어도 사용자가 특정 사업자의 RPC와 정책에만 의존하면 새로운 중앙화 지점이 생길 수 있다.

## 7. 느낀 점

ERC-4337은 단순히 지갑에 기능을 추가하는 표준이 아니라 계정이 거래를 검증하는 방법 자체를 프로그래밍 가능하게 만든다는 점이 인상적이었다.

개인키 하나만으로 모든 권한을 관리하는 구조보다 사용자 친화적인 지갑을 만들 수 있지만, 그만큼 Smart Account 코드와 인프라 보안이 중요해진다. 계정 추상화가 보안을 자동으로 해결하는 것이 아니라 보안 정책을 구현할 수 있는 도구를 제공한다고 보는 것이 맞다고 생각한다.

## 앞으로 해볼 것

테스트넷에서 SimpleAccount를 생성하고 UserOperation을 Bundler에 보내 EntryPoint를 통해 실행되는 과정을 확인할 계획이다. Paymaster가 있는 경우와 없는 경우의 가스비 흐름도 비교하고, 잘못된 서명이나 nonce를 사용했을 때 어느 단계에서 거부되는지 분석해 보고 싶다.

## 참고 자료

- [ERC-4337 공식 문서](https://eips.ethereum.org/EIPS/eip-4337)
- [ERC-4337 공식 개발 문서](https://docs.erc4337.io/)
- [EntryPoint 컨트랙트 설명](https://docs.erc4337.io/smart-accounts/entrypoint-explainer.html)
- [Safe와 ERC-4337](https://docs.safe.global/advanced/erc-4337/4337-safe)
