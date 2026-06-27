# DPP Remix 실습 컨트랙트

이 저장소는 DPP(Decentralized Privacy Platform) 강의와 실습에서 사용할 수 있는 공개용 Solidity 컨트랙트 모음입니다.

목표는 상용 스마트컨트랙트를 만드는 것이 아니라, 블록체인 위에 어떤 데이터가 남는지 직접 확인하고, 개인정보 원본을 공개하지 않는 검증 구조를 이해하는 것입니다.

핵심 문장은 다음과 같습니다.

```text
원본 개인정보는 오프체인에 두고,
온체인에는 검증 가능한 증거만 남긴다.
```

## 파일 구성

```text
contracts/
  01_BadPrivacyStorage.sol
  02_CommitmentClaimVerifier.sol
  03_IssuerNullifierClassDemo.sol
  04_ZKVerifierSlot.sol
```

## 실습 순서

### 1. BadPrivacyStorage

파일: `contracts/01_BadPrivacyStorage.sol`

개인정보를 직접 온체인에 저장하는 나쁜 예제입니다. `private` 키워드가 개인정보보호를 의미하지 않는다는 점을 storage, calldata, event log 관점에서 확인합니다.

확인할 내용:

- `private mapping`이어도 온체인 데이터가 비공개가 되는 것은 아님
- event log는 공개 색인 데이터로 남음
- 이메일, 생년월일, KYC 여부 같은 값은 주소와 결합되면 장기 추적 단서가 될 수 있음

### 2. CommitmentClaimVerifier

파일: `contracts/02_CommitmentClaimVerifier.sol`

원본 claim을 직접 저장하지 않고 commitment만 등록하는 예제입니다. 나중에 claim 값과 salt를 공개했을 때, 등록된 commitment와 일치하는지 검증합니다.

확인할 내용:

- 온체인에는 원본 claim 대신 commitment만 저장됨
- salt를 바꾸면 commitment 검증이 실패함
- commitment는 일치성 검증 도구이며, 원본 없는 조건 증명 자체는 아님

### 3. IssuerNullifierClassDemo

파일: `contracts/03_IssuerNullifierClassDemo.sol`

issuer 승인, holder binding, expiration, nullifier, context를 함께 보는 예제입니다. 실제 서비스의 issuer signature 검증을 단순화해 `approveDigest`로 시뮬레이션합니다.

확인할 내용:

- digest에 contract address, chainId, holder, expiration, nullifier, context를 묶는 이유
- 다른 계정이나 다른 context에서 재사용하면 검증이 실패하는 이유
- nullifier가 같은 증명 또는 action의 중복 사용을 막는 방식

### 4. ZKVerifierSlot

파일: `contracts/04_ZKVerifierSlot.sol`

ZK proof 생성이 아니라, verifier가 서비스 로직 어디에 들어가는지 보여주는 예제입니다. `MockZKVerifier`는 실제 ZK 검증을 하지 않습니다.

확인할 내용:

- proof 검증 결과를 서비스 로직에 연결하는 위치
- proof가 유효해도 nullifier 재사용 방지가 필요함
- ZK 시스템에서도 public signal 설계가 개인정보보호에 중요함

## Remix 실행 방법

1. `https://remix.ethereum.org`에 접속합니다.
2. 새 workspace를 만듭니다.
3. `contracts/` 폴더 아래의 네 개 `.sol` 파일을 Remix에 같은 이름으로 생성합니다.
4. 각 파일의 내용을 복사해 붙여넣습니다.
5. Solidity compiler는 `0.8.24` 또는 호환되는 `0.8.x`를 선택합니다.
6. `Deploy & Run Transactions`에서 Environment를 `Remix VM`으로 선택합니다.
7. 계정은 아래처럼 사용하면 됩니다.

```text
첫 번째 계정 = Holder
두 번째 계정 = Issuer
세 번째 계정 = 다른 사용자 또는 공격자 역할
```

## 안전 규칙

- 실제 이름, 이메일, 전화번호, 생년월일, 신분증 정보, 실제 지갑 주소를 입력하지 마세요.
- 메인넷을 사용하지 마세요.
- 실제 자산이 있는 계정을 사용하지 마세요.
- 이 코드는 교육과 실습 목적의 예제입니다.
- 상용 배포 전에는 보안 감사, 개인정보보호 검토, 법률 검토가 필요합니다.

## 테스트 입력값

### Lab 1

`BadPrivacyStorage.saveProfile`

```text
"Alice","alice@example.test",20000101,true
```

### Lab 2

`CommitmentClaimVerifier.hashText`로 아래 값을 만듭니다.

```text
claimType       = hashText("ageOver19")
claimValueTrue  = hashText("true")
claimValueFalse = hashText("false")
salt            = hashText("class-salt-team-1")
wrongSalt       = hashText("class-salt-team-2")
```

### Lab 3

`IssuerNullifierClassDemo.hashText`로 아래 값을 만듭니다.

```text
claimType    = hashText("ageOver19")
claimValue   = hashText("true")
holderSecret = hashText("holder-1-secret")
context      = hashText("age-check-service-2026-06")
otherContext = hashText("dao-vote-proposal-7")
expiration   = 4102444800
```

만료 실패를 확인하려면 `expiration = 1`을 사용합니다.

### Lab 4

`ZKSlotExample.submitProof`

성공 입력:

```text
proof: 0x1234
publicSignals: [1]
nullifierHash: 0x1111111111111111111111111111111111111111111111111111111111111111
```

실패 입력:

```text
같은 nullifierHash를 다시 사용
proof: 0x
```

## 핵심 정리

- Solidity `private`은 접근 제한자이지 개인정보보호 장치가 아닙니다.
- 후보군이 좁은 개인정보는 hash만으로 익명화됐다고 보기 어렵습니다.
- commitment는 나중에 공개한 값이 원래 등록한 값과 일치하는지 확인하는 도구입니다.
- nullifier는 같은 증명이나 action의 중복 사용을 막는 데 필요합니다.
- ZK proof를 쓰더라도 public signal과 event log에 무엇이 남는지 검토해야 합니다.
