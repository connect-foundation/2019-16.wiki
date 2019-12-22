# MongoDB Schema

| Container Name | Database Name | Collection Name | Description | Details |
| :------------: | :-----------: | :-------------: | :---------: | :----: |
| `study_groups` | `StudyGroups` | `studygroups` | 사용자가 개설한 스터디 그룹을 저장 | [Link](https://github.com/connect-foundation/2019-16/tree/service/study_group/server/services/studygroup#2-database-schema)  |
|   `accounts`   |   `Accounts`  |    `user`   | 사용자의 계정 정보를 저장 |  [Link](https://github.com/connect-foundation/2019-16/blob/service/user/server/services/user/README.md)|
| `reservations` | `Reservations` |      `Reservations`          | 결제를 완료한 예약 정보를 저장 | [Link](https://github.com/connect-foundation/2019-16/blob/service/reservation/server/services/README.md)|
| `study_rooms`  | `StudyRooms`  |           `studyrooms`      | 파트너가 등록해 둔 스터디 룸 정보를 저장 | [Link](https://github.com/connect-foundation/2019-16/blob/service/study_room/server/services/studyroom/README.md#2-database-schema) |
|   `payments`   |  `Payments`  |       `payments`           | 스터디 룸 예약에 대한 사용자의 결제 정보를 저장 |[Link](https://github.com/connect-foundation/2019-16/tree/service/payment/server/services/payment) |

# Elasticsearch