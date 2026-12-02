# 세 대륙 자전거 지도

진쓰레블(Jin's Travel)의 자전거 세계여행 경로를 한 장의 지도로 그린 페이지입니다.

- 한국·아메리카 (2024.4 ~ 2026.10): 스트라바 GPX 353개 · 30,951km (스트라바 기준)
- 유럽·모로코 (2022.3 ~ 2023.9): 유튜브 영상 설명란의 날짜·도시를 이어 만든 **추정 경로** 164편 · 약 23,200km (본인 발표)
- 백두대간 마루금: 주요 고개를 이은 대략적인 선

## GitHub Pages로 올리기

1. GitHub에서 새 저장소를 만듭니다 (예: `ride-map`, Public).
2. 이 폴더의 파일을 모두 올립니다: `index.html`, `tracks.json`, `world.json`, `lib/`, `.nojekyll`, `README.md`
   - 웹에서 올릴 때는 저장소 화면의 **Add file → Upload files**에 폴더째 끌어다 놓으면 됩니다.
   - 명령줄이라면:
     ```bash
     git init && git add . && git commit -m "ride map"
     git branch -M main
     git remote add origin https://github.com/<아이디>/ride-map.git
     git push -u origin main
     ```
3. 저장소 **Settings → Pages → Build and deployment**에서 Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)`로 저장합니다.
4. 1~2분 뒤 `https://<아이디>.github.io/ride-map/` 에서 지도가 열립니다.

## 로컬에서 열어 보기

`index.html`을 파일로 바로 열면 브라우저가 `tracks.json`을 불러오지 못합니다. 이 폴더에서 간단한 서버를 띄워 열어 주세요.

```bash
python -m http.server 8000
# 브라우저에서 http://localhost:8000
```

## 파일 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 화면과 지도 그리기 코드 (D3 + Canvas) |
| `tracks.json` | 경로 데이터 (단순화한 좌표, 날짜, 이름, 거리, 나라, 추정 여부) |
| `world.json` | 국경선 (Natural Earth 1:50m, world-atlas) |
| `lib/` | d3 7.8.5, topojson-client 3.1.0 (외부 CDN 없이 동작하도록 포함) |

## 주의

- 유럽 경로는 실제 GPS 기록이 아니라 추정입니다. 실제 달린 길과 다를 수 있습니다.
- 다른 사람의 실제 이동 경로이므로 공개 전에 당사자 동의를 받는 것을 권합니다.
