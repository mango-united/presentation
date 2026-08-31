# TODO

- [ ] 발표 영상 삽입 (2026-09-01 논의)
  - 영상 길이/화질에 따라 방식 결정:
    - 방법 A — 영상 파일을 저장소에 직접 올려서 `<video src="clip.mp4">`로 서빙.
      짧고 가벼운 영상(대략 수십 MB 이내)에만 권장. GitHub는 100MB 넘는
      파일은 업로드 자체가 막히고 50MB부터 경고 뜸. GitHub Pages도
      대용량 스트리밍용으로 설계된 서비스가 아님.
    - 방법 B(추천) — 유튜브에 영상 업로드(미등록/unlisted 가능 — 검색 안
      되고 링크로만 접근) 후 페이지에는 `<iframe>` 임베드 코드만 추가.
      깃허브 쪽엔 영상 자체가 안 올라가고 HTML 몇 줄만 바뀜.
  - 어느 방식이든 index.html만 수정하고 git push하면 같은 주소
    (https://mango-united.github.io/presentation/)에 바로 반영됨 — 주소는
    안 바뀜.
