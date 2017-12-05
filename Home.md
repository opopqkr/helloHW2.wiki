먼저 지금까지 수강한 교과목을 MySQL DB에 저장하였고 
DB의 이름은 enrolment이며 Table은 enrolments이다. 
DB의 model을 Spring에서 활용하기 위해서는 CRUD를 가능하게 하는 enrolmentDAO를 정의하였다.
또한 추가적으로 학년/학기별로 조회가 가능하도록 enrolmentDAO에 작성하였으며 또한 2018년 1학기
수강신청과 그 항목을 조회할 수 있도록 정의하였다.
view에는 처음 서버가 시작하면 보여지는 home.jsp가 있으며 home.jsp에는 지금까지 수강한 과목을
테이블로 볼 수 있는 링크와, 년도/학기별 이수 학점을 조회하는 링크, 이수 구분별 학점조회, 수강신청,
수강 신청 조회가 가능한 링크가 달려있다.
학기별 이수 학점조회의 링크로 가면 enrolmentController에서 annotation에 의해 Service layer로 접근하고,
 또한 DB에 접근하여 작업을 수행하여 semester.jsp로 넘어오게 되고
semester.jsp에는 각 년도/학기별에 대한 교과목리스트를 보여 주는 링크가 있는데
링크로 가게 되면 /view/라는 URL에 RequestMapping을 이용하여 SemesterContoroller로 넘어와서
sevice layer를 호출하고 마찬가지로 detailview로 넘어가 년도/학기별 교과목리스트를 보게 된다.
나머지 이수 구분별 학점조회, 수강 신청, 수강신청조회도 같은 메커니즘으로 작성되어 있으며,
수강신청 페이지에는 css를 활용한 테이블로 작성되어 있으며, @Valid annotation을 이용하여
유효성 검사를 하여 맞지 않으면 요류 메시지를 출력하며 페이지가 넘어가지 않는다.
유효성 검사에 의해 걸려진 data가 그대로 남도록 Spirng form tag library를 이용하여
data buffer를 사용하였고 유효성검사에 의해 잘못된 data는 그대로 남아있게 된다.
마지막으로 home을 제외한 나머지 action에 대하여 인증 유무를 체크하도록 filter를 두어
인증유무를 체크하였으며 security-context에는 authentication manager를 활용하여 DB에 저장된
사용자에게 권한을 주고 또한 /와 /login, /logout, css를 활용하기 위한 /resources/** 페이지만
접근 권한을 접근하는 사용자 모두가 가능하도록 하였으며, 그 외의 모든 jsp 페이지에는 
인증된 사용자만 접근하도록 하였다. 그 외 나머지 페이지들에 대해서는 denyAll을 이용하여
거절하였다.
