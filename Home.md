# 웹프레임 워크 Homework1

기존에 제공 되었던 hw1-helloMVC에 register 기능을 추가하여 homework를 수행하였습니다.


***

### 추가한 코드
* controller 부분에 doRegister.java
* view 부분에 registerForm.jsp
* view 부분에 registerSuccess.jsp

이렇게 3가지 파일을 추가 했습니다.

# doRegister.java

`<%@ page language="java" contentType="text/html; charset=UTF-8"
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
</html>`
