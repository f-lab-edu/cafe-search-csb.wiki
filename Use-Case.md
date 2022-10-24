## 사용자
### 회원가입
- 
## 카페
- 사용자는 카페 정보 확인이 가능합니
  - GET cafes : 모든 카페 보기 ( 지정된 offset만큼의 카페 반환 )
  - GET cafes/{id} : 해당 id 카페 확인
- 카페 생성/삭제 및 정보 수정은 관리자만 가능합니다.
  - POST cafes : 카페 생성
  - POST cafes/{id} : 해당 id 카페 정보 수정
  - DELETE cafes/{id} : 카페 삭제
- 사용자는 카페 태그 정보 및 시설 정보에 대한 수정(추가/삭제)을 요청할 수 있습니다.
- 사용자는 위치/태그/시설 정보 기반으로 카페 검색이 가능합니다.
  - GET cafes/search?cafename=?location=? : 카페 이름, 위치 정보 기반으로 카페 검색
### 댓글
- 사용자는 카페에 댓글(comment) 및 점수를 남길 수 있습니다.
  - POST cafes/{id}/comment : 해당 id 카페에 comment 작성
  - DELETE cafes/{id}/comment : 해당 id 카페에 작성한 comment 삭제
  - 
