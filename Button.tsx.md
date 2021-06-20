## Button (`src/components/base/Button.tsx`)
이 프로젝트에서 사용되는 버튼 컴포넌트의 사용법을 규정해 둔 Component Interface입니다.

### props
* **type** ('button' | 'submit' | 'reset'?): HTML button tag의 type입니다. 기본값은 'button'입니다.
* **disabled** (boolean?): 버튼을 클릭할 수 없다면 true입니다. 기본적인 스타일은 `cursor: auto`와 `opacity: 0.5`가 지정됩니다.
* **onClick** ((event) => void?): HTML button tag의 onClick입니다.
* **onHover** ((event) => void?): 마우스가 버튼에 올라 왔을때 발생되는 callback입니다. onMouseEnter와 같습니다.
* **onHoverOut** ((event) => void?): 마우스가 버튼에서 내려 왔을때 발생되는 callback입니다. onMouseLeave와 같습니다.

### Button Component usage example
1. Tweet Button  
```typescript
const TweetButton = styled(Button)`
  color: ${ColorPalette.WHITE};
  background-color: ${ColorPalette.SKYBLUE};
  font-size: 16px;
  font-weight: bold;

  &:hover {
    background-color: ${ColorPalette.SKYBLUE_DARK};
  }
`;
```

2. Retweet tool button (area)
```typescript
const HoverIcon = styled(Icon)`
  width: 30px;
  height: 30px;
  border-radius: 9999px;
`;

interface HoverAreaProps {
  highlightColor: string;
  isLikeFlag?: boolean;
}

const HoverArea = styled.div<HoverAreaProps>`
  display: flex;
  justify-content: flex-start;
  align-items: center;

  &:hover {
    color: ${(props) => props.highlightColor};

    ${HoverIcon} {
      background-color: ${(props) => hexToRgbA(props.highlightColor, 0.1)};
    }
  }

  ${HoverIcon} {
    color: ${(props) => props.isLikeFlag && props.highlightColor};
  }
`;

const RetweetArea = React.FC = () => {
  // codes...

  return (
    <HoverArea highlightColor={ColorPalette.GREEN}>
      <HoverIcon iconType={BasicType.RETWEET} iconSize={16} />
      <HoverText>{tweet.retweet_count}</HoverText>
    </HoverArea>
  );
}
```
