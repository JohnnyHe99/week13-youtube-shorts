# Week 13 · SNS 댓글 분류와 답글 초안

작품집과 Shorts에 달린 댓글을 가정해 n8n에서 분류한다. 포트폴리오 링크, 소스 코드, 제작 과정 질문에는 한국어 답글 초안을 만든다. 불만·권리 문제, 외부 링크, 질문이 섞인 댓글, 맥락이 부족한 댓글은 검토 대기열로 보낸다.

## 실행

1. n8n에서 **Import from File**로 [워크플로 파일](week13-sns-comments.n8n.json)을 가져온다.
2. **Execute Workflow**를 누른다.
3. 마지막 노드 **답글 초안과 검토 대기열**의 JSON 출력에서 `reply_drafts`와 `review_queue`를 확인한다.

`예시 댓글 입력` 노드의 배열에는 `platform`, `comment_id`, `text` 필드를 사용한다. 한 번의 실행 안에서 플랫폼과 댓글 ID가 같고 정리한 본문도 같으면 한 건으로 센다. 같은 ID로 서로 다른 본문이 들어오면 두 내용을 함께 검토하도록 남긴다. 실제 SNS 계정 연결, 댓글 게시, 실행 간 중복 기록은 이 실습의 범위 밖이다.

## 검증

합성 입력 13행에는 일반 질문, 복합 질문, 불만, 외부 링크, 같은 ID의 중복·충돌, 빈 댓글이 들어 있다. [n8n 2.50.6 실측 결과](week13-sns-result.json)에서 다섯 노드와 최종 출력을 확인할 수 있다. 유효한 고유 댓글 10개, 답글 초안 4개, 사람 검토 6개가 나왔다. 중복 1행, 내용 충돌 1행, 유효하지 않은 1행을 따로 센다. 게시 건수는 0이다.

개인 n8n 인스턴스와 별도로 실행하려면 **Node.js 24 이상**에서 아래 명령을 사용한다. 저장소 최상위 폴더를 기준으로 한다.

```sh
export N8N_USER_FOLDER="$(mktemp -d)"
export N8N_DIAGNOSTICS_ENABLED=false
export N8N_VERSION_NOTIFICATIONS_ENABLED=false
export N8N_TEMPLATES_ENABLED=false
npx --yes n8n@2.50.6 import:workflow --input=sns/week13-sns-comments.n8n.json
npx --yes n8n@2.50.6 execute --id=w13snsDraftFlow1 --rawOutput
```

[Week 13 분반 과제 공지](https://canvas.skku.edu/courses/80378/discussion_topics/664095) · [n8n 댓글 자동화 강의](https://canvas.skku.edu/courses/80378/modules/items/5948256) · [n8n 서버 CLI 문서](https://docs.n8n.io/deploy/host-n8n/configure-n8n/use-the-command-line)
