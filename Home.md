# 웹프레임 워크 Homework1

기존에 제공 되었던 hw1-helloMVC에 register 기능을 추가하여 homework를 수행하였습니다.


***

### 추가한 코드
* controller 부분에 doRegister.java
* view 부분에 registerForm.jsp
* view 부분에 registerSuccess.jsp

이렇게 3가지 파일을 추가 했습니다.

# registerForm.jsp
```<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>

<!DOCTYPE html>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Insert title here</title>


<style>
div.ex {
	text-align: center;
	width: 40%;
	padding: 10px;
	border: 5px solid grey;
	margin: 0px
}
</style>


</head>
<body>
	<h1>Registration Form</h1>
	<div class="ex">

		<form action="/hw1-helloMVC/doRegister" method="get">
		<h4>Enter Information Here</h4>
			<table cellpadding="5">

				<tr>
					<td>아이디</td>
					<td colspan="2"><input type="text" name="id"></td>
				</tr>

				<tr>
					<td>비밀번호</td>
					<td colspan="2">
					<input type="password" name="password"></td>
				</tr>

				<tr>
					<td>이름</td>
					<td colspan="2"><input type="text" name="name"></td>
				</tr>


				<tr>
					<td>성별</td>
					<td colspan="2"><input type="radio" name="gender" value="male">남자
					<input type="radio" name="gender" value="female">여자
				</tr>

				<tr>
					<td>이메일</td>
					<td colspan="2"><input type="text" name="email"></td>
				</tr>
				<tr>
					<td></td>
					<td colspan="2"><input type="submit" value="register" /></td>
				</tr>

			</table>
		</form>
</body>
</html>
```

***

# registerSuccess.jsp

```<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Insert title here</title>
</head>

<body>
	<h1>You registered successfully.</h1>

	<ul>
		<li>Id: ${customer.id }
		<li>password: ${customer.password }
		<li>Name: ${customer.name }
		<li>gender: ${customer.gender }
		<li>Email: ${customer.email }
	</ul>

	<p>
		<a href="/hw1-helloMVC/index.jsp"> go to home page </a>
	</p>


</body>
</html>
```


***


# doReguster.java


```package controller;

import java.io.IOException;
import java.util.List;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import model.Customer;
import service.CustomerService;

/**
 * Servlet implementation class DoRegister
 */
@WebServlet("/doRegister")
public class DoRegister extends HttpServlet {
	private static final long serialVersionUID = 1L;

	/**
	 * @see HttpServlet#HttpServlet()
	 */
	public DoRegister() {
		super();
		// TODO Auto-generated constructor stub
	}

	/**
	 * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse
	 *      response)
	 */
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		String id = request.getParameter("id");
		String password = request.getParameter("password");
		String name = request.getParameter("name");
		String gender = request.getParameter("gender");
		String email = request.getParameter("email");

		Customer customer = new Customer(id, password, name, gender, email);
		CustomerService service = (CustomerService) CustomerService.getInstance();
		service.addCustomer(customer);

		String page;
		System.out.println(id);
		System.out.println(password);
		System.out.println(name);
		System.out.println(gender);
		System.out.println(email);
		request.setAttribute("customer", customer);

		if (id != "" && password != "" && name != "" && gender != "" && email != "") {
			page = "/view/registerSuccess.jsp";

		} else {
			page = "/view/registerFail.jsp";
		}

		RequestDispatcher dispatcher = request.getRequestDispatcher(page);
		dispatcher.forward(request, response);

	}

}
```