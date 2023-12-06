### **회의 일시 : 2023년 12월 6일**<br>
### **참여자 : 팀원 7**<br>
### **회의 개요 : 깃 문서 작성 역할 분담 및 각자 구현할 페이지 Milestones, issues 발행**<br>
<br>

### **논의 내용**
**1. Wiki 역할 분담**
- (송해영, 이경서) 회의록 : 월, 목  (2인) 당일/다음날 업로드 
- (유희진) readme : 템플릿, 발표전까지 (1인)
- (이준희, 박정호) 프로젝트 관련 문서 : 템플릿, 발표전까지 (2인)
- (주강민, 김성준) 참고 문서 : 템플릿 (2인)
<br>
**2. PR Template**
~~~
## PR Type
- [ ]  환경설정을 변경했어요
- [ ]  문서 내용을 변경했어요
- [ ]  새로운 기능을 추가했어요
- [ ]  코드를 업데이트 했어요
- [ ]  버그를 수정했어요
- [ ]  기타 사항을 설명해주세요

## Related Issues
관련 이슈 ( 해당 PR merge시 종료될 이슈는 close 붙이기 )

## What does this PR do?
- content1
- content2

## ETC
~~~

<br>
**3. 참고사항**

- Controller, Mapper, Service 등 알기 쉽게 이름 명명하기<br>
- 다른 팀원과 중복되는 DTO는 상의 후 작성<br>
- views > inc 폴더 내 레이아웃  참고 후 jsp 수정<br>
- 스프링 RESTful 방식 코딩 / 각 jsp 페이지에 있는 js 파일들 잘 읽고 최대한 활용<br>
- 깃 PULL 받을때 main이 아니라 devlop 브랜치로 받기 -> main에서 PULL 받는 경우는 local main remote main 싱크 맞출 때만<br>
- <%=contextPath> 대신 /resources 사용<br>
- 각자 dev_이니셜로 브랜치 만들기<br>
- PR 요청 시 dev_이니셜 -> develop으로 올리기<br>
- 컨트롤러 실행 여부 확인을 위해 로그 꼭 남기기
~~~
@Log4j
log.info("> /idCheck...GET - Ajax");
~~~