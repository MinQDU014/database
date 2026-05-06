FROM mysql:8.4.0

# 환경변수 설정 (DB 이름, 루트 비밀번호)
ENV MYSQL_DATABASE user
ENV MYSQL_ROOT_PASSWORD 12345678

# 중요: /docker-entrypoint-initdb.d/ 폴더에 .sql 파일을 넣으면
# 컨테이너가 최초 생성될 때 자동으로 해당 SQL을 실행합니다.
COPY ./setup.sql /docker-entrypoint-initdb.d/setup.sql