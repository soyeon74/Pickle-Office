# 김대리 비서실 🏢

소연님 전용 인터랙티브 비서실 대시보드 (PWA).

- 우드톤 / 핑크톤 테마 전환 (선택은 기기에 저장)
- 오피스 맵 위 6개 방 핀 · 하단 탭과 연동
- 방별 체크리스트 (완료 표시는 브라우저에 저장)
- 홈 화면에 추가하면 앱처럼 전체 화면으로 실행

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 본체 (단일 페이지) |
| `manifest.json` | PWA 매니페스트 |
| `sw.js` | 오프라인 캐시 (network-first) |
| `office-map.jpg` | 오피스 맵 일러스트 |
| `icon-512.png`, `icon-192.png` | 앱 아이콘 |

## 실행

GitHub Pages: <https://soyeon74.github.io/Pickle-Office/>

배포는 `gh-pages` 브랜치에서 이뤄집니다(Pages 소스: gh-pages / root).
`main`을 수정한 뒤에는 `git push origin main:gh-pages` 로 배포 브랜치도 함께 갱신해야 사이트에 반영됩니다.

개인정보(이메일·전화번호·카드·주문번호·주소)는 이 저장소에 포함하지 않습니다.
