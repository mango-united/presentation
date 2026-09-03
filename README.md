# Presentation

발표용 정적 페이지. GitHub Pages로 배포됩니다:
https://mango-united.github.io/presentation/

## 영상 넣는 방법

### 방법 A — 저장소에 직접 업로드 (지금 이 저장소는 이 방식으로 연결까지 준비되어 있음)

1. `videos/presentation.mp4` 경로에 영상 파일을 넣는다 (파일명이 정확히 일치해야 함 — 자세한 내용은 `videos/README.md` 참고).
2. `git add videos/presentation.mp4 && git commit -m "..." && git push`
3. https://mango-united.github.io/presentation/ 를 방문하면 자동으로 재생됨 — `index.html`이 이미 이 경로를 참조하도록 연결되어 있어서 추가 코드 수정이 필요 없음.

짧고 가벼운 영상(대략 수십 MB 이내)에만 권장합니다. GitHub는 100MB 넘는 파일은 업로드 자체가 막히고 50MB부터 경고가 뜹니다. GitHub Pages도 대용량 스트리밍용으로 설계된 서비스가 아닙니다.

### 방법 B — 유튜브 업로드 후 임베드 (긴 영상/큰 파일에 추천)

1. 유튜브에 영상을 "미등록(unlisted)"으로 업로드한다 — 검색으로는 노출되지 않고 링크를 아는 사람만 볼 수 있음.
2. 영상 주소에서 ID를 확인한다 (`youtube.com/watch?v=` 뒤에 오는 부분).
3. `index.html`의 `<video>`/`<script>` 블록을 아래 코드로 통째로 교체한다:

   ```html
   <iframe width="720" height="405"
     src="https://www.youtube.com/embed/VIDEO_ID"
     title="Presentation" frameborder="0" allowfullscreen></iframe>
   ```

4. `git push`하면 같은 주소에 바로 반영됨 — 주소는 안 바뀜.

깃허브 쪽엔 영상 자체가 안 올라가고 HTML 몇 줄만 바뀌므로, 파일 크기 제한이 없고 스트리밍도 안정적입니다.
