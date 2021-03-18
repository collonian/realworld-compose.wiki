Welcome to the docker-compose-test wiki!

* submodule 추가
  * frontend   
    `git submodule add git@github.com:collonian/vue-realworld-example-app.git frontend`
  * backend   
    `git submodule add git@github.com:collonian/spring-boot-realworld-example-app.git backend`

* frontend 확인
  * API_URL 변경하지 않음 (API 호출이 backend로 들어오지 않음.)

* backend 수정
  * devtool을 넣어야 할까? ---> 과제 요구사항 아님
  * spring-profile 추가할까? ---> 과제 요구사항 아님
  * table 추가 (flyway script)
    * article_history (id, article_id, user_id, action_type, created_at)
    * article_history_item (id, history_id, field, value)
  * history model 추가
    * ArticleHistory
    * ArticleHistoryItem
  * history repository 추가
  * history mapper 추가
  * history 저장
    * AOP 처리
  * history 조회 api 추가
  * history 조회 query 추가

* Containerize
  * frontend dockerbuild
  * backend dockerbuild
    * wait-for-it.sh 추가할까?   
      --> db를 외부 network에 생성. external network container는 정상 서비스중이라고 가정.
  * ref.
    * [Using Docker and Yarn for Development](https://shemleong.medium.com/using-docker-and-yarn-for-development-2546e567ad2)
    * [Using Docker Compose for NodeJS Development](https://www.cloudbees.com/blog/using-docker-compose-for-nodejs-development/)
    * [Dockerizing a React App](https://mherman.org/blog/dockerizing-a-react-app/)
    * [NodeJS: Making docker-compose Volumes Ignore the node_modules Directory](https://medium.com/@semur.nabiev/how-to-make-docker-compose-volumes-ignore-the-node-modules-directory-99f9ec224561)
    * [Dockerize Vue.js App](https://kr.vuejs.org/v2/cookbook/dockerize-vuejs-app.html)
    * [Development environment in Spring Boot with Docker](https://medium.com/@lhartikk/development-environment-in-spring-boot-with-docker-734ad6c50b34)
    * [Docker-Compose for local Spring Boot Development](https://stackoverflow.com/a/62205190)
* docker-compose
  * services
    * proxy
      * nginx proxy
      * when(/api/) then backend   
        otherwise frontend
      * `/api/articles/feed` --> `/articles/feed` 설정   
        `rewrite ^/api(/.*)$ $1 break;`
    * frontend
      * nginx image에서 vuejs 처리
    * backend
      * java image에서 spring-boot 처리
    * db
      * docker-compose 파일 분리
      * 네트워크 설정 후 backend service가 연결할 수 있도록 처리
      * db용 네트워크를 docker 명령으로 생성할 것인가?   
        --> db용 docker-compose.yaml파일을 이용해서 생성
  * 환경 분리
    * dev
      * 소스코드 volumes mount
      * vue_app_port 8080. 수정할 것인가?
      * db port 노출? db용 docker-compose에서 dev용 파일 분리?   
        -> db폴더 생성 후 docker-compose.yaml, docker-compose.override.yaml 처리.
      * dev 환경에서 h2Db를 사용할까?   
        --> dev에서 mysql db 사용. env.이용하여 설정
      * remote debug 설정?   
        --> java remote debug용 설정
    * prod
      * 빌드결과 image 사용
      * node_env=prod
      * proxy port만 노출
    * .env 파일 사용할까?
  * ref.
    * [Docker compose](https://docs.docker.com/compose/)
    * 네트워크 설정
      * [Docker networking overview](https://docs.docker.com/network/)
      * [Understanding docker networking drivers use cases](https://www.docker.com/blog/understanding-docker-networking-drivers-use-cases/)
      * [Docker compose/Network](https://docs.docker.com/compose/networking/#specify-custom-networks)
      * [Docker Compose 네트워크](https://www.daleseo.com/docker-compose-networks/)
    * 환경별 설정
      * [Share Compose configurations between files and projects](https://docs.docker.com/compose/extends/)
      * [Docker Compose from development to production](https://medium.com/softonic-eng/docker-compose-from-development-to-production-88000124a57c)
      * [Configure Docker project for different environments using Docker Compose 3](https://medium.com/vteam/configure-docker-project-for-different-environments-using-docker-compose-3-bfbef37d951c)
      * [Sample yaml](https://gist.github.com/raccoonyy/2db75b86f73bc0b337a0c2c3f94709a1)
      * [How to fully utilise Docker-compose during development](https://thestartupfactory.tech/how-to-fully-utilise-docker-compose-during-development/)
      * [도커 컴포즈를 활용하여 완벽한 개발 환경 구성하기](https://www.44bits.io/ko/post/almost-perfect-development-environment-with-docker-and-docker-compose)
