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