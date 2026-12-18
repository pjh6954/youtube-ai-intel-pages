# YouTube AI Intel 공개 안내 페이지

개인용 YouTube AI Intel 앱의 소개와 개인정보처리방침을 게시하는 GitHub Pages 저장소다. 공개 페이지는 앱 사용 목적과 데이터 접근 범위를 설명한다. 영상 수집과 요약을 실행하는 앱은 별도의 저장소에서 관리한다.

- [공개 소개](https://pjh6954.github.io/youtube-ai-intel-pages/)
- [공개 개인정보처리방침](https://pjh6954.github.io/youtube-ai-intel-pages/privacy.html)

## 페이지 구성

| 파일 | 역할 |
|---|---|
| [index.html](index.html) | 도구의 용도와 사용 대상을 한국어와 영어로 소개하고 개인정보처리방침을 연결한다. |
| [privacy.html](privacy.html) | 접근 권한, 사용하는 항목, 보관 위치, 제3자 제공 여부와 권한 취소 방법을 한국어와 영어로 설명한다. |

## 제공 방식

GitHub Pages는 두 HTML 파일을 정적 문서로 제공한다. 스타일은 각 파일에 포함돼 있고, 별도 빌드나 서버 처리가 필요 없다. Google 로그인과 YouTube 읽기 권한은 실제 로컬 앱에서 처리하며 이 안내 페이지에는 로그인 처리 코드나 토큰 저장 기능이 없다.

## 로컬 확인

```bash
python -m http.server 8080 --bind 127.0.0.1
```

`http://127.0.0.1:8080`에서 소개를 연 뒤 개인정보처리방침 링크와 홈 링크가 서로 연결되는지 확인한다. 문구를 바꿀 때는 두 언어의 데이터 범위와 권한 설명을 함께 확인한다.
