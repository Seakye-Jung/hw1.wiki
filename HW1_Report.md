# **HW1-helloMVC 과제 보고서**

## 학번 : 1871243
## 이름 : 정세계

### 1. registerForm.jsp
  : 기본적인 UI는 loginForm.jsp의 UI를 사용하였습니다. 가입하기 위한 입력창들을 만들었고, 해당 form은 ./doRegister로 post 하였습니다.

### 2. DoRegister.java
  : request.getParameter()를 활용하여 registerForm.jsp에서 넘어온 정보들을 각각 String으로 저장하였습니다. CustomerService의 getInstance()를 활용하여 싱글턴 형태로 가입할 수 있도록 하였습니다. CustomerService의 findCustomer()를 사용하여 id가 가입된 정보인지 확인하고, null(가입이 되지 않은 id)이면 addCustomer()로 가입하도록 하였습니다. 또한 그 정보를 registerSuccess.jsp로 가져가 페이지를 이동하도록 하였습니다. 그러나 id가 가입되어 있다면 registerFail.jsp 페이지로 이동하도록 하였습니다.

### 3. registerSuccess.jsp
  : DoRegister.java에서 가입이 성공하였을 때 나타나는 페이지입니다. 그로부터 가져온 정보를 활용하여 성공적으로 가입되었다는 메세지와 함께, 가입 정보들을 화면에 나타내도록 하였습니다.

### 4. registerFail.jsp
  : DoRegister.java에서 가입에 실패하였을 때 나타나는 페이지입니다. 가입할 수 없다는 메세지와 함께, 다시 가입하기와 홈페이지로 이동하는 링크를 표시하였습니다.