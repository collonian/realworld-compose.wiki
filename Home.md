Welcome to the docker-compose-test wiki!

* submodule 추가
  * frontend
  * backend
* backend 수정
  * table 추가 (flyway script)
  * history model 추가
    * history (id, article_id, created_at)
    * history-items (id, history_id, field, value)
  * history repository 추가
  * history mapper 추가
  * history 저장 (on crud)
  * history 조회 api 추가
  * history 조회 query 추가
* docker build
* docker-compose
  * 네트워크 설정
  * 개발용 설정