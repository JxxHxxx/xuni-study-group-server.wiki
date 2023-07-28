### 개발 방법
1. 기본적으로 DDD로 진행한다. <br>
DDD를 적용하는 이유 중 하나는 도메인 간 결합성을 낮추기 위함이다.(아주 먼 미래 서비스가 확장된다면 도메인 별로 모듈을 분리할 계획이다.) <br>
이를 위해 두 가지 규칙을 따른다.

```
(1) 타 도메인 간 직접 참조를 지양한다. 식별자를 통해 간접 참조한다.
ex) @ManyToOne 을 통해 타 도메인과 직접적으로 연관을 맺지 않는다.

(2) 타 도메인간 강한 결합은 이벤트를 통해 느슨하게 만든다.
``` 

2. step.1 요구 사항 분석(스펙 정의) - step 2.구현 <-> 단위 테스트 및 SQL 실행 계획 확인 - step3. API 명세 순으로 개발한다.
```
(1) 요구 사항을 분석한다.

(2) 구현은 domain - application - presentation 순으로 개발한다.
- 각 레이어의 개발을 마친 뒤에는 단위 테스트를 진행한다.
- presentation 계층 개발을 마치면 SQL 실행 계획을 확인하여 의도한대로 Query가 호출되는지 확인한다.
- 예상 밖에 성능이 발생하면 요구 사랑 분석으로 다시 돌아간다.
(3) presentation 계층의 개발 및 테스트 및 SQL 실행 계획 확인을 완료되면 Rest Docs를 통해 API를 명세한다.
```
##

### 브랜치 관리 전략
![image](https://github.com/JxxHxxx/xuni/assets/87173870/27d541dc-6a52-4f74-920f-a6fcd8053016)

```
1. feat, fix 브랜치 : 기능 개발, 수정 작업을 한다. 작업이 완료된 브랜치는 Dev에 merge한다.
2. dev 브랜치 : 일주일 단위로 Main 브랜치에 merge 한다.
3. main 브랜치 : main 브랜치에 merge 되면 jenkins 트리거가 프로젝트 배포 작업을 시작한다. 
(현재 트리거 미구현/jenkins 서버에서 작업 버튼을 눌러 시작)
```

##

### 계층 별 역할과 책임 ([상세 내용 링크](https://github.com/JxxHxxx/xuni-api-server/issues/59))
1. 계층은 Domain - Application - Presentation 로 구성된다.
2. CQRS를 도입할 경우 Command를 위한 객체는 Domain / Query를 위한 객체는 Query 패키지를 만들어 위치시킨다.

### Domain layer
```
1. 도메인 레이어에는 크게 애그리거트와 Repository 가 존재한다.
2. 애그리거트는 엔티티(Entity)와 값 타입(Embedded)으로 이루어져있다.  
```
**애그리거트의 프로퍼티 변경 권한**
```
1. 애그리거트는 프로퍼티(멤버 변수)를 변경(Command)할 책임을 가진다. 오직 애그리거트만 가지고 있다.  
2. 변경 기능이 있는 메서드의 호출을 Application 계층에서 이뤄진다.
```
### Application layer
```
1. **Domain layer**와 직접적으로 협력하는 계층이다.
2. 반환 값을 dto로 만들어 Presentation에 넘기는 책임을 가지고 있다.
```
### Presentation layer
1. **Application layer**와 직접적으로 협력하는 계층이다.
2. 클라이언트의 요청을 받고 이에 따라 응답할 책임을 가진다.

### Dto layer
1. 어떤 레이어에서도 dto를 의존할 수 있다.
2. 아래 명시한 프로젝트는 dto에서 의존해도 된다.
- lombok
- Querydsl *2023-05-15 추가*

##

### 메서드 명 규칙 - 일반
1. `getXXX()` : 순수하게 프로퍼티를 조회한다. lombok 라이브러리의 `@Getter`를 사용한다.
2. `isXxx()`, `isNotXxx()` : 특정 조건에서의 프로퍼티의 상태에 대한 참/거짓만을 판별한다. <br> 
```
protected boolean isHost(Long memberId) {
    return this.hostId.equals(memberId);
```
3. `hasXxx()`, `hasNotXxx()` : 2번을 대체할 수 있다.
```
protected boolean hasNotLeftCapacity() {
    return this.leftCapacity <= 0;
```
4. `checkXxx()` : boolean 타입을 반환하는 메서드를 호출할 수 있고 이에 따라 예외 처리가 가능하다.
```
private void checkHost(Long memberId) {
    if (host.isNotHost(memberId)) throw new NotPermissionException(NOT_PERMISSION);
```


5. 객체의 필드 값이 같은지(동등) 판단할 때는 `Equal` 사용 객체가 동일한지 판단할 때는 `Same`을 사용한다
```
protected boolean hasEqualId(Long groupMemberId) {
    return this.groupMemberId.equals(groupMemberId);
}
```
##

### method_rules_querydsl_condition 

xuni에서는 일반적으로 복잡한 동적 쿼리를 작성해야 할 때 Queydsl을 사용합니다.   
하지만 Querydsl을 사용할 땐 편하지만 코드를 읽을 때, 어떤 쿼리가 나가게 될지 예측하기 어렵습니다.   
이러한 단점을 보완하기 위해 몇 가지 규칙을 지정하겠습니다.


1. 아래 링크를 Queydsl 구현체에 주석으로 추가해주세요.  
```
<a href="https://github.com/JxxHxxx/xuni-api-server/wiki/coding-convention#method_rules_querydsl_condition" />
```
예시)   
   
![image](https://github.com/JxxHxxx/xuni-api-server/assets/87173870/c8d650ae-2323-4679-9b96-bbe1c832b1cd)

2. WHERE 조건문 메서드 명 규칙

* `=` 조건
```
xxxEqual(param)
```
* `like` 조건
```
xxxLike(param)
```
* `in` 조건
```
xxxIn(param)
```

예시)
```
// 아래와 같은 쿼리가 나간다고 할 때
select *
from study_group sg
where sg.category = 'JPA'
  and sg.group_status in ('GATHERING', 'GATHER_COMPLETE', 'START')
  and sg.subject like '%자바%' escape '!'
```
   
```
//이와 같이 작성하여 쿼리를 예측할 수 있도록 한다.
.where(
       categoryEqual(condition.getCategory()),
       groupStatusIn(condition.getGroupStatus()),
       studySubjectLike(condition.getSubject())
      )
```

##

### 테스트 코드 규칙
1. Public 메서드만 테스트한다.
2. 테스트 코드의 메서드 명은 테스트하려는 메서드의 이름으로 시작해라.
3. 가급적이면 Given - When - then 구조를 명시해라. 
4. DisplayName 을 통해 When - then 을 명시해라. 

```
    // 작성 예시 - join() 메서드 테스트

    @DisplayName("모집 중 상태가 아닌 그룹에 참여를 시도할 경우 " +
            "GroupJoinException 예외 발생 " +
            "예외 메시지 발생 ")
    @Test
    void join_group_fail_cause_group_status_not_gathering() {
        //given
        Group group = makeTestGroup(2);
        group.closeRecruitment(1l);

        //when - then
        GroupMember groupMember = new GroupMember(2l, "유니");
        assertThatThrownBy(() -> group.join(groupMember))
                .isInstanceOf(GroupJoinException.class);
    }
```
##

