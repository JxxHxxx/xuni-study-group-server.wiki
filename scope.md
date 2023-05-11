# 1차 스코프
* 회원, 그룹, 스터디 상품 모듈 기능 정의 및 구현한다.
* 각 모듈에 존재하는 domain, application, presentation 계층의 public 메서드는 테스트 해야한다.
* API는 Rest Docs로 명세한다.

# 2차 스코프
* 복잡한 Query 기능 API를 JPQL에서 Querydsl로 리펙토링한다. 
* Jenkins로 CI/CD 환경을 구축한다.
* 톰캣 WAS에서 작동하는 스케줄링을 aws lambda에서 작동하도록 변경한다.
* Auto Scaling 환경을 구축한다. (비용이 발생할 수 있으니 테스트만 해본다.)
* 모니터링 환경을 구축한다. (비용 절감을 위해 API 서버 내부에서 띄운다.) 
* Oauth2 방식 로그인 구축한다.

# 2.5 스코프
* 멀티 프로젝트 방식에서 단일 프로젝트 멀티 모듈로 변경한다.
