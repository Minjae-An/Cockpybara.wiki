### 개요
프로젝트를 진행하며 스프링 서버를 띄우고, 리액트 서버를 띄우고 확인하는 과정은 너무 번거롭고
생산성을 저하시킨다. 따라서 클라이언트 사이드에서 보낸 요청을 브라우저로 확인하는 방법을 알아본다.

### 방법
1. 요청하는 코드를 작성한다. 
2. 리액트 서버를 띄우고(`npm start`) 더미 데이터를 입력하여 요청을 보낸다.
3. F12를 눌러 개발자 도구를 킨다.
4. Network 메뉴를 선택한다.
<img width="500" alt="image" src="https://github.com/Minjae-An/Cockpybara/assets/101340860/dd29d6bd-47cb-41e3-88d7-8738bce3e0f0">

5. 클라이언트 사이드에서 보낸 request를 선택한다.
<img width="500" alt="image" src="https://github.com/Minjae-An/Cockpybara/assets/101340860/14a19390-c445-4cb2-8022-70d2d54661fa">

위 예시의 경우 ChatGPT에서 텍스트 필드에 질문을 입력하였을 때 POST 방식으로 서버에 데이터를 요구하는 경우이다.

6. Payload 메뉴에서 Request Payload를 확인한다.
<img width="500" alt="image" src="https://github.com/Minjae-An/Cockpybara/assets/101340860/6b568a01-9ecb-4be3-8512-e2211adde350">

RequestBody에 포함된 요청 데이터가 적절한 JSON 형태로 전송되었는지 확인할 수 있다.
