# API GateWay의 Resolver 로직에서 socket을 통한 요청과 응답사이의 Sync를 어떻게 맞출까?

## 과정
- API Gateway에서 서비스에게 socket을 통해 데이터를 요청하면 이벤트를 통해 필요한 API 데이터를 응답 받는다.
- 이 때 응답 받는 것의 형태는 이벤트 형식이기 때문에 제어가 되지 않아 서비스로의 요청과 응답의 텀을 제어할 수 없다.
- 의견
  - 태현) generator 함수를 사용한다.
  - 수배)
    1. process.nextTick을 사용한다.
    2. rest API 사용해서, res 객체의 send 메소드를 onRead가 발생하면 실행시킨다.

## 해결 방안
