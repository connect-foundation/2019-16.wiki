# 깃허브 사용 규칙

## Commit Rule
- 함수단위로 커밋합니다.
- 만약, 2개 이상일 경우 본문 필수!

## Push Rule
- 작성한 Test를 통과하지 못하면 Rollback
- Test의 Coverage는 70%.
- Issue를 close하는 작업일에만 push합니다. (c1 -> c2 -> c3(close #56) -> push)
- 그 외에 팀원이 작업한 코드가 필요해 요청 시 Push할 수 있습니다.

## Test Rule
- 함수 단위로 테스트 코드 작성.
- 테스트 라이브러리는 기본적으로 `Jest` 사용합니다.

## Pull Request Rule
- 한 명 이상의 코드리뷰가 달려야 Merge가 가능합니다. 즉, 한 명 이상의 리뷰어를 등록하고 본인이 아닌 사람을 assignee로 지정합니다.
- Test 코드를 통과하지 못하면 Merge를 취소합니다.
- 수요일, 금요일에는 Pull Request가 한 번 이상 등록해야 합니다. (수요일에는 팀 중간 점검이 있고, 금요일에는 데모가 있기 때문입니다.)