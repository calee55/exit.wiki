# * 개발 목표
1. 회원 가입 기능
> OAuth 인증
2. 웹소켓을 이용한 채팅 기능

# * 서비스 구성 방법
1. Docker를 사용해서 서비스 구성
> Nginx <br/>
> MySQL <br/>
> Spring boot JSP (Front-End) <br/> 
2. Nginx를 통해 Reverse Proxy 구조 구성
> HTTPS 인증서 발급하여 적용

# * 진행사항
1. JPA 테이블 자동생성 확인
> 개발환경에서만 사용되어야 함.
2. docker에 spring project + mysql 연결 확인
> todo - password 암호화 해야함
3. Oauth 진행
> Naver / Google Oauth 설정 생성 <br/> 
> 22.11.17 (완료) todo - Oauth 실제 개발 전, Oauth 동작 및 개발 구조 파악 <br/>
> todo - jwt 토큰 발급 개발 구조 파악 및 jwt 테스트 코드 작성