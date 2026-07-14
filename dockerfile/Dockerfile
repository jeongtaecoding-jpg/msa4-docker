# 베이스 이미지 설정
FROM nginx

# nginx.conf를 default.conf라는 이름으로 해당 디렉토리에 복사해 저장한다.
COPY nginx.conf /etc/nginx/conf.d/default.conf

# 이미지를 생성하는 과정에서 실행시킬 명령어를 작성
# &&는 명령어를 같이 입력하고 싶을 때
#  \ : 개행
# (-y는 승인 요청을 스킵해줌)
RUN apt update \
    && apt install -y vim \
    && apt install -y nano \
    && apt purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false \
	&& rm -rf /var/lib/apt/lists/* \ 