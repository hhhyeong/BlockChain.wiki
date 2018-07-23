<Keyword>
암호화폐(Cryptocurrency)
블록체인
분산형 원장기술(Distributed Ledger Technology)

<장점>
- 모든 시스템에서 "신용"을 확보하기 위한 비용이 획기적으로 줄어들 수 있음.

<특징>
- Complete
- Verifiable
   * 전자서명 => 증명가능 기능(위조 불가)
   * Public Key : 공개키, 계좌주소와 같은 역할.
   * Private Key : 비밀키, 서명의 용도.
- Irreversible : Hash함수 => 비가역적 기능. 변조 불가.
   * X != Y 이면 H(X) != H(Y)
   * 지문과 같은 성격
- Consensus
   * 블록체인 네트워크 : Peer to Peer Network.

<합의 알고리즘(Consensus Algorithm)>
   * 완성된 블록의 정당성에 대한 합의 도출 알고리즘.
   * Public 블록체인 : 가상 화폐등으로 인센티브 제공
   * 인센티브의 예 : 비트코인 마이닝(채굴), 거래요금
   * Private 블록체인 : 인센티브 불필요
1. 합의 알고리즘과 블록체인 분기(fork) 문제
   - 익명성에 기인한 Sybil Attack
   - 비잔틴 장군 문제(Byzantine Fault Problem) : PBFT 알고리즘
   - 51% 문제 : Proof of Work 확률적 방법
   - Proof of Stake, Proof of Research, Practical Byzantine Fault Tolerance ...
 

<비트코인 생태계 구축>
1. 블록체인과 핀테크
  - 스타트업에서 월급으로 현금과 가상화폐가 동시에 이용되고 있음.
2. 블록체인의 형태
  - Public BlockChains (누구나 맘만먹으면 참여할 수 있는 블록체인)
    암호화폐를 채굴할 수 있는 보상을 줌.
  - 구글이나 아마존에서 서버를 이용해 웹서비스와 블록체인을 결합하는 서비스 형태를 진행중..?
  구글의 서버를 이용해서 블록체인
  -Enterprise Blockchains (소수의 목적을 가지고 만들어진 블록체인)
ripple : 외환거래?
커피한잔살순있지만 네트워크에 참여할순 없음.
coindesk : state of Blockchain을 pdf 혹은 웹사이트로 발급해줌. technical한 관점보다 general한 관점에서 접근하기 좋은 사이트.


Public                VS.             Private
느림                                    빠름
bitpay,
coinbase,
augur, cirst lood, golem...             Chain, IBM, Digital asset : 비지니스에 특화된 블록체인을 만드는 회사들

<coin>
coin : 각각의 기관에서 발행하는 돈.
token : 네트워크 상에서 거래하기위해 만드는 토큰.

<ICO>
ICO는 아무런 규제를 받고있지 않음.
ICO 토큰을 공짜로 나눠주고 가치를 올리고, 그런식으로 한대.
Initial Coin Offering.
 - 블록체인 기반 프로젝트의 투자금 모집 방법 (요즘엔 블록체인 없어도 된댕.)
(내가 비지니스를 하겠다 생각하면 white paper을 적음. 구성원, 목표, 가치를 적음. 
이를 보고 비트코인으로 사람들이 투자함.
코인을 만들어. solidity를 이용해서. 백스왓을 띄운 후에 비트코인을 할거다! 이래서 토큰을 팔면 이제 그 돈으로 funding을 하는거래.)
 - Pot coin. 마리화나?
 - ICO의 투자금은 주로 비트코인.

<코인을 주식? 금? 채권?>
- 주식 -> 증권거래법 따르게됨.
- 금 -> 상품법률 따름.
... 이러지도 못하고 저러지도 못하고 있음.
=> 하긴하는데 사기가 많이일어낙있음.
=> 팔아놓고 도망가고 이런사람이 많대.
=> 현재 문제는 규제를 해야한다.! 미국, 일본에서 먼저 규제를 만들것 같음. 우리나라는 따라갈듯 싶음.
=> 분위기는 ICO 펀딩으로 완전히 넘어가서 지금까지 이슈가 되고있는 상황임.

토큰을 만드는건 되게 쉬움. 우리도 할거임. 처음에 발행량을 정해둠으로서 시장에서 가치가 발생하는것. 
토큰을 만들어서 나눠주기도하고, 판매하기도 하고~
 ex) 비트코인도 정량이 있기때문에 2040년쯤엔 채굴이 끝남. 2천몇만 비트코인까지 정량을 정해놓음.

Currency가 주된 기능인 화폐는 만들기 어려움. 집단이 있어야함. Etherium같은. 확장성이 있어야함.
비지니스 특화코인은 아무나 만들수있음.

