## Icon (`src/components/base/Icon.tsx`)
아이콘 컴포넌트의 사용법을 규정해 둔 Component Interface입니다. `src/utils/iconUtils.ts`와 함께 사용합니다.

### props
* **iconType** (BasicType | HighlightType): 아이콘의 모양을 결정합니다.
* **isHighlighted** (boolean?): iconType이 HighlightType일 경우에만 사용됩니다. 이 값이 true일 경우 Highlight된 Icon이 렌더링됩니다.
* **iconSize** (number?): 아이콘의 크기를 pixel로 지정합니다. 기본값은 20(px)입니다.
* **iconStyle** (CSSProperties?): 아이콘 자체에 대한 custom style을 지정합니다. IconWrapper의 스타일과 다릅니다.
* **onClick** ((event) => void?): HTML div tag의 onClick입니다.

### how to add a new icon
1. [react-icons](https://react-icons.github.io/react-icons/)에서 추가할 아이콘의 이름을 검색합니다.  
여기에서는 예시로 CheckBox라는 이름의 HighlightType 아이콘을 만든다고 가정하겠습니다.  
클릭했을 때는 GrCheckboxSelected를, 클릭되지 않았을 때는 GrCheckbox를 사용하겠습니다.

2. `src/utils/iconUtils.ts`의 BasicType 또는 HighlightType Enum에, 추가할 아이콘의 이름을 정의합니다.
```typescript
export enum HighlightType {
  HOME = 'highlight-home',
  PROFILE = 'highlight-profile',
  LIKE = 'highlight-like',

  CHECKBOX = 'highlight-checkbox',  // 여기와 같이 추가합니다.
}
```

3. 실제로 어떤 아이콘을 렌더링 할 것인지, basicRecord나 highlightRecord에 입력합니다.
```typescript
// [Icon when highlighted state, Icon when basic state]
const highlightRecord = {
  [HighlightType.HOME]: [RiHome4Fill, RiHome4Line],
  [HighlightType.PROFILE]: [BsPersonFill, BsPerson],
  [HighlightType.LIKE]: [RiHeartLine, RiHeartFill],

  [HighlightType.CHECKBOX]: [GrCheckboxSelected, GrCheckbox], // HighlightType은 두 개의 아이콘을 필요로 합니다.
};
```

4. 이제 iconType을 지정했으니, Icon 컴포넌트를 사용할 수 있습니다.
```typescript
// styled-component와 함께 사용해서 IconWrapper에 스타일을 지정할 수 있습니다.
const CustomIcon = styled(Icon)`
  border-radius: 9999px;
  color: ${ColorPalette.GRAY_70};
`;

const Example: React.FC = (props) => {
  const [checked, setChecked] = useState(false);

  return (
    <ExampleWrapper>
      <Icon iconType={HighlightType.CHECKBOX} isHighlighted={checked} iconSize={15} />
      <CustomIcon iconType={HighlightType.CHECKBOX} isHighlighted={checked} />
    <ExampleWrapper/>
  )
}
```