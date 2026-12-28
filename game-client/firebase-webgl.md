# Happy Planet — Firebase와 WebGL 연동

- 프로젝트: Happy Planet
- 기술: Unity, C#, Firebase, WebGL, JavaScript, jslib
- 유형: 기술 문제 해결, 설계, 플랫폼 대응
- 역할: 데이터베이스 연동과 WebGL 대응

## 문제 상황

- 소셜 행성 가꾸기 게임에서 Firebase로 행성 정보와 재화를 동기화함.
- WebGL 빌드 지원이 필요함.
- 에디터에서는 정상이던 기능이 WebGL 빌드에서 오류 발생

## 원인

- 로그와 문서 확인 결과 Firebase Unity SDK의 WebGL 공식 지원 부재가 원인

## 해결

- Firebase JavaScript SDK와 Unity jslib 연동 방식 조사
- 데이터베이스 접근부를 인터페이스로 분리
- 빌드 대상에 따라 Unity SDK 또는 JavaScript SDK 구현체 주입

## 검증 결과

- 저장/조회/동기화 동작을 구현체별로 검증
- WebGL 환경에서 데이터 동기화 구현
- 게스트 이용자용 로컬 저장 기능도 기존 게임 로직을 거의 수정하지 않고 구현체 추가만으로 하루 만에 반영

## 배운 점

환경 제약의 원인을 확인하고 교체 가능한 경계를 설계하면 장애 해결과 확장성을 함께 확보할 수 있음.
