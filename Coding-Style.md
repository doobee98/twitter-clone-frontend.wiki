- 기본적 coding convention은 airbnb javascript style 사용
  - eslint 통해 airbnb style 적용

- import시 상대경로를 기준으로

  ```
  import PopupBackground from './PopupBackground';
  import Button from '../base/Button';
  import Icon from '../base/Icon';
  ```

- Arrow function expression(화살표 함수) `() => {}` 를 사용

  - `function() {}` 은 지양합시다
  - 함수형 컴포넌트 또한 화살표 함수 사용 

  ```jsx
  const App: React.FC<AppProps> = (props) => {
  	const { param1, param2 } = props;  // 첫 줄에서 비구조화 할당
  
    // something...
  
    return ...;
  }
  ```

- Props 관련

  1. 컴포넌트 바로 위에 선언하고, 이름은 `${컴포넌트이름}Props` 로 통일 
     (스타일 Props도 똑같이!)
  2. `interface`로 쓰기 (type은 상속이 안되지만 인터페이스는 됨!)
  3. children은 interface에 명시적으로 선언하지 않도록

  ```jsx
  interface ItemProps {
    fooType: BasicType | HighlightType;
    link?: string;
    className?: string;
  }
  
  const Item: React.FC<ItemProps> = (props) => {
    const { fooType, link, className, children } = props;
  ```

- spread 연산자 사용 지향

  -  `Array.prototype.concat()` 보다는 `[...list, item]` 사용

- 분기 depth 최대한 줄이기

  -  `if (condition) { ... }` 보다는 `if (!condition) { return; }` 사용

- HTML element structure component naming convention

  - Wrapper: 한 개의 컴포넌트를 감싸는 element 
    - ex. ButtonWrapper, ProfileImgWrapper
  - Container: 여러 개의 컴포넌트를 감싸는 Elmement 
    - ex. TodoListContainer, ButtonContainer
  - Template:  웹 페이지 전반적으로 사용하는 레이아웃 정의하는 element
    - ex. PageTemplate, ContentTemplate

- CSS Style은 styled component 사용
  ```jsx
  const ContentWrapper = styled.main`
    position: relative;
    margin-right: 10px;
    flex-basis: auto;
    flex-grow: 1;
    flex-shrink: 1;
  
    display: flex;
  `;
  ```



- 공통으로 사용되는 component들은 base에 정리하여 사용
  - Button, Dropdown, ...

- 공통적인 요소들은 util로 정리하여 enum으로 접근하도록해서 사용

  - ex

    - 색깔 값: ColorPalette enum으로 상수화하여 사용

    ```jsx
    export enum ColorPalette {
      BLACK = '#000000',
      LIGHTDARK = '#0f1419',
      LIGHTERDARK = '#c4cfd6',
      WHITE = '#ffffff',
    ```

    - icon: react-icons에서 import enum으로 접근

    ```jsx
    export enum BasicType {
      TWITTER = 'basic-twitter',
      MORE_CIRCLE = 'basic-more-circle',
      
    ...
    
    const basicRecord = {
      [BasicType.TWITTER]: FaTwitter,
      [BasicType.MORE_CIRCLE]: CgMoreO,
      
    ...
    ```

    

  

  