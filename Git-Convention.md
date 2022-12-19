# Git Convention

## ☑️ 전체 프로세스

1. 구현할 사항 issue로 등록
2. issue 분담 후, issue number를 사용해 브랜치 생성
3. 해당 브랜치에서 작업
4. 작업 완료 후 pull request 올리기
5. 코드 리뷰 후 develop에 merge
6. merge된 브랜치는 삭제

**Issue 올리기**

1. Issue Naming Rule에 따라 제목 지정
2. 상세 설명 작성 및 to do list 작성
3. Label 설정
4. Projects와 Milestone 지정, Project Status To do로 설정
5. Issue 분담 완료 후 Assignee 지정
6. 작업 시작할 때 Project Status In Progress로 바꾸기

**Pull Request 올리기**

1. Issue 작업 완료 후 develop에 merge하기 위한 Pull Request 생성
2. 리뷰어가 잘 이해할 수 있도록 설명 작성
3. Label 설정
4. 코드 리뷰 받고, 반영하기. 반영했을 때는 반영한 커밋 링크와 함께 답글로 알릴 것.
5. 리뷰어의 approve가 완료되면 pull request를 올린 본인이 merge

<br>

## ☑️ Issue Naming Rule

`[<PREFIX>] <Description>` 의 양식을 준수하되, Prefix는 협업하며 맞춰가기로 한다. 또한 Prefix는 대문자를 사용한다.

**카테고리 목록**

- `[BUG]` : 버그
- `[ADD]` : View 생성, 부수적인 코드 추가, 라이브러리 추가
- `[FEAT]` : 새로운 기능 구현
- `[SETTING]` : Base Code Setting, Github Setting
- `[DOCS]` : README나 WIKI 등의 문서 수정
- `[CHORE]` : 코드 수정, 내부 파일 수정

**예시**

```
[FEAT] 회원가입 구현
[DEBUG] MainActivity 버그 수정
[STYLE] 폰트 변경
```

<br>

## ☑️ Issue & Pull Request Label

| ⚙️ Setting | 프로젝트 세팅 |
| --- | --- |
| 🧪 experiment | 무언가 실험을 진행한다 |
| 🛠 Chore | 크진 않지만 무언가를 수정했다 |
| 🐞 Bugfix | Something isn't working |
| 🌏 Deploy | 배포 관련 |
| 📃 Docs | 문서 작성 및 수정 |
| ✨ Feature | 새로운 기능을 추가했다 |
| 📁 Database | 데이터베이스 관련 코드 |
| 📡 Api | API 관련 코드 |

<br>

## ☑️ Branch Naming Rule

Branch를 생성하기 전 Issue를 먼저 작성한다. Issue 작성 후 생성되는 번호와 Issue의 간략한 설명 등을 조합하여 Branch의 이름을 결정한다. `<Prefix>/<Issue_Number>-<Description>` 의 양식을 따른다

**예시**

```
main
develop
**feature/10-sign-up**
release/v1.0.0    
hotfix/11-main-activty-bug
```

**Branch 구분**

- `main` : 배포 가능한 상태의 버전
- `develop` : feature 브랜치에서 구현된 기능들이 merge될 브랜치
- `feature` : 기능을 개발하는 브랜치, 이슈별/작업별로 브랜치를 생성하여 기능을 개발한다
- `release` : 릴리즈를 준비하는 브랜치, 릴리즈 직전 QA 기간에 사용한다
- `hotfix` : 버그를 수정하는 브랜치
- `chore` : 간단한 코드 변경을 위한 브랜치
- `refactor` : 리팩토링을 위한 브랜치
- `test` : 테스트를 진행하는 브랜치

<br>

## ☑️ Code Review

다른 의견 제안, 모르는 것 질문, 꼭 바꿔야 하는 부분 지적 등 다양하고 활발한 코드리뷰를 지향한다.

[코드 리뷰 in 뱅크샐러드 개발 문화 | 뱅크샐러드](https://blog.banksalad.com/tech/banksalad-code-review-culture/#:~:text=%EC%BD%94%EB%93%9C%20%EB%A6%AC%EB%B7%B0%EB%9E%80%20%EA%B0%9C%EB%B0%9C%EC%9E%90%EA%B0%80,%EC%9D%84%20%EB%B0%9C%EA%B2%AC%ED%95%A0%20%EC%88%98%EB%8F%84%20%EC%9E%88%EC%8A%B5%EB%8B%88%EB%8B%A4)

- **P1: 꼭 반영해주세요 (Request changes)**
    
    리뷰어는 PR의 내용이 서비스에 중대한 오류를 발생할 수 있는 가능성을 잠재하고 있는 등 중대한 코드 수정이 반드시 필요하다고 판단되는 경우, P1 태그를 통해 리뷰 요청자에게 수정을 요청합니다. 리뷰 요청자는 p1 태그에 대해 리뷰어의 요청을 반영하거나, 반영할 수 없는 합리적인 의견을 통해 리뷰어를 설득할 수 있어야 합니다.
    
- **P2: 적극적으로 고려해주세요 (Request changes)**
    
    작성자는 P2에 대해 수용하거나 만약 수용할 수 없는 상황이라면 적합한 의견을 들어 토론할 것을 권장합니다.
    
- **P3: 웬만하면 반영해 주세요 (Comment)**
    
    작성자는 P3에 대해 수용하거나 만약 수용할 수 없는 상황이라면 반영할 수 없는 이유를 들어 설명하거나 다음에 반영할 계획을 명시적으로(JIRA 티켓 등으로) 표현할 것을 권장합니다. Request changes 가 아닌 Comment 와 함께 사용됩니다.
    
- **P4: 반영해도 좋고 넘어가도 좋습니다 (Approve)**
    
    작성자는 P4에 대해서는 아무런 의견을 달지 않고 무시해도 괜찮습니다. 해당 의견을 반영하는 게 좋을지 고민해 보는 정도면 충분합니다.
    
- **P5: 그냥 사소한 의견입니다 (Approve)**
    
    작성자는 P5에 대해 아무런 의견을 달지 않고 무시해도 괜찮습니다.
    

**예시**

```markdown
p1;
값 재할당이 일어나지 않는 것 같습니다. let이 아닌 const 사용 부탁드립니다!
```

<br>

## ☑️ Commit Convention

```
**[카테고리 목록] 설명(#이슈번호)**

[ADD] MainViewUI 생성(#1)
[FEAT] Calendar 날짜 변경 기능 추가(#15)
[ADD] NSObject Extension 추가 (#27)
```

**카테고리 목록**

- `[FIX]` : 버그, 오류 해결
- `[CHORE]` : 코드 수정, 내부 파일 수정
- `[ADD]` : Feat 이외의 부수적인 코드 추가, 라이브러리 추가, 새로운 View 생성
- `[FEAT]` : 새로운 기능 구현
- `[DOCS]` : README나 WIKI 등의 문서 개정
- `[SETTING]` : Base Code Setting, Github Setting
