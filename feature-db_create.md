# DB Board table 생성
- sample 코드를 사용해 설계해놓은 Database구조에 맞춰 db를 생성하는 작업.  
entity.board 파일을 생성.  
설계해놓은 구조대로 데이터형과 변수 설정.

- error  
boardPrivate를 boolean으로 사용하려했으나 service에서 get해올 경우 error발생. 

- Why?  
 null값이 들어갈 수 없어서같음.  
 boolean의 경우 table을 생성할 때 null이 들어갈 수 없음.  
그래서 우선 integer로 생성하여 해결.  
추후 변경해야함.

- 결과  
board table 생성 완료 및 MVC모델 연동 완료