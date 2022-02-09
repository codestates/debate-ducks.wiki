# Convention

### Case
| Type | Case |
| --- | --- |
| 컴포넌트 | PascalCase |
| 변수 | camelCase(명사) *배열: -(e)s, listOf- |
| 함수 | camelCase(동사) |
| 상수 | UPPER_DELIMITER_CASE |
| 패키지, 모듈 | lowercase |
| Class(CSS) | kebab-case, B__E(요소)—M(속성) |
| 테이블 | PascalCase |
| 컬럼 | snake_case |

### Prefixes
| Prefixes | Description |
| --- | --- |
| is | Boolean 값 |
| prev / next | 이전 / 이후 |
| min / max | 최소 / 최대 |
| init | 초기값 할당 |
| set | 값 할당 |
| get | 값 취득 |
| create | 레코드 추가 |
| update | 컬럼 내용 수정 |
| delete | 레코드 삭제 |

### Prettier
```json
{
  "arrowParens": "always",
  "bracketSpacing": true,
  "htmlWhitespaceSensitivity": "css",
  "insertPragma": false,
  "jsxBracketSameLine": false,
  "jsxSingleQuote": false,
  "printWidth": 200,
  "proseWrap": "preserve",
  "quoteProps": "as-needed",
  "requirePragma": false,
  "semi": true,
  "singleQuote": false,
  "tabWidth": 2,
  "trailingComma": "all",
  "useTabs": false,
  "vueIndentScriptAndStyle": false
}
```

### Module Version

| node | v16.13.0 |
| --- | --- |
| npm | v8.1.0 |

### Etc.
- var 사용 금지, const는 재할당 불가한 변수, let은 재할당 가능한 변수
- 함수명(기명) 컴포넌트 사용

# Git

### Git Rule
 - dev에서 브랜치 생성
 - feature 브랜치(branch)에서 작업, hotfix
 - dev와 main에 직접 푸시 X / 풀 리퀘스트 O
 - 병합 후, 로컬과 원격에 있는 feature 브랜치 삭제
 - feature 브랜치의 빌드 검사 / 코드 스타일 체크 등 모든 테스트 통과 검증 후 Pull Request
 - .gitIgnore 사용

### Git Message Rule
- 제목은 한글, 명사로만 작성(파일 이름은 영어)
- 본문은 한글로 작성(파일 이름은 영어), 50자 넘어가지 않기.
- 줄 바꿈을 통해서 제목과 본문을 구분
- 본문이 여러 줄 일 때는 "-" 로 구분
- 본문 내용은 "어떻게" 보다는 "무엇을", "왜"를 설명
- 왠만하면 한줄로, 부가설명이 필요하면 첫째 줄 제목, 둘째 줄 부연설명
- 커밋 타입을 [ ] 안에 넣고 한칸 띄워서 제목 작성
- Template
  ```bash
  [Type] Title
  
  Content
  # ----------
  # Type list
  # [Add] 파일 및 기본 기능 추가
  # [Update] 기능 추가
  # [Fix] 기능 수정
  # [Modify] 변수명 등 사소한 수정
  # [Remove] 파일 혹은 기능 삭제
  # [Style] CSS 관련 작업
  # [Docs] 문서 관련 작업
  # [Test] 테스트 관련 작업
  # ----------
  # 제목은 명령문으로 작성
  # 제목 끝에 마침표(.) 금지
  # 본문 내용이 여러 줄일 때는 "-"로 구분
  # 본문 내용은 "어떻게" 보다는 "무엇을", "왜"를 설명
  # ----------
  ```

### PR Rule
- 코드 컨벤션을 잘 지켜주세요. 컨벤션 오류로 인한 불필요한 코멘트는 시간 낭비이기 때문에 지양하는 것이 좋습니다.

- 리뷰 가이드라인을 잘 작성해 주세요. 모든 코드 변경사항에는 의도가 필요합니다. 의도치 않게 변경된 부분이 있다면 되돌려 놓아야 하고, 줄바꿈과 같이 아주 단순한 변경사항이라도 그 부분을 리뷰어가 볼 필요가 없다면 “Just line change” 와 같은 코멘트를 달아 명시하여 리뷰 시간을 줄여줄 수 있을 것입니다. 또는 사용된 라이브러리 업데이트가 포함되었다면 해당 라이브러리의 릴리즈 노트 링크나 스크린샷을 첨부하는 것도 좋은 방법입니다.

- 작업중, 리뷰 가능 여부를 잘 명시해 주세요. 아직 코드를 작성 중일 때에는 [WiP] (Work in Progress) 를 타이틀 앞에 추가하고, 만약 작업이 끝났으면 이를 제거하고 review-needed 태그를 설정할 수 있습니다. 한 번 작업을 마쳤다고 끝난 것이 아니기 때문에 리뷰를 반영하는 중에도 이 과정을 반복하여 명시해 주세요.

# PR

> _**아래의 PR 형식에 대한 예시는 참고용일 뿐이며, 각 부분에 git commit message와 대응되는 부분들은 commit message rule을 따라주세요**_

### PR 제목
```
Title : [Client || Server || Deploy] / title contents / #88
```
### PR 본문
```
#### 반영 브랜치
ex) feat/login -> dev

#### 변경 사항
ex) 로그인 시, 구글 소셜 로그인 기능을 추가했습니다.

#### 테스트 결과
ex) 베이스 브랜치에 포함되기 위한 코드는 모두 정상적으로 동작해야 합니다. 결과물에 대한 스크린샷, GIF, 혹은 라이브 데모가 가능하도록 샘플API를 첨부할 수도 있습니다.
```

- 이슈번호나 테스트 결과등 기재가 되어있지 않은 경우 등에 한해서 생략가능

### Branch

| Type | Pattern | Description |
| --- | --- | --- | 
| main | main | 프로덕션 스냅샷 가장 최신에 배포 된 버전 |
| dev | dev | 릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정 |
| feature | feature/이슈번호-이름 ex)feature/1-branch-name | dev에 병합 | 
| hotfix | hotfix/이슈번호, ex)hotfix/#911 | main에 병합 |

![](https://user-images.githubusercontent.com/61301574/131607944-412f6d1e-b851-4d0a-9e2b-2eff09bc9e5e.jpeg)