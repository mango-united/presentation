# TODO

- [x] **영상 삽입 준비 (방법 A 인프라 연결) (2026-09-04)** — 두 방식 모두
      `README.md`에 정리. 방법 A(저장소 직접 업로드)는 `videos/` 폴더를
      만들고 `index.html`이 `videos/presentation.mp4`를 자동으로 재생
      하도록 미리 연결해둠 — 그 경로에 파일이 없으면 지금처럼 "Coming
      soon"을 보여주고, 파일이 생기면 코드 수정 없이 바로 재생됨.
- [ ] 실제 발표 영상 파일 추가 (2026-09-01 논의)
  - 영상 길이/화질에 따라 방식 결정 (자세한 절차는 `README.md` 참고):
    - 방법 A — `videos/presentation.mp4`에 파일을 넣고 push (연결은 이미
      되어 있음). 짧고 가벼운 영상(대략 수십 MB 이내)에만 권장. GitHub는
      100MB 넘는 파일은 업로드 자체가 막히고 50MB부터 경고 뜸. GitHub
      Pages도 대용량 스트리밍용으로 설계된 서비스가 아님.
    - 방법 B(추천, 긴 영상) — 유튜브에 영상 업로드(미등록/unlisted 가능
      — 검색 안 되고 링크로만 접근) 후 `index.html`의 `<video>` 블록을
      `<iframe>` 임베드 코드로 교체.
  - 어느 방식이든 git push하면 같은 주소
    (https://mango-united.github.io/presentation/)에 바로 반영됨 — 주소는
    안 바뀜.
