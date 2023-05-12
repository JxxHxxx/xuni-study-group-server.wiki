### 계층 별 역할과 책임
1. 계층은 Domain - Application - Presentation 로 구성된다.
2. CQRS를 도입할 경우 Command를 위한 객체는 Domain / Query 를 위한 객체는 Query 패키지를 만들어 위치시킨다.

### Domain layer
1. 도메인 레이어에는 크게 애그리거트와 Repository 가 존재한다.
2. 애그리거트는 엔티티(Entity)와 값 타입(Embedded)으로 이루어져있다.  

#### 애그리거트의 프로퍼티 변경 권한
1. 애그리거트는 프로퍼티를 변경(Command)할 책임을 가진다. 오직 애그리거트만 가지고 있다.  
2. 변경 기능이 있는 메서드의 호출을 **Application** 계층에서 이뤄진다.

### Application layer
1. **Domain layer**와 직접적으로 협력하는 계층이다.
2. 반환 값을 dto로 만들어 **Presentation**에 넘기는 책임을 가지고 있다.

### Presentation layer
1. **Application layer**와 직접적으로 협력하는 계층이다.
2. 클라이언트의 요청을 받고 이에 따라 응답할 책임을 가진다.

### Dto layer
1. 어떤 레이어에서도 dto를 의존할 수 있다.
2. dto는 최대한 순수한 상태를 유지한다. dto에서 의존할 수 있는 것은 다음과 같다.
- lombok

##

### 메서드 명 규칙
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

### 이외 규칙은 일반적인 관습을 따른다. (변경 가능)


