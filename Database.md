# MongoDB Schema

| Container Name | Database Name | Collection Name | Description | Details |
| :------------: | :-----------: | :-------------: | :---------: | :----: |
| `study_groups` | `StudyGroups` |                 | 사용자가 개설한 스터디 그룹을 저장 | [Link](https://github.com/connect-foundation/2019-16/tree/service/study_group/server/services/studygroup#2-database-schema)  |
|   `accounts`   |   `Accounts`  |    `user` `partner`    | 사용자와 파트너의 계정 정보를 저장 |  |
|    `logs`      |    `Logs`     |                 |              |        |
| `reservations` | `Reservations` |                | 결제를 완료한 예약 정보를 저장 | |
| `study_rooms`  | `StudyRooms`  |                 | 파트너가 등록해 둔 스터디 룸 정보를 저장 | [Link](https://github.com/connect-foundation/2019-16/blob/service/study_room/server/services/studyroom/README.md#2-database-schema) |
|   `payments`   |  `Payments`  |                  | 스터디 룸 예약에 대한 사용자의 결제 정보를 저장 | |

# Elasticsearch