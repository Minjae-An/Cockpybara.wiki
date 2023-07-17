https://velog.io/@devfrank9/React7-%EB%A6%AC%EC%95%A1%ED%8A%B8-%ED%8F%BC-%EC%9C%A0%ED%9A%A8%EC%84%B1%EA%B2%80%EC%82%AC-%EA%B9%94%EB%81%94%ED%95%98%EA%B2%8C-%EC%8D%A8%EB%B3%B4%EA%B8%B0-ft.-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85-%EB%A1%9C%EA%B7%B8%EC%9D%B8

```javascript
import React, { useState } from 'react';

const Recipe = () => {
  //초기값 세팅
  const [id, setId]=React.useState(""); 

  // 오류메세지 상태 저장
 const [idMessage, setIdMessage] = React.useState("");

 // 유효성 검사
 const [isId, setIsId] = React.useState(false);

 const onChangeId = (e) => {
  const currentId = e.target.value;
  setId(currentId);
  const idRegExp = /^[a-zA-z0-9]{4,12}$/;

  if (!idRegExp.test(currentId)) {
    setIdMessage("4-12사이 대소문자 또는 숫자만 입력해 주세요!");
    setIsId(false);
  } else {
    setIdMessage("사용가능한 아이디 입니다.");
    setIsId(true);
  }
};


  return (
    <div>
      <h3>Test</h3>
      <div className="form">
        <div>
          <input id="id" name="id" value={id} onChange={onChangeId}/>
          <p className="message">{idMessage}</p>
        </div>
      </div>
    </div>
  );
};

export default Recipe;
```
