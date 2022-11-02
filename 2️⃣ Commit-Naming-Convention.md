### 👉  Commit Rule
- Commit 내용 마지막에는 이슈넘버를 등록해준다. `(#issue-number)`
    - 커밋 메세지와 이슈번호 사이에는 띄어쓰기를 넣는다.  

- 커밋 메세지 내용은 기본적으로 한글로 쓴다. (Info.plist 같은 고유명사 제외)
- 커밋 타입은 대문자로 시작한다.  

`[Fix] 버그, 오류 해결 (#3)`  
`[Chore] 코드 수정, 내부 파일 수정 - 세팅 파일 수정 (#8)`

<br>

### 👉  Commit Message
<!DOCTYPE html><div class="markdown-body" style="box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; line-height: 1.5; word-wrap: break-word;">

Commit Type | 설명 | 사용 예시 
-- | -- | -- 
Feat | 새로운 기능 추가, 구현 |   
Add | 부수적인 코드 추가, 수정 | 라이브러리 추가, 새로운 View 생성   
Del | 코드 삭제 |
Fix | 버그 수정 |   
Docs | 리드미나 위키 등의 문서 개정 |   
Style | 단순 오타 등 코드에 영향을 주지 않는 내용 수정 | 변수명 변경 혹은 오타수정, 공백 수정
Comment | 주석 추가, 수정, 삭제 |  
Design | UI, 스타일 관련 수정 및 파일 추가 등 | 화면을 그릴 때, layout의 조정이 있을 때
Resource | Asset 파일 (이미지, 아이콘 등) 및 데이터 파일 추가 | Json 파일 추가
Refactor | 코드 리팩토링 |   
Rename | 파일명 수정 및 파일을 옮겼을 경우 |
Remove | 파일을 삭제했을 경우 | 필요없는 기존파일 ViewController 삭제 
Chore | src 또는 테스트 파일을 수정하지 않는 기타 변경사항 | Info.plist 수정
Setting | 프로젝트 세팅 관련 | 폴더링, Github Action 등등
!HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우 | 

</div><div id="wiki-footer" class="mt-5 mb-0 wiki-footer gollum-markdown-content" style="box-sizing: border-box; margin-bottom: 0px !important; margin-top: 32px !important;"><div class="Box Box--condensed color-bg-subtle color-shadow-small" style="box-sizing: border-box; background-color: var(--color-canvas-subtle) !important; border-color: var(--color-border-default); border-style: solid; border-width: 1px; border-radius: 6px; line-height: 1.25; box-shadow: var(--color-shadow-small) !important; caret-color: rgb(201, 209, 217); color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 14.000000953674316px; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><div class="Box-body  markdown-body" style="box-sizing: border-box; padding: 8px 16px; border-bottom: 1px solid var(--color-border-default); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 12px; line-height: 1.5; word-wrap: break-word; margin-bottom: -1px; border-bottom-right-radius: 6px; border-bottom-left-radius: 6px;"></p></div></div><br class="Apple-interchange-newline">