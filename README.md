# 개묘한여행 소개 페이지

이루미(고양이·아내)와 신몽이(강아지·남편)의 유튜브 채널 소개 페이지입니다.
파일 하나로 끝나는 구조라, 인터넷에 올리면 바로 주소가 생깁니다.

## 폴더 안에 뭐가 있나요

| 파일 | 설명 |
|---|---|
| `index.html` | 페이지 본체. 사진·폰트가 모두 안에 들어 있어서 이 파일 하나만 있어도 열립니다. |
| `og-image.jpg` | 카카오톡·SNS에 링크를 붙였을 때 뜨는 미리보기 그림 |
| `.nojekyll` | 깃허브가 파일을 임의로 건드리지 않게 막아주는 빈 파일 (지우지 마세요) |
| `README.md` | 지금 보고 계신 안내문 |

## 깃허브에 올리는 방법 (웹에서만, 5분)

1. [github.com](https://github.com) 로그인 → 오른쪽 위 **+** → **New repository**
2. Repository name에 `gaemyo` 입력 → **Public** 선택 → **Create repository**
3. 만들어진 화면에서 **uploading an existing file** 클릭
4. 이 폴더 안의 **네 개 파일을 전부** 드래그해서 올리고 아래 **Commit changes** 클릭
5. 위쪽 **Settings** → 왼쪽 메뉴 **Pages** → Source를 **Deploy from a branch**, Branch를 **main / (root)** 으로 두고 **Save**
6. 1~2분 뒤 새로고침하면 주소가 나옵니다

```
https://내아이디.github.io/gaemyo/
```

이 주소를 유튜브 채널의 **링크** 항목이나 인스타 프로필에 넣으면 됩니다.

## 올린 뒤에 하면 좋은 것

카카오톡 공유 카드를 정확하게 띄우려면 `index.html`을 열어 아래 한 줄을 찾고

```html
<meta property="og:image" content="og-image.jpg">
```

주소를 전체 주소로 바꿔주세요.

```html
<meta property="og:image" content="https://내아이디.github.io/gaemyo/og-image.jpg">
```

깃허브 화면에서 `index.html`을 클릭 → 연필 아이콘 → 수정 → Commit 하면 됩니다.

## 내용을 고치고 싶을 때

`index.html`을 메모장이나 깃허브 편집기로 열어서 글자를 바꾸면 됩니다. 자주 고칠 만한 곳은 이렇습니다.

- 캐릭터 소개 문구: `<li>계획과 검색의 달인</li>` 처럼 생긴 줄들
- 대사: `“여보, 이번엔 여기 어때?”`
- 사진 밑 문구: `여행지의 어느 아침 ☀️`, `그리고 부부의 일상 🌙`
- 버튼이 연결되는 유튜브 주소: `<a class="cta" href="...">`

### 새 영상으로 바꾸기

페이지 가운데에 첫 쇼츠가 들어가 있습니다. 다른 영상으로 바꾸려면 `index.html`에서 `R9L_49wolYY` 를 찾아(두 군데 있습니다) 새 영상의 아이디로 바꾸면 됩니다.

```
https://www.youtube.com/shorts/여기가아이디
```

사진 교체는 조금 번거롭습니다. 사진이 파일 안에 글자 코드로 들어가 있어서, 바꾸려면 새 사진을 주시면 제가 다시 만들어 드리는 편이 빠릅니다.

## 참고

- 사용 폰트: Dongle, Jua, Gaegu (모두 SIL Open Font License, 상업적 사용 가능)
- 캐릭터 이미지 저작권: 개묘한여행
