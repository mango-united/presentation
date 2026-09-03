# 영상 업로드 위치

이 폴더에 **`presentation.mp4`** 라는 파일명으로 영상을 넣고 git push하면
https://mango-united.github.io/presentation/ 에서 자동으로 재생됩니다.

`index.html`이 이미 이 경로(`videos/presentation.mp4`)를 참조하도록 연결되어
있어서, 파일만 추가하면 별도 코드 수정 없이 바로 작동합니다. 파일이 아직
없으면 페이지는 지금처럼 "Coming soon"을 보여줍니다.

주의: GitHub는 100MB 넘는 파일은 업로드 자체가 막히고 50MB부터 경고가 뜹니다.
큰 영상은 저장소 루트의 `README.md`에 적힌 "방법 B"(유튜브 업로드 + 임베드)를
쓰세요.
