# 짬짬이 그림책 — 발행 저장소

주소: https://shway81-droid.github.io/jjam-picturebook/

이 저장소는 **발행만** 합니다. 소스는 [shway81-droid/jjam-classroom](https://github.com/shway81-droid/jjam-classroom) 의 `picturebook/` 폴더입니다.
여기서 고쳐 봐야 다음 발행이 소스 내용으로 덮어씁니다.

- Pages Source = **GitHub Actions** (`.github/workflows/publish.yml` → `actions/deploy-pages`). "Deploy from a branch" 로 바꾸지 마세요(2026-09-30 사고).
- jjam-classroom 에서 `picturebook/` 이 바뀌어 main 에 머지되면 발행 신호(`repository_dispatch: classroom-published`)를 받아 몇 분 안에 발행합니다.
- 하루 한 번(KST 05:05) 안전망으로 다시 확인하고, 상류가 그대로면 건너뜁니다.
