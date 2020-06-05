# Model  
파라미터 방식, String형태로 return해줌.  
값을 추가할 땐 addAttribute()를 사용, 데이터만 저장함.  
인터페이스  

# ModelMap  
Model과 마찬가지로 데이터만 저장함.  
값을 추가할 때도 마찬가지로 addAttribute()를 사용.  
구현체  
Model과 MOdelMap의 사용의 구분은 개발자의 취향. 기능은 같음.  
# ModelAndView  
컴포넌트 방식, ModelAndView 객체를 생성해서 객체형태로 리턴  
값을 추가할 땐 addObject()를 사용, seViewName()으로 보낼 View를 세팅 
데이터와 이동하고자 하는 View Page를 같이 저장함.   

#사용 경우  
만들고 싶은 프로그램에 따라 다름.  
해당 프로그램에 더 잘 맞는 방식을 사용하면됨.(모델값을 뷰로 전달하기만 하면 되면 Model, View에 대한 정보를 함께 전달해야한다면 ModelAndView  
Spring MVC가 @Controller annotation(주석)을 지원한 후로 ModelAndView는 잘 사용하지 않는 추세.  
(annotation을 통해 해당 클래스가 어떻게 사용되는지 SpringFramework에 알려줌, 예(@Controller, @Service, @Repository, @RequestMapping)