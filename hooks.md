# hooks (`src/hooks/`)
각종 custom hook의 사용법을 기재합니다.

---
## useInput (`src/hooks/useInput.ts`)

### params
* **defaultValue** (string?): input에 넣을 기본 입력값을 받습니다. 없을 경우 기본 값은 ''입니다.

### returns
* [**value, onChangeValue, setValue**]가 반환됩니다.

### example
```typescript
const [password, onChangePassword, setPassword] = useInput();

const handleLogin = () => {
  // do a login logic...
  
  setPassword('');  // clear
}

...

return (
  <>
    <input
      type="password"
      value={password}
      onChange={onChangePassword}
    />
    <button onClick={handleLogin}>Login</button>
  </>
)
```

---
## useClickOutside (`src/utils/useClickOutside.ts`)

### params
* **ref** (RefObject<HTMLElement>): 특정 컴포넌트(태그)의 ref를 입력받습니다.
* **onClickOutside** (event => void): ref의 outside 영역을 클릭했을 때 발생할 액션을 콜백으로 입력받습니다.
* **exceptRef** (RefObject<HTMLElement>?): outside 영역이라고 인식하지 않을 예외 ref를 선택적으로 입력받습니다.

### example
```typescript
const [isPopupOpened, setIsPopupOpened] = useState(true);
const popupRef = useRef<HTMLDivElement>(null);

useClickOutside(popupRef, () => {
  setIsPopupOpened(false);
});

return (
  <>
    {isPopupOpened && <Popup ref={popupRef} />}
  </>
);
```

---
## useTitle (`src/hooks/useTitle.ts`)

### params
* **newTitle** (string?): 페이지 타이틀로 설정할 문자열을 받습니다. 기본 값은 'Twitter-Clone' 입니다.

### example
```typescript
const user = useUserSelector(queryId);
useTitle(`${user.username} (@${user.user_id})`);
```

---
## useDebounce(Preset) (`src/hooks/useDebounce.ts`)

### params
* **preset** (() => void?): useDebouncePreset에서만 사용 가능한 파라미터입니다. 의존 변수가 변경된 후 (timer 대기 없이) 바로 실행할 콜백 함수를 지정합니다.
* **effect** (() => void): timerOffset이 지난 후 (debounce 후) 실행할 effect 콜백 함수를 지정합니다.
* **deps** (DependencyList?): effect를 실행시킬 의존 변수 리스트를 입력합니다. 여기에 지정된 변수 값이 변경되면 effect를 실행하기 위해 timer가 시작됩니다.
* **timerOffset** (number?): debounce를 ms 단위로 입력합니다. 기본 값은 500입니다.

### example
* 검색창이 변할 때 마다 항상 fetch할 경우 요청량이 너무 많아지기 때문에, 약간의 debounce를 두고 요청합니다.
```typescript
useDebouncePreset(
  () => {
    // 검색 창의 keyword가 변경될 경우 searchResult는 바로 clear되어야 하기 때문에, preset을 사용합니다.
    dispatch(clearSearchResult());
  },
  () => {
    if (!keyword) return;
    dispatch(searchUser(keyword));
  },
  [keyword],  // keyword의 변경을 트리거로 이용합니다.
  1000,  // 입력 후 1초 후에 effect 함수를 실행합니다.
);
```