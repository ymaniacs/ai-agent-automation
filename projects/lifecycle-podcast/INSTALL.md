# lifecycle.kr 팟캐스트 메뉴 설치 메모

준비된 파일: `podcast.html` (이 폴더)

## 설치 (GitHub + Netlify 정적 사이트 기준, 관리 담당 민미새)
1. `podcast.html`을 사이트 저장소 루트(배포 루트)에 그대로 넣는다.
2. 메인 페이지 상단 메뉴에 아래 항목을 추가한다.

```html
<a href="/podcast.html">Podcast 팟캐스트</a>
```

3. 배포 후 https://lifecycle.kr/podcast.html 에서 플레이어 재생 확인.

## 왜 이 방식인가
- 기존 섹션 코드(`~/workspace/your_files/lifecycle-podcast-section.txt`)는 RSS를 브라우저에서
  직접 불러오는데, 직접 요청에서 403이 확인돼 목록이 안 뜰 수 있음 (2026-12-13 기록).
- 이 페이지는 Spotify 임베드 플레이어를 써서 그 문제 없이 바로 재생됨.
- 단, Spotify는 RSS 자동 연동이 아니라 에피소드를 따로 올려야 하므로,
  RSS에만 올라간 최신 화는 Spotify 반영 전까지 플레이어에 없을 수 있음.
  그래서 RSS 구독 버튼을 함께 둠.
