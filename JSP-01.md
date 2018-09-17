# Chapter 1. Servlet & JSP 개념
## Servlet이란 무엇인가?
* 자바 기반으로 만드는 웹 어플리케이션 프로그래밍 기술
* 클라이언트(View) 요청을 받아 처리하여 그 결과를 다시 클라이언트에게 전송하는 Servelt 클래스 구현 규칙을 지킨 자바 프로그램
* 웹 서버의 web.xml에 서블릿 클래스와 URL를 등록하여 사용
* 웹 브라우저로부터 web.xml 파일에 등록한 URL로 요청을 받으면 해당 URL과 같이 등록된 서블릿 클래스를 찾아 서버 쪽에서 작동하고 그 결과를 웹 브라우저로 전송
* MVC 패턴에서 Controller로 이용됨
## JSP란 무엇인가?
* JavaServer Pages로 동적 페이지를 작성하는데 사용되는 자바의 표준 기술
* HTML, XML, JSON 응답을 생성 -> 주로 HTML 응답을 생성하는 목적으로 사용
* HTML 소스 코드 속에 자바 소스 코드가 들어가 있는 구조를 갖는 웹 어플리케이션 프로그래밍 기술
* JSP로 만든 프로그램을 실행하려면 톰캣, 제티와 같은  웹 어프리케이션 서버(Web Application Server: WAS) 필요
![](https://user-images.githubusercontent.com/43327531/45605777-972ec000-ba7a-11e8-9c74-30670127fe8e.JPG)
