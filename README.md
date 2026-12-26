<p align="right">
  <b>한국어</b> · <a href="./README.en.md">English</a>
</p>

<p align="center">
  <a href="https://jungunpark.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
      <img src="./assets/header-light.svg" width="100%" alt="Jungun Park — Financial IT, Blockchain &amp; Stablecoin" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://jungunpark.com">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/%EC%A0%95%EC%96%B8-%EB%B0%95-975ab1323/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:parkjungun1102@naver.com">Email</a>
</p>

## About

- 순천향대학교 컴퓨터소프트웨어공학과 3학년(**경제금융학과 복수전공**), 핀테크랩(Fintech Lab) 학부연구생입니다.
- 2026년 12월부터 **SeSAC 영등포 AI 핀테크 서비스 기획자 양성과정 3기**에서 서비스 기획과 데이터 분석을 배우고 있습니다(2027.03까지, 420시간).
- **한국디지털산업학회(KSDI) 2026 추계학술대회**에서 스테이블코인 발행사 동결 절차 논문(1저자)으로 **우수 논문상**, 금융회사 직원 확인 ZK 서비스(*Verify the Caller*)로 대학(원)생 아이디어 공모전 **최우수상**을 받았습니다.
- 모든 실습 저장소는 `규칙 추출 → 초기 구현 → 반례 공격(test_Exploit_) → 수정 및 한계 기록(test_Limit_)`의 4단계로 정리합니다.

## Stack

| 영역 | 기술 스택 |
| :--- | :--- |
| **Backend & Ledger** | `Java` `Spring Boot` `PostgreSQL` `Redis` `Kafka` `Docker` |
| **Blockchain & ZK** | `Solidity` `Foundry` `OpenZeppelin` `EIP-712` `Circom` `snarkjs` `Slither` |
| **Appchain & Web3** | `Go` `Cosmos SDK` `web3j` `ethers.js` `Node.js` `Python` `Hyperledger Indy` |

## Projects

> 2026.12.27 실행 기준 핵심 실습 저장소 11개 테스트 **총 361개 통과 (Foundry 257 + JUnit 104)**. 나머지 공개 저장소는 앱체인 실험(`kres`), 시연, 프로필·웹사이트 용도입니다.

### 직접 주제를 정한 실습

| 프로젝트 | 내용 | 사용 기술 |
| :--- | :--- | :--- |
| [**KRW Stablecoin Lab (KRWS)**](https://github.com/Andrewpark-hub/krw-stablecoin-lab)<br/><img src="https://img.shields.io/badge/tests-219%20passed-146C2E?style=flat-square" alt="219 passed" /> | 원화 스테이블코인을 발행사 입장에서 한 단계씩 만들어 가는 레포입니다. 1단계 `burn(from)` 임의 소각을 보유자 `redeem`으로 교체, 2단계 감사인 준비금 분리, 3단계 `_update` 양방향 KYC, 4단계 동결 후 7일 유예 소각, 5단계 상수 일일 한도·긴급정지, 6단계 2-of-3 멀티시그 중복 승인 차단까지 검증했습니다(Foundry 테스트 76개). 7단계에서는 준비금과 발행량을 보여 주는 웹 화면을 만들어 Sepolia 에 배포했습니다. 8단계는 기관마다 서버(Spring Boot)를 따로 두고 지급준비 검증과 여러 기관의 발행 승인까지 만들었습니다. 발행은 은행과 발행사가 둘 다 승인해야 됩니다(기관용 컨트랙트 Foundry 테스트 76개와 서버 JUnit 테스트 67개가 늘어서 모두 219개). | `Solidity`, `Foundry`, `OpenZeppelin`, `Spring Boot` |
| [**Stock Order & Settlement Lab**](https://github.com/Andrewpark-hub/stock-order-settlement-lab)<br/><img src="https://img.shields.io/badge/tests-27%20passed-146C2E?style=flat-square" alt="27 passed" /> | 블록체인 없이 증권사 주문 시스템을 Spring Boot로 구현했습니다. 주문 접수, 호가창 매칭(가격·시간 우선), 정정/취소, T+2 결제, Redis 현재가·중복 주문 차단, Outbox 패턴 기반 Kafka 체결 통보 및 장애 재전송을 넣었습니다. 종목 잠금 때문에 계좌 잠금 누락이 가려진 테스트 함정을 찾아 종목을 나눠 재검증했습니다(JUnit 25개, Testcontainers). | `Java`, `Spring Boot`, `PostgreSQL`, `Redis`, `Kafka`, `Docker` |
| [**KRES**](https://github.com/Andrewpark-hub/kres)<br/><img src="https://img.shields.io/badge/stage-1%20of%205-0B57D0?style=flat-square" alt="stage 1 of 5" /> | KRWS를 올릴 전용 앱체인을 Cosmos SDK로 직접 만들고 있습니다. Ignite로 뼈대를 만들고 `kres1` 주소 로컬 노드를 구동한 1단계까지 완료했으며, 2단계에서 스테이블코인 발행사 등록 모듈을 넣을 예정입니다. | `Go`, `Cosmos SDK`, `Ignite CLI` |
| [**Tokenized Stock Backoffice Lab**](https://github.com/Andrewpark-hub/tokenized-stock-backoffice-lab)<br/><img src="https://img.shields.io/badge/tests-10%20passed-146C2E?style=flat-square" alt="10 passed" /> | 기준일 배당 컨트랙트를 발행사가 실제로 쓰기 위한 Spring Boot 백오피스 서버입니다. 투자자 명부는 DB, 잔고는 체인(Anvil)에 두고 마지막 블록 커서(`EventSyncCursor`)를 저장해 새 `Transfer` 이벤트만 이어 읽어 명부 밖 지갑을 탐지하며, 전송 전 `eth_call`로 revert 이유를 API 응답에 싣습니다(JUnit 10개). | `Java`, `Spring Boot`, `web3j`, `Solidity`, `Foundry` |
| [**Stablecoin Freeze ZK Lab**](https://github.com/Andrewpark-hub/stablecoin-freeze-zk-lab)<br/><img src="https://img.shields.io/badge/tests-15%20passed-146C2E?style=flat-square" alt="15 passed" /> | KSDI 2026 우수논문상 연계 구현입니다. 동결 제안 선행 노출은 커밋-리빌로, 사유 비공개는 승인된 사유 목록의 Groth16 머클 증명으로 해결했습니다. 증명에 대상 주소를 묶지 않으면 타인에게 복사·재사용되는 공격까지 테스트했습니다(테스트 15개). | `Solidity`, `Foundry`, `Circom`, `snarkjs` |
| [**K-Gold Trade Escrow Lab**](https://github.com/Andrewpark-hub/kgold-trade-escrow-lab)<br/><img src="https://img.shields.io/badge/tests-20%20passed-146C2E?style=flat-square" alt="20 passed" /> | 수입사 결재선 2-of-3 서명 무역 에스크로입니다. 서명 후 서류 교체, 기한 방치 환불 악용, 잠금 시세 고정에 따른 수출사 손실 세 곳을 고치고 테스트로 남겼습니다(테스트 20개). | `Solidity`, `Foundry`, `EIP-712` |
| [**K-Gold Reserve Breaker Lab**](https://github.com/Andrewpark-hub/kgold-reserve-breaker-lab)<br/><img src="https://img.shields.io/badge/tests-25%20passed-146C2E?style=flat-square" alt="25 passed" /> | 금 담보 정산 시스템(K-Gold)의 중량(mg) 기준 발행 한도, 3-of-5 보유고 증명 오라클, 자동 회로차단기를 구현했습니다. 처음 설계가 깨지는 네 군데를 테스트로 남겼습니다(불변식 퍼즈 16,384회 포함 25개). | `Solidity`, `Foundry`, `EIP-712` |
| [**SEC TSV Tokenized Stock Lab**](https://github.com/Andrewpark-hub/sec-tsv-tokenized-stock-lab)<br/><img src="https://img.shields.io/badge/tests-13%20passed-146C2E?style=flat-square" alt="13 passed" /> | 미국 SEC 토큰화 주식 '혁신 면제' 보도 조건 4개(거래량 한도, 거래정지 연계, 발행사 거부권, 배당권)를 컨트랙트로 옮기고 문장을 그대로 구현할 때 어긋나는 지점을 확인했습니다(테스트 13개). | `Solidity`, `Foundry` |

### 블록체인 밋업데이 실습 (KISA 2026 · 20~22회차, 30회차)

| 프로젝트 | 내용 | 사용 기술 |
| :--- | :--- | :--- |
| [**K-Gold Bar Receipt NFT**](https://github.com/Andrewpark-hub/kgold-bar-receipt-nft)<br/><img src="https://img.shields.io/badge/tests-22%20passed-146C2E?style=flat-square" alt="22 passed" /> | 30회차 NFT 과정 확장. 금괴 보관증(1금괴 = 1NFT)에서 중복 발행·발행 시점 KYC·인출 후 거래 세 곳을 고치고, `_totalMinted++` 위치 이동 시 콜백 재진입으로 3개 제한이 뚫리는 것도 검증했습니다(테스트 22개). 온체인 메타데이터, Sepolia 배포. | `Solidity`, `Foundry`, `OpenZeppelin`, `React`, `wagmi` |
| [**Smart Contract Audit Lab**](https://github.com/Andrewpark-hub/smart-contract-audit-lab)<br/><img src="https://img.shields.io/badge/tests-10%20passed-146C2E?style=flat-square" alt="10 passed" /> | 22회차 보안 과정. 취약점 5종(접근제어 누락, delegatecall 초기화, tx.origin 피싱, 재진입, cross-function 재진입)을 공격·수정 코드 쌍으로 재현하고 Slither 탐지 결과를 비교했습니다(테스트 10개). | `Solidity`, `Foundry`, `Slither` |
| [**Multichain Wallet Lab**](https://github.com/Andrewpark-hub/multichain-wallet-lab) | 21회차 Wallet 과정. 라이브러리 없이 니모닉·EVM 주소를 직접 도출하고, EIP-1559/712를 단계별 조립(기본 dry-run)했습니다. 무제한 approve 회수 스크립트 및 Sui·Solana 주소 파생·조회를 추가했습니다. | `Node.js`, `ethers.js`, `@mysten/sui`, `@solana/web3.js` |
| [**Indy DID Credential Demo**](https://github.com/Andrewpark-hub/indy-did-credential-demo) | 20회차 DID 과정. Docker 로컬 Indy 네트워크(von-network)에서 DID 등록, VC 발급, AnonCreds 기반 선택 공개 VP 검증 흐름을 실습했습니다. | `Python`, `Hyperledger Indy`, `Docker` |

<br/>

<p align="center">
  <a href="https://jungunpark.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
      <img src="./assets/footer-light.svg" width="100%" alt="jungunpark.com" />
    </picture>
  </a>
</p>
