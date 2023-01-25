# API 명세

## Format Example
|URI|Method|Action|
|:---:|:---:|:---:|
|/example|GET|예시 데이터를 가져온다.|

## Main Page
|URI|Method|Action|
|:---:|:---:|:---:|
| | | |

## My Page
|URI|Method|Action|
|:---:|:---:|:---:|
|/{user_id}/mypage|GET|user정보에 해당하는 마이페이지를 가져온다.|

## Resume Page
|URI|Method|Action|
|:---:|:---:|:---:|
|/resume|GET|모든 이력서를 가져온다.|
|/resume/{user_id}|GET|특정 이력서를 가져온다.|
|/resume/school/{school_name}|GET|특정 학교에 해당하는 이력서를 가져온다.|
|/resume/major/{major_name}|GET|특정 전공에 해당하는 이력서를 가져온다.|
|/resume/career/{career_type}|GET|특정 분야에 해당하는 이력서를 가져온다.|
|/resume/grade/{grade_num}|GET|특정 학년에 해당하는 이력서를 가져온다.|
|/resume/view|GET|조회수 순으로 모든 이력서를 정렬한다.|
|/resume/view-top|GET|조회수 Top 5의 이력서만 가져온다.|

## Review Page
|URI|Method|Action|
|:---:|:---:|:---:|
|/review|GET|모든 후기를 가져온다.|
|/review/write|POST|작성한 후기를 DB에 등록한다.|