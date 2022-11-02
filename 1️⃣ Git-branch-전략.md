### 👉  Git-flow 적용

`main` - `develop` - `feature` - …

- main 브랜치에는 한 스프린트가 끝난 후에만 merge한다.
- 기본적으로 develop 브랜치를 default branch로 취급한다.  


더 자세한 내용은 블로그를 참고하세요.
[우린 Git-flow를 사용하고 있어요 | 우아한형제들 기술블로그](https://techblog.woowahan.com/2553/)  

<br>

### 👉  Branch Naming Rule

이슈 추적을 사용한다면 이와 같은 형식을 따른다.  

`feature/{issue-number}-{feature-name}` 

ex) `feature/1-init-project`, `feature/2-build-gradle-script-write`

- 모든 브랜치 네임은 영어 소문자로 작성한다.
- 브랜치의 이름에 띄어쓰기가 필요한 경우에는 `-(하이픈)`을 사용하여 구분한다.
- 단어 축약을 지양한다.