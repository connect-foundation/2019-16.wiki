# 구조 설계

마이크로서비스 아키텍처입니다.
브라우저에 보여지는 정적 파일은 `nginx`가 바로 응답하며, API 요청은 8000번 포트로 포워딩 시킵니다.


### Running on CentOS 7
|     | Nginx | API Gateway | App List Manager | 
| --- | :---: | :---------: | :--------------: | 
| port |  `80` |    `8000(http)`<br />`8001(tcp)` |`8100` |

|      | Search App | Study Group App | Log App | Reservation App | Study Room App | Payment App |
| :--: | :--------: | :-------------: | :-----: | :------------: | :----: | :----: |
| port |  `8002`|  `8003`   |  `8004` | `8005` | `8006` | `8007` |


### Running on Docker
> 컨테이너 이름은 `lower_snake_case`를 따릅니다.

| Container Name | accounts | study_groups | logs | reservations | study_rooms | payments |
| -------------- | :------: | :------: | :------: | :------: | :------: | :------: |
|  image  | `mongoDB` | `mongoDB` | `mongoDB` | `mongoDB` | `mongoDB` | `mongoDB` | `mongoDB` | 
|  port  |  `8101 -> 27017`  | `8102 -> 27017` | `8103 -> 27017` | `8104 -> 27017` | `8105 -> 27017` | `8106 -> 27017`


![Untitled Diagram (1)](https://user-images.githubusercontent.com/39212304/68918097-2a16d780-07b0-11ea-8f23-59bf76fe29b8.png)

> 이미지 수정 필요
