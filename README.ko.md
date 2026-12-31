# 내 폰 이야기

[English](README.md)

글 파일 하나로 폰 속 이야기를 만들어 내 주소에 올리는 템플릿입니다. 설치할 것이 없고, 브라우저에서 전부 할 수 있습니다. [Phone-Anything](https://github.com/taejs/Phone-Anything)으로 만듭니다.

## 내 주소에 올리기

GitHub 계정이 필요합니다. 무료 계정이면 됩니다.

1. [새 저장소 만들기](https://github.com/new?template_name=Phone-Anything-starter&template_owner=taejs)를 엽니다. 이름을 적고 **Public**을 고른 다음 **Create repository**를 누릅니다. 이름이 주소가 됩니다. `my-story`라고 적으면 `https://내아이디.github.io/my-story/`입니다.
2. 새 저장소에서 **Settings → Pages**로 갑니다. **Source**를 **GitHub Actions**로 바꿉니다.
3. **Code** 탭에서 `story.ko.md`를 열고 연필 모양을 누릅니다. `[1]`, `[2]`, `[3]`이 붙은 곳을 고치고 **Commit changes**를 누릅니다.
4. **Actions** 탭에서 맨 위 줄이 초록색이 될 때까지 기다립니다. 그 줄을 누르면 내 주소가 나옵니다.

저장소를 만든 직후의 첫 실행은 빨간 X로 끝납니다. 아직 2번을 하기 전이기 때문입니다. 그대로 두고 이어서 하면 됩니다.

공개 저장소의 글 파일은 누구나 읽을 수 있습니다. 엔딩도 보입니다.

## 고칠 때

| 하고 싶은 것 | 방법 |
|---|---|
| 글 고치기 | `story.ko.md`를 고치고 Commit. 1~2분 뒤 내 주소에 나옵니다 |
| 그림 바꾸기 | `images` 폴더에서 **Add file → Upload files**. 글 파일의 `picture:`에 새 이름을 적습니다 |
| 색 바꾸기 | 폰 전체는 `theme.json`, 메시지 앱은 `themes/messages.json` |
| 영어판 빼기 | `story.en.md`를 열고 오른쪽 위 **⋯ → Delete file**. 두면 영어 브라우저에서 예제 이야기가 나옵니다 |

Actions에 빨간 X가 뜨면 그 줄을 누르세요. 틀린 줄의 번호와 고치는 법이 나옵니다. 올라가 있던 이야기는 그대로 남아 있습니다.

글 파일에 쓸 수 있는 것은 [형식 문서](https://github.com/taejs/Phone-Anything/blob/main/docs/FORMAT.md)에 모두 있습니다.

실존 인물, 실제 상표, 로그인과 결제 화면은 넣지 마세요. 이유는 [Phone-Anything README](https://github.com/taejs/Phone-Anything/blob/main/README.ko.md#창작-규칙)에 있습니다.

이 템플릿의 글과 그림은 출처를 적지 않고 마음대로 고쳐 써도 됩니다(CC0). 새로 쓴 이야기는 쓴 사람의 것입니다.
