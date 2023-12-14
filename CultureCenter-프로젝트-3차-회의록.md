### **회의 일시 : 2023년 12월 6일**<br>
### **참여자 : 팀원 7**<br>
### **회의 개요 : 깃 문서 작성 역할 분담 및 각자 구현할 페이지 Milestones, issues 발행**<br>


### **논의 내용**
**1. Wiki 역할 분담**
- (송해영, 이경서) 회의록 : 월, 목  (2인) 당일/다음날 업로드 
- (유희진) readme : 템플릿, 발표전까지 (1인)
- (이준희, 박정호) 프로젝트 관련 문서 : 템플릿, 발표전까지 (2인)
- (주강민, 김성준) 참고 문서 : 템플릿 (2인)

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





회의 일시 : 2023년 12월 14일
참여자 : 팀원 6
회의 개요 : 
논의 내용
1. 진행상황 보고
희진 - main 페이지 추천, 신규 카테고리 강좌 ajax 출력, 공지사항 및 이벤트 출력, 추가 완료
정호 - 장바구니 결제하기 -> 수강자, 자녀 회원 변경 후 데이터 출력?? // 동반자 수강자 정보 출력 완료 // 스케쥴 어노테이션 참고자료 링크 //수강결제 진행중
준희 - 수강 후기 최신순, 지점 정렬, 검색 기능 완료 페이징처리 하는 중 // 후기 상세보기 하는 중       


2. 이슈 공유
jsoup
pom.xml dependency에 추가
컨트롤러 - jsop 파싱 - html 관련 태그들 삭제 후 string 반환

시큐리티 전체 수정
문제점? 컨트롤러 request 매핑 2개 경로를 알 수 없음
mapper를 service로 명명해서 service 미사용

admin maneger 가 없음
/* 모든 요청에 login admin 으로 되어 있어서 ajax가 실행되도 오류 발생

등..

@responseBody 관련 참고 자료 공유

server.xml 에 contextPath 추가하기

테이블 수정 - 장바구니 테이블에 등록일 칼럼 추가, db 수정 완료



3. 개선사항
js 사용하지 않는 코드 정리
기능 하나 완성되면 자주 pr 올리기

4. 계획 수립
희진 - 12/18일까지 시큐리티 완성 후 코드 리뷰 예정












