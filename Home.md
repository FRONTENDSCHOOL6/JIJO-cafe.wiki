## 프로젝트 소개
메가 커피 사이트를 베이스로한 JIJO COFFEE 사이트 입니다 👉
[프로젝트 기획 발표 PPT](https://www.canva.com/design/DAFtcjzh-Dc/qE9iRoUMbkgWTtibdualQQ/edit?utm_content=DAFtcjzh-Dc&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

### label 추가

```jsx
➕ add
파일, 폴더, 코드 추가 시

⚙️ chore
프로그램 세팅과 관련된 커밋

🎨 css
CSS 관련
💨 tailwind
커밋 시 css와 관련된 코드가 주일때

🗑️ delete
파일, 폴더, 코드 삭제 시 커밋

🌎 deploy
배포 관련 커밋

🤝 discussed
협의 내용 작성 시 커밋

📄 docs
작성해 놓은 문서가 변경되거나 새로 추가 되었을때

✨ feat
새로운 기능 구현·개선 사항 관련 내용

🛠️ fix
버그 수정시

📢 help
도움이 필요할 시

🛼 javascript
JS 관련

💙 react
react 관련

✏️ modify
파일, 폴더, 코드 수정 시

👀 refactor
코드가 내부적으로 작동하는 방식을 변경할 시

```



### PR 템플릿

```jsx
<!---- 변경 사항 및 관련 이슈에 대해 간단하게 작성해주세요. 어떻게보다 무엇을 왜 수정했는지 설명해주세요. -->
## 개요

<!---- Resolves: #(Isuue Number) -->

## PR 유형
어떤 변경 사항이 있나요?

- [ ] 새로운 기능 추가
- [ ] 버그 수정
- [ ] CSS 등 사용자 UI 디자인 변경
- [ ] 코드에 영향을 주지 않는 변경사항(오타 수정, 탭 사이즈 변경, 변수명 변경)
- [ ] 코드 리팩토링
- [ ] 주석 추가 및 수정
- [ ] 문서 수정
- [ ] 테스트 추가, 테스트 리팩토링
- [ ] 빌드 부분 혹은 패키지 매니저 수정
- [ ] 파일 혹은 폴더명 수정
- [ ] 파일 혹은 폴더 삭제

## PR Checklist
PR이 다음 요구 사항을 충족하는지 확인하세요.

- [ ] 커밋 메시지 컨벤션에 맞게 작성했습니다.Commit message convention 참고 
- [ ] 변경 사항에 대한 테스트를 했습니다.(버그 수정/기능에 대한 테스트)
```



### 커밋 컨벤션

- 제목은 명령문으로, 과거형 ❌
- 제목 끝에 마침표 ❌
- 제목 첫 글자는 대문자
- 커멧 메시지 `**:**` 앞과 뒤에 띄어쓰기하기
- 최대한 팀원들이 이해하기 쉽게 🥰
    
    ```jsx
    - ✅ add : 파일 및 폴더 추가 시 커밋 메시지
    - 🐛 bug : 버그 및 에러에 관한 커밋 메시지
    - 💚 CSS : CSS 코드 작성에 관한 커밋 메시지
    - 🔥 remove: 코드나 파일 삭제에 관련된 커밋 메시지
    - 🚀 discuss : 논의 사항에 관한 커밋 메시지
    - 📝 docs : 문서화에 관련된 커밋 메시지
    - ✨ feat : 새로운 기능 추가에 관련된 커밋 메시지
    - 🚨 help : 도움 요청에 관련된 커밋 메시지
    - 💛 JS : 자바스크립트에 연관된 커밋 메시지
    - 💙 react : react와 연관된 커밋 메시지
    - 🦁 modify : 파일, 폴더, 코드 수정 시 커밋 메시지
    - ♻️ refactor : 코드 고도화에 관련된 커밋 메시지
    - 🔒 setting : 세팅 관련된 커밋 메시지
    - 🌠 core : 프로그램 세팅과 관련된 커밋 메시지
    ```
    

### 코딩 컨벤션

<aside>
🥕 **네이밍 컨벤션**

</aside>

**폴더 네이밍은 소문자로만 구성되어야 한다**

- `lib/dom`, `js/common`

**파일 네이밍은 카멜케이스로만 구성되어야 한다**

- `typeOf.js`,`bindEvent.js`

**이미지 파일들은 `해당브랜치명`과 + `스네이크케이스`로만 구성되어야 한다**

- `main_image`, `category_image`

<aside>
🥕 **클래스 네이밍컨벤션**

</aside>

**HTML/CSS 파일 내에서 클래스명은 케밥케이스로 구성되어야 한다**

- `kebab-case`

<aside>
🥕 **Javascript 네이밍 컨벤션**

</aside>

**함수 정의**

- 익명 함수(`anonymous function`)는 화살표 함수로(`arrow function`), 이름 있는 함수(`named function`)는 `function` 키워드로 정의
- 이벤트 리스너 관련 함수는 (`handle~`)로 구성되어야 한다
- 어떤 값을 가져오는 것과 관련된 함수는 (`get~`)로 구성되어야 한다
- 어떤 값을 세팅하는 것과 관련된 함수는 (`set~`)로 구성되어야 한다
- 함수 선언 및 할당시 화살표 함수를 기본으로 한다

**Boolean**

- `Boolean`값은 전부 `is~`으로 구성되어야 한다

```jsx
**네이밍 컨벤션**

폴더 네이밍은 소문자로만 구성되어야 한다

**-** `lib/dom`, `js/common`

****파일 네이밍은 카멜케이스로만 구성되어야 한다

**-** `typeOf.js`,`bindEvent.js`

****이미지 파일들은 `해당브랜치명`과 + `스네이크케이스`로만 구성되어야 한다

**-** `main_image`, `category_image`

**Javascript 네이밍 컨벤션**

함수 정의

****- 익명 함수(`anonymous function`)는 화살표 함수로(`arrow function`), 이름 있는 함수(`named function`)는 `function` 키워드로 정의
- 이벤트 리스너 관련 함수는 (`handle~`)로 구성되어야 한다
- 어떤 값을 가져오는 것과 관련된 함수는 (`get~`)로 구성되어야 한다
- 어떤 값을 세팅하는 것과 관련된 함수는 (`set~`)로 구성되어야 한다
- 함수 선언 및 할당시 화살표 함수를 기본으로 한다

**Boolean**

- `Boolean`값은 전부 `is~`으로 구성되어야 한다
```

### 와이어프레임
![와이어프레임](https://cdn.discordapp.com/attachments/1145989728609505300/1148141965108580362/image.png)

### 데이터베이스 ERD 구성

![image](https://github.com/FRONTENDSCHOOL6/JIJO-cafe/assets/110586669/529852b8-ce68-4c15-adce-202ce93be192)


### 폴더구성
**📂 api**

- api 관련된 파일들이 구성됨
    - 예시 **🛤️ :**  `pocketbase.js`

**📂 components**

- React를 구성하는 가장 작은 단위인 component를 기반으로 설계
- 공통으로 쓰여질 것을 고려하여, 재사용성을 항상 생각하면서 개발하기📝
    - 예시 **🛤️ :**  `Button.jsx`

**📂 assets/images**

- 해당 페이지에 관련된 이미지가 들어갈 폴더
- 해당 이미지는 각페이지 별 폴더 ➡️ `해당브랜치명`과 + `스네이크케이스` 로 구성된 이미지 파일명을 원칙으로 한다
    - 예시 **🛤️ :**  `main_images`

**📂 hooks**

- 사용자 정의 CustomHook이 구성될 폴더
    - 예시 **🛤️ :**  `useFetchData.js`

**📂 layout**

- UI에 공통적으로 들어가야할 레이아웃 디자인 컴포넌트가 구성될 폴더
    - 예시 **🛤️ :**  `RootLayout.jsx`

**📂 routes**

- `routes/routes.js`로 구성하는것을 원칙으로 하며, 해당 routes 폴더 내에서 `router`가 관리되어야 한다
    - 예시 🛤️ : **** `routes.jsx`

**📂 views**

- 각 페이지별 페이지 컴포넌트가 구성될 폴더
    - 예시 🛤️ :  `Home.jsx`

**📂 store**

- `zustand`에서 전역적으로 상태관리 되어야 할 로직 및 상태들이 구성될 폴더 `store/store.js`에서 전체적으로 전부 관리하는 것을 원칙으로 한다
    - 예시 🛤️ : `store.js`

**📂 styles**

- CSS가 공통적으로 관리될 폴더
    - 예시 🛤️ : `tailwind.css`

**📂 utils**

- 재사용이 가능한 유틸리티 함수가 구성될 폴더
    - 예시 🛤️ : `debounce.js`

**📂 docs**

- .md 파일을 넣어두는 폴더
    - 예시 🛤️ : `pull_request_template.md`