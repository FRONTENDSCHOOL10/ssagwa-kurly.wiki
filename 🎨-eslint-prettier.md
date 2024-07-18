💡 **Lint(Linter) / Formatter 란?**

- **Lint** : 소스코드를 분석하여 문법적인 오류나 스타일적인 오류, 적절하지 않은 구조 등에 표시를 달아주는 행위이며, Linter란 Lint의 동작을 도와주는 도구를 말합니다.

특히 자바스크립트의 경우는 컴파일 과정이 없는 인터프리터 언어이기 때문에,
코드가 실행되는 런타임 환경에서 에러가 발생할 수 있게 됩니다.
이를 방지하기 위해 **런타임 이전에 코드의 오류를 찾을 수 있도록
Linter를 사용**하는 것이 좋습니다.

- **Formatter :** 프로젝트를 진행하며 소스코드를 작성할 때, 정해진 스타일 가이드라인을 따를 수 있도록 변환해주는 도구입니다.
  _(줄 바꿈, 공백, 들여 쓰기 등과 같은 스타일을 교정)_

</aside>

## eslint

### 📌 **eslint 설치**

_해당 패키지는 개발할 때만 필요하기 때문에
devDependency(개발 의존성 패키지)으로 설치될 수 있게 `-D` 옵션을 넣어 줍니다._

```bash
npm init @eslint/config@latest -D
```

### **📃 eslint.config.mjs 설정**

프로젝트 최상단 Root 경로에 **`*eslint.config.mjs`\*** 파일을 생성해 줍니다.

내용은 \*\*다음과 같이 통일합니다.

```jsx
module.exports = {
  env: {
    browser: true,
    es2021: true,
    node: true,
  },
  extends: 'eslint:recommended',
  overrides: [
    {
      env: {
        node: true,
      },
      files: ['.eslintrc.{js,cjs}'],
      parserOptions: {
        sourceType: 'script',
      },
    },
  ],
  parserOptions: {
    ecmaVersion: 'latest',
    sourceType: 'module',
  },
  rules: {},
};
```

---

## Prettier

### 📌 **Prettier 설치**

_해당 패키지는 개발할 때만 필요하기 때문에
devDependency(개발 의존성 패키지)으로 설치될 수 있게 `-D` 옵션을 넣어 줍니다._

```bash
npm i -D prettier
```

### **📃 .prettierrc.cjs 설정**

프로젝트 최상단 Root 경로에 **`*.prettierrc.cjs`\*** 파일을 생성해 줍니다.

내용은 \*\*다음과 같이 통일합니다.

```jsx
module.exports = {
  // 화살표 함수의 매개변수가 하나일 때도 괄호를 항상 사용
  arrowParens: 'always',
  // HTML 문서에서 공백을 처리하는 방법
  // 'css'로 설정 시, CSS의 white-space 속성 값에 따라 공백을 처리
  htmlWhitespaceSensitivity: 'css',
  // 닫는 괄호(>) 위치 설정
  // ex: <div
  //       id="unique-id"
  //       class="contaienr"
  //     >
  bracketSameLine: false,
  // 객체 표기 괄호 사이 공백 추가 여부 (ex: { foo: bar })
  bracketSpacing: true,
  // 한 줄 최대 글자수 (줄 길이가 설정 값보다 길어지면 자동 개행)
  printWidth: 80,
  // markdown 텍스트의 줄바꿈 방식
  proseWrap: 'preserve',
  // 객체 속성 key 값에 인용 부호 사용 여부 (ex: { 'key': 'xkieo-xxxx' })
  quoteProps: 'as-needed',
  // 세미콜론(;) 사용 여부
  semi: true,
  // 싱글 인용 부호(') 사용 여부
  singleQuote: true,
  // 탭 너비 설정
  tabWidth: 2,
  // 객체 마지막 속성 선언 뒷 부분에 콤마 추가 여부
  trailingComma: 'es5',
  // 탭 사용 여부
  useTabs: false,
};
```

_👉 더 많은 설정을 알고 싶다면 [**공식문서**](https://prettier.io/docs/en/options.html) 참고._
