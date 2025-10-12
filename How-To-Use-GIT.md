
GIT 을 쓰는 데에 도움이 될만한 방법을 정리합니다.


## GIT ISSUE 에 대하여
### GIT의 기본 개념
GIT 에서의 ISSUE = 게시글, 일감 이런 용도라고 생각하면 됩니다.
기능의 변경사항 추적과 일정 관리가 더 수월해집니다. 히스토리 파악하기도 좋음 !

### 사용방법
1. 새 게시글을 만든다 ! 간단합니다. New Issue를 누릅니다
2. 우측에 작업자, 라벨들을 달고 내용을 채우고 Issue를 생성합니다
<img width="411" height="455" alt="image" src="https://github.com/user-attachments/assets/4bc9abd0-1fcb-4e3c-b2b3-b9348d1070a4" />

3. 게시글 우측에서 프로젝트에서 해당 일정의 진행여부와 공수를 적습니다 (Project 탭에서 따로 확인 가능합니다)
<img width="410" height="390" alt="image" src="https://github.com/user-attachments/assets/a08cfcae-31f3-421c-99df-aa1ef8d80a26" />

- Create Sub Issue 를 통해 세부 이슈를 추가로 생성할 수 있습니다.
- 이후 파일을 push 하는 경우, Submit 타이틀에 이슈 번호를 적으면 자동으로 연결됩니다
- 이후 PR을 하는 경우, 이슈에 브랜치를 연결하면 PR 될 때 자동으로 이슈가 종료됩니다

4. 이슈가 마무리 되었으면 Close Issue로 이슈를 종료합니다.


***

## GIT Branch에 대하여
- Git 의 가장 큰 장점이자 어려움인 브랜치
- 이슈마다 브랜치를 만들어서 관리하는 것이 가장 좋습니다

## GIT PUSH 에 대하여
- GitHub Desktop 등의 앱을 사용하면 간단하게 Git에 파일을 올릴 수 있습니다.
<img width="1056" height="357" alt="image" src="https://github.com/user-attachments/assets/1938eaf1-52e3-4618-9f03-0cb0bd172e46" />

- 로컬에 지정한 git repository 폴더에 대해 자동으로 변경사항이 추적되며, 원하는 파일을 선택해서 원격 공유 repository에 push 해주면 됩니다. 


이 외에 필요한 내용이 있으면 채워넣어주세요
