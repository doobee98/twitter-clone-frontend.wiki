### 1. Commit Type
- **FEAT** : 기능
- **PROTO :** 프로토타입 (기능)
- **FIX**: 버그 수정
- **DOCS**: 문서 수정
- **STYLE**: 서식 지정, 세미콜론 누락 등 코드 변경이 없는 경우
- **REFACTOR**: 코드 리팩터링
- **REMOVE**: 단순 파일 삭제
- **TEST**: 누락된 테스트 코드를 추가할 때
- **CHORE** : 잡일(?), 빌드 업무나 패키지 매니저 수정할 때

### 2. Commit Template
```
<Commit type - UpperCase>(최상단 경로): summary
<\n>
추가로 자세한 설명
<\n>
```

- **Commit type** : 대문자로 작성합니다. commit이 코드에 어떤 변화를 주었는지를 대표하는 type입니다.

- **(최상단 경로)** : /src의 하위에서 최상단을 의미합니다. 변경된 기능을 summary를 통해 쉽게 예상가능하도록 합니다.
  - /src/componenets/base/icon.tsx의 경우 (components)가 됩니다.
  - /src/utils/useInfinityScroll.ts의 경우 (utils)가 됩니다.
  - package.json 같은 경우 생략하거나 (package)라고 표기할 수 있습니다.

- **summary** : 변경된 기능에 대하여 간단하게 요약합니다.

### 3. Commit Examples
```
PROTO: tweet-list view
```

```
FEAT(components): render more tweets with scroll
<\n>
initially, render just few of the tweets (temporary mock-up tweets, constant tweets)
when down the scroll, more than rendered on the client view, get more tweets from the mock-up tweets
<\n>
```

```
FEAT(utils): new icons for tweet-list
```

```
STYLE(components): apply eslint && prettier
```

```
FIX: config host
```

```
REFACTOR(components): shrink components sturcture (shorten depth)
```

```
CHORE(package): for none-WSL, usual users
```

### 4. References
- https://velog.io/@new_wisdom/Clean-Coding-Commit-Message-Conventions