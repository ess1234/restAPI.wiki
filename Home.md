Welcome to the micro wiki!

자세한 데이타 형태는 왼쪽 **[데이타포멧]** 확인해주세요.

### 주문 정보 삽입 URL(POS => micro)

`[POST 호출 필수] parameter 방식 / parameter name = "JSON"`

`호출 예시 :: /orderInfo?JSON=[{},{},{}...]`

http://localhost:8080/orderInfo


### 주문 정보 호출 URL(micro => client)

`[GET 호출 필수] restful API 방식`

`반화 결과 예시 :: JSON 형태 {orderInfo = [{},{}...]}`

http://localhost:8080/orderInfo

### 주문 정보 dummy data 세팅

`매일 새벽 1시 데이타 초기화`

http://localhost:8080/orderInfo/setData


***


### 수정 주문 정보 삽입 URL(client => micro)

`[POST 호출 필수] restful API 방식`

`호출  예시 :: JSON 형태 {modifyOrderInfo= [{},{}...]}`

http://localhost:8080/modifyOrderInfo

### 수정 주문 정보 확인 URL(micro)

`[GET 호출 필수] restful API 방식`

`반화 결과 예시 :: JSON 형태 {modifyOrderInfo= [{},{}...]}`

http://localhost:8080/modifyOrderInfo

### 수정 주문 정보 서버 전단 (micro => NPOS)

`[POST 방식으로 전송] restful API 방식 / client => micro 입력시 자동으로 호출 `

`호출 예시 :: JSON 형태 {modifyOrderInfo= [{},{}...]}`

### 수정 주문 정보 dummy data 세팅

`매일 새벽 1시 데이타 초기화`

http://localhost:8080/modifyOrderInfo/setData

