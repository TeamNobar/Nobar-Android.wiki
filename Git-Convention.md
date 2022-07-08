# Branch Strategy
### Git Flow

기본적으로 Git Flow 전략을 이용한다. Fork한 후 나의 repository에서 작업하고 구현 후 원본 repository에 pr을 날린다.
작업 시작 시 선행되어야 할 작업은 다음과 같다.

```
1. Issue를 생성한다.
2. feature Branch를 생성한다.
3. Add - Commit - Push - Pull Request 의 과정을 거친다.
4. Pull Request가 작성되면 작성자 이외의 다른 팀원이 Code Review를 한다.
5. Code Review가 완료되면 Pull Request 작성자가 develop Branch로 merge 한다.
6. merge된 작업이 있을 경우, 다른 브랜치에서 작업을 진행 중이던 개발자는 본인의 브랜치로 merge된 작업을 Pull 받아온다.
7. 종료된 Issue와 Pull Request의 Label과 Project를 관리한다.
```

## Git Branch

### **Branch Naming Rule**

Branch를 생성하기 전 Issue를 먼저 작성한다.

 Issue 작성 후 생성되는 번호와 Issue의 간략한 설명 등을 조합하여 Branch의 이름을 결정한다. `<Prefix>/<Issue_Number>-<Description>` 의 양식을 따른다.

- `main` : 개발이 완료된 산출물이 저장될 공간
- `develop` : feature 브랜치에서 구현된 기능들이 merge될 브랜치
- `feature` : 기능을 개발하는 브랜치, 이슈별/작업별로 브랜치를 생성하여 기능을 개발한다
- `layout` :  xml 파일을 작성하는 경우 사용한다.
- `bugFix` : 에러를 수정할 경우 사용한다.
- `refactor` : 코드를 전체적으로 refactoring하는 경우 사용한다.
- `revise` : 단순하게 코드를 수정한 경우 사용한다.
- `release` : 릴리즈를 준비하는 브랜치, 릴리즈 직전 QA 기간에 사용한다.

## Commit Message

- [BUGFIX] : 오류 수정시에 사용
- [LAYOUT] : xml파일 수정 및 생성한 경우 사용
- [FEAT] : 새로운 기능 구현
- [REVISE] : 단순 코드 수정이 있는 경우 사용
- [REFACTOR] : 코드 refactoring하는 경우
- [CHORE] : 그 이외의 잡일/ 버전 코드 수정, 패키지 구조 변경, 파일 이동, 가독성이나 변수명, reformat 등 

## Code Review
fork한 repository에서 작업한 후 Create Pull Request를 원본 repository에 요청한다. 
서로 code Review 후 merge한다.

## WIKI
Project Rule, Coding Convention, 회의록 등에 관한 내용은 WIKI에서 작성한다.