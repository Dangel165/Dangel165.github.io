---
layout: post
title: "[오픈소스 취약점 분석] jwx AES-CBC JWE 복호화 버퍼 제한 우회"
categories: [bugbounty]
tags: [BugBounty, Go, JWX, JWE, AES-CBC, DoS, CWE-770, 오픈소스보안]
---

# jwx AES-CBC JWE 복호화 버퍼 제한 우회 분석

- 카테고리: BugBounty
- 공개 Advisory: [GHSA-fwxx-3x64-3p3m](https://github.com/lestrrat-go/jwx/security/advisories/GHSA-fwxx-3x64-3p3m)
- 공식 심각도: Low, CVSS 3.1 3.7
- CVSS 벡터: `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:L`
- CWE: CWE-770, Allocation of Resources Without Limits or Throttling
- 보고자: [Dangel165](https://github.com/Dangel165)

## 1. 개요

Go의 JOSE 구현체인 `lestrrat-go/jwx`에서 AES-CBC 방식의 JWE를 복호화할 때, 설정된 `WithCBCBufferSize` 제한보다 큰 메모리를 인증 전에 할당하는 문제를 발견했다.

공격자가 제어하는 JWE ciphertext가 복호화 함수에 전달되면 라이브러리는 인증 태그가 올바른지 확인하기 전에 ciphertext 크기에 비례한 버퍼를 생성했다. 따라서 인증에 실패하는 데이터도 먼저 큰 메모리 할당을 발생시킬 수 있었다.

1 MiB로 버퍼 제한을 설정한 상태에서 4 MiB의 합성 ciphertext는 약 12.6 MiB, 32 MiB ciphertext는 약 100.7 MiB의 추가 할당을 발생시켰다. 복호화 결과는 정상적으로 실패했지만 메모리 할당은 실패가 반환되기 전에 이미 발생했다.

## 2. 타겟 선정

### 타겟

- 저장소: [lestrrat-go/jwx](https://github.com/lestrrat-go/jwx)
- 언어: Go
- 분야: JWA, JWE, JWK, JWS, JWT를 포함하는 JOSE 구현
- 취약 패키지: `github.com/lestrrat-go/jwx/v3`, `github.com/lestrrat-go/jwx/v4`

### 선정 이유

`jwx`는 JWT 서명뿐 아니라 JWE 암호화와 복호화까지 구현하는 라이브러리다. 암호화 라이브러리는 외부에서 전달된 데이터의 길이와 구조를 처리하는 과정에서 작은 실수도 서비스 거부나 인증 우회 같은 문제로 이어질 수 있다.

또한 저장소에는 과거 JWE 압축 데이터 및 악성 파라미터로 인한 DoS 취약점이 공개된 적이 있었다. 따라서 다음과 같은 영역을 우선적으로 살펴볼 가치가 있다고 판단했다.

- 암호문과 헤더의 길이 제한
- 인증 전 메모리 할당
- 압축 해제와 중간 버퍼 크기
- 잘못된 JWE 입력에 대한 오류 처리
- 문서에 적힌 보안 옵션이 모든 코드 경로에서 적용되는지 여부

## 3. 분석 방법

### 정적 분석

먼저 `WithCBCBufferSize` 옵션이 어디에서 설정되고 실제로 어느 함수에서 사용되는지 추적했다. 옵션 이름과 `maxBufSize`, `ensureSize`, `pad`, `Open` 등을 기준으로 코드를 검색한 뒤 다음 호출 흐름을 확인했다.

```text
jwe.Decrypt
  → AesContentCipher.Decrypt
    → ciphertext와 authentication tag 결합
      → AES-CBC-HMAC의 Hmac.Open
        → ciphertext 크기의 복호화 버퍼 할당
          → CBC 복호화와 패딩 검사
            → authentication tag 비교
```

`WithCBCBufferSize`는 AES-CBC 암호화 과정의 `pad`와 `ensureSize`에서는 확인되고 있었지만 복호화 과정에서 공격자 입력으로 결정되는 버퍼를 만들기 전에는 검사되지 않았다.

### 동적 분석

취약점을 확인하기 위해 실제 서버나 사용자 데이터가 아닌 합성 JWE와 더미 키만 사용하는 로컬 PoC를 작성했다.

PoC의 동작은 다음과 같다.

1. A128CBC-HS256 방식의 정상 JWE를 로컬에서 생성한다.
2. JWE의 ciphertext 부분을 큰 합성 데이터로 교체한다.
3. 인증 태그는 실패하도록 잘못된 값으로 교체한다.
4. `WithCBCBufferSize(1 << 20)`으로 제한을 1 MiB로 설정한다.
5. `jwe.Decrypt`를 한 번 호출한다.
6. Go의 `runtime.MemStats.TotalAlloc` 차이를 측정한다.

### LLM 활용

LLM은 다음 작업의 보조 도구로 사용했다.

- JWE 복호화 호출 흐름을 빠르게 정리
- 크기 제한이 누락될 수 있는 코드 경로 후보 생성
- 재현 코드의 측정 항목과 예외 조건 검토
- 보고서 초안의 구조와 누락 항목 확인

LLM이 제안한 내용은 그대로 취약점으로 판단하지 않았다. 실제 소스 코드, 메모리 측정 결과, 취약 버전과 수정 버전의 diff를 기준으로 최종 판단했다.

### 퍼징을 주 분석 방법으로 사용하지 않은 이유

이 문제는 특정 바이트 조합에서 충돌하는 유형보다 입력 크기에 따라 자원 사용량이 증가하는 문제였다. 따라서 무작위 입력을 반복하는 퍼징보다 ciphertext 크기를 단계적으로 증가시키고 메모리 할당량을 측정하는 방식이 더 직접적이었다.

추가 분석을 한다면 ciphertext 크기, CBC 블록 정렬, tag 길이, IV 길이를 조합한 fuzz test를 만들어 비정상적인 할당과 panic을 함께 확인할 수 있다.

## 4. 취약점 분석

### 취약점 유형

공격자 입력에 의한 제한 없는 메모리 할당으로, CWE-770에 해당한다.

### 원인 1: 인증 전 ciphertext 복사

`AesContentCipher.Decrypt`는 ciphertext와 authentication tag를 하나의 배열로 합치기 위해 입력 길이에 비례한 새 버퍼를 생성했다.

이를 단순화하면 다음과 같다.

```text
combined 크기 = ciphertext 길이 + tag 길이
combined에 ciphertext와 tag 복사
Hmac.Open(combined) 호출
```

이 시점에는 authentication tag가 아직 검증되지 않았다. 따라서 공격자가 만든 잘못된 ciphertext도 먼저 메모리 복사를 발생시킨다.

### 원인 2: Hmac.Open 내부의 추가 할당

AES-CBC-HMAC 구현의 `Hmac.Open`은 ciphertext에서 tag 위치를 계산한 뒤, 전체 ciphertext를 복호화할 수 있는 버퍼를 추가로 가져왔다.

이후 CBC 복호화와 패딩 검사를 수행하고 마지막에 계산한 tag와 전달받은 tag를 비교했다. 즉 인증에 실패할 입력도 다음 작업을 먼저 수행했다.

- ciphertext와 tag 결합 버퍼 생성
- ciphertext 크기의 복호화 버퍼 확보
- 전체 CBC 복호화
- 패딩 검사
- 마지막 단계에서 tag 불일치 반환

### 원인 3: 옵션의 실제 적용 범위와 문서의 불일치

`WithCBCBufferSize`는 AES-CBC 처리에 사용되는 중간 버퍼의 최대 크기를 설정하는 옵션으로 설명되어 있었다. 그러나 취약 버전에서는 암호화 경로에는 제한이 적용됐지만 복호화 경로의 주요 할당에는 적용되지 않았다.

사용자가 1 MiB 제한을 설정해도 공격자가 32 MiB ciphertext를 전달하면 그보다 훨씬 큰 누적 할당이 발생했다. 따라서 옵션을 설정한 애플리케이션도 복호화 입력에 대한 보호를 받지 못했다.

## 5. 재현 및 PoC

PoC는 외부 서비스에 요청을 보내지 않고 합성 데이터와 더미 키만 사용한다.

### 테스트 대상

```text
github.com/lestrrat-go/jwx/v4 v4.6.0
WithCBCBufferSize = 1 MiB
Content Encryption = A128CBC-HS256
```

### 실행 방법

```powershell
$env:GOEXPERIMENT = "jsonv2"
go mod download
go run .
```

32 MiB ciphertext를 사용할 때는 다음과 같이 실행한다.

```powershell
$env:POC_SIZE = "33554432"
go run .
```

메모리 제한이 있는 격리 환경에서 실행하는 것이 안전하다. 테스트는 실제 서비스나 제3자 시스템이 아닌 로컬 환경에서만 수행했다.

### 확인된 결과

| 입력 ciphertext | 설정한 CBC 제한 | 추가 할당량 | 결과 |
|---:|---:|---:|---|
| 4 MiB | 1 MiB | 약 12.6 MiB | 인증 실패 |
| 32 MiB | 1 MiB | 약 100.7 MiB | 인증 실패 |

핵심은 복호화 성공 여부가 아니다. 공격자가 만든 입력이 인증에 실패했는데도 설정한 제한보다 큰 메모리를 먼저 할당했다는 점이다.

## 6. 영향

이 문제는 다음 조건을 만족하는 애플리케이션에 영향을 준다.

- 외부 사용자가 전달한 JWE를 `jwe.Decrypt`에 입력한다.
- AES-CBC-HMAC 계열 content encryption을 허용한다.
- HTTP body 크기 제한이나 별도의 admission control이 없다.
- 같은 입력을 반복해서 전송할 수 있다.

이 조건에서는 반복된 잘못된 JWE가 프로세스나 컨테이너의 메모리 압력을 높이고 서비스 가용성을 떨어뜨릴 수 있다.

반대로 로컬에서 생성한 신뢰할 수 있는 JWE만 복호화하거나, 애플리케이션 계층에서 요청 크기를 충분히 제한하는 경우에는 원격 공격 조건이 성립하지 않는다. 라이브러리 자체가 네트워크 서버를 제공하는 것도 아니므로 실제 원격 영향은 사용하는 애플리케이션의 구성에 따라 달라진다.

이러한 조건을 반영해 GitHub advisory의 공식 등급은 **Low 3.7**로 결정됐다.

## 7. 수정 내용 분석

수정은 v4의 [b7c013e 커밋](https://github.com/lestrrat-go/jwx/commit/b7c013e7ed1601617c891e64ac3793ef3689ceb2)과 v3의 [64ec430 커밋](https://github.com/lestrrat-go/jwx/commit/64ec430129ebb4ca52f58124608c8450406a843d)에서 확인할 수 있다.

패치는 두 단계에서 크기를 검사한다.

1. `AesContentCipher.Decrypt`가 ciphertext와 tag를 결합하기 전에 합계가 설정된 제한을 넘는지 확인한다.
2. `Hmac.Open`도 내부 복호화 버퍼를 할당하기 전에 ciphertext 길이를 다시 확인한다.

```text
if CBC 입력 크기 > 설정된 최대 버퍼 크기:
    복사와 복호화 전에 오류 반환
```

외부 호출 경로와 내부 AES-CBC 구현 양쪽에서 검사하기 때문에 다른 호출 경로가 생겨도 내부 버퍼 할당이 다시 보호된다.

회귀 테스트에는 다음 내용이 추가됐다.

- 제한보다 큰 CBC ciphertext 거부
- 제한 안의 CBC ciphertext 정상 복호화
- CBC 전용 제한이 AES-GCM에는 영향을 주지 않는지 확인
- 내부 `Hmac.Open`이 제한 초과 입력에 동일한 불투명 오류를 반환하는지 확인

## 8. 영향받는 버전과 대응 방법

| 모듈 | 영향받는 버전 | 수정 버전 |
|---|---|---|
| `github.com/lestrrat-go/jwx/v3` | `<= v3.4.0` | `>= v3.5.0` |
| `github.com/lestrrat-go/jwx/v4` | `<= v4.6.0` | `>= v4.7.0` |

라이브러리를 수정 버전 이상으로 업데이트하는 것이 가장 우선적인 대응 방법이다.

애플리케이션에서도 다음과 같은 방어를 함께 적용하는 것이 좋다.

- HTTP 요청 본문 크기 제한
- JWE 전체 길이와 각 segment 길이 사전 검사
- 요청 횟수 제한과 동시 처리량 제한
- 컨테이너 메모리 제한 및 모니터링
- 사용하지 않는 JWE 알고리즘 비활성화

## 9. 제보 과정

취약점은 저장소의 보안 정책에 따라 GitHub Private Security Advisory를 통해 제보했다.

제보에는 다음 내용을 포함했다.

- 취약한 소스 코드 위치와 호출 흐름
- `WithCBCBufferSize` 제한이 복호화에서 우회되는 원인
- 외부 서비스에 접근하지 않는 로컬 합성 PoC
- 4 MiB와 32 MiB 입력의 메모리 측정 결과
- Docker 메모리 제한 및 네트워크 차단 재현 방법
- 실제 영향이 발생하기 위한 조건과 완화 요소

유지관리자는 v3와 v4에 각각 수정 커밋과 회귀 테스트를 추가했다. Advisory는 2026년 11월 27일 공개됐으며 `Dangel165`이 Reporter로 등록됐다. 현재 별도의 CVE ID는 부여되지 않았다.

## 10. 느낀 점

처음에는 버퍼 크기 제한 옵션이 존재하므로 큰 입력이 자동으로 거부될 것이라고 생각하기 쉽다. 하지만 옵션이 실제로 모든 할당 경로에서 적용되는지 확인하지 않으면 문서와 구현 사이에 차이가 생길 수 있다.

이번 분석을 통해 암호화 코드에서는 **인증에 실패하는 입력도 인증 전에 어느 정도의 작업과 할당을 발생시키는지** 확인해야 한다는 점을 배웠다. 정상 입력의 암호화와 복호화만 테스트해서는 자원 고갈 문제를 발견하기 어렵다.

LLM은 넓은 코드베이스에서 관련 함수와 검토 지점을 찾는 데 도움이 됐지만, 취약점의 증거는 소스 코드와 반복 가능한 측정 결과여야 한다. 특히 DoS 문제는 단순히 큰 입력을 받는다는 사실보다 설정된 제한이 우회되고 입력 대비 할당량이 실제로 증가한다는 것을 수치로 보여 주는 것이 중요했다.

## 참고 자료

- [GitHub Security Advisory GHSA-fwxx-3x64-3p3m](https://github.com/lestrrat-go/jwx/security/advisories/GHSA-fwxx-3x64-3p3m)
- [lestrrat-go/jwx 저장소](https://github.com/lestrrat-go/jwx)
- [v4 수정 커밋 b7c013e](https://github.com/lestrrat-go/jwx/commit/b7c013e7ed1601617c891e64ac3793ef3689ceb2)
- [v3 수정 커밋 64ec430](https://github.com/lestrrat-go/jwx/commit/64ec430129ebb4ca52f58124608c8450406a843d)
- [CWE-770](https://cwe.mitre.org/data/definitions/770.html)
