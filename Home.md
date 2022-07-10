### 원하는 기능을 호출하는 방식
| Task | URL |  Method | Parameter |  From | URL이동 |
| ------------ | ------------- | ------------ | ------------- | ------------ | ------------- |
| 전체 목록 | /board/list | GET |   |  |  |
| 등록 처리 | /board/register | POST | 모든 항목  | 입력화면 필요| 이동  |
| 조회 | /board/get  | GET | bno=123  |  |  |
| 삭제 처리 | /board/remove  | POST| bno | 입력화면 필요 | 이동  |
| 수정 처리 | /board/modify | POST | 모든 항목  | 입력화면 필요| 이동 |

### Controller 리턴 타입
* String : jsp를 이용하는 경우에는 jsp파일의 경로와 파일이름을 나타내기 위해서 사용,
	상황에 따라 다른 화면을 보여줄 필요가 있을 때, (if ~ else)와 같은 처리가 필요한 상황일 때 사용.
	특별한 키워드를 붙여서 사용할 수 있다(redirect, forward)
* void: 호출하는 URL과 동일한 이름의 jsp
* VO, DTO(객체 타입):주로 JSON 타입의 데이터를 만들어서 반환하는 용도
* ResponseEntity: response 할 때 http 헤더 정보와 내용을 가공하는 용도로 사용
* Model, ModelAndView: Model로 데이터를 반환하거나 화면까지 같이 지정하는 경우에 사용
* HttpHeaders: 응답에 내용 없이 http헤더 메시지만 전달
