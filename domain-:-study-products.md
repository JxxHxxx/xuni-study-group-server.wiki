# Study Product Domain
Study Product 도메인은 스터디 상품과 관련된 기능을 책임지고 있습니다. 

# Tables
Study Product 도메인은 2개의 테이블을 가집니다.
- Study Product 
- Content

![image](https://github.com/JxxHxxx/xuni-api-server/assets/87173870/8ae588ed-ef02-4926-a85d-a8c1b3300d70)


애플리케이션 레벨에서 Content는 Study Product 엔티티의 값 타입입니다. 따라서 Content의 생명주기는 Study Product에 종속됩니다.

# 명령과 규칙
1. Study Product 및 Content 생성은 Admin 권한을 가지고 있어야 가능합니다.
2. 다건 조회는 기본 10건 단위로 조회가 가능합니다.