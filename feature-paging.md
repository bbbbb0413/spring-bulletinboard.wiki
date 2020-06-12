# Paging(직접구현)  
-필요변수  
시작페이지, 마지막페이지, 현재페이지, 한 페이지에 몇개의 게시글을 보여줄 것인가?  
startpage , endpage, curpage, size
-리스트 조회 방법  
start를 curpage*size를 통해 계산함. limit를 사용하는데 처음 index는 0부터 시작하고 curpage의 초기값도 0이기 때문.  
nativeQuery를 사용할 때 넘겨받은 parameter를 query에 어떻게 표현해야하는지 어려움을 겪음.  
#{}형태로 사용해보았으나 실패, 지정할 parameter앞에 : 로 해결  
페이지마다 해당 리스트를 출력하기 위해 연산이 필요, 연산을 query에서 진행하려 시도했지만 실패(limit 범위에서 연산 불가)  
쿼리에 parameter로 보내기전에 연산을 통해 계산해서 보냄.  
전체 페이지를 계산하기 위해 DB에 있는 전체 행을 조회해야함. nativeQuery를 사용해서 count해서 List에 저장하고 List로 호출받아 0번째 index의 값 하나를 int형 데이터에 저장함. 이 데이터를 사용해서 endpage를 계산함. 처음 index가 0이므로 여기서 count한 값을 size로 나누어주어 페이지번호를 매김.  
-mapping  
현재 페이지를 db로 보내서 query를 실행하기위해 curpage를 request로 받아오려고 했는데 처음 메인페이지를 받아온 후 다음부터 mapping이 제대로 안되는것 같음.  
이유 : controller에서 curpage의 초기값이 있어야된다고 생각해서 0으로 초기화해주었더니 mapping이 안된거같음??  
초기화 부분을 지우면서 해결.  
# JPA구현  
JPA를 사용해서 구현해보았는데 Model이 ftl파일로 넘어갈 때 hash형태로 넘어가서 기존 list방식의 출력이 되지않음. list가 아닌 Page를 사용해서 그런거 같음. 해결방법을 찾아보았지만 실패.