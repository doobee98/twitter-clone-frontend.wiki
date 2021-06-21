# utils (`src/utils/`)
각종 util의 사용법을 기재합니다.

---
## hexToRgbA (`src/utils/colorUtils.ts`)

### params
* **hex** (string): hex값을 string으로 입력받습니다. '#abc' 또는 '#abcdef'의 형태로 입력받으며, 대소문자, 숫자가 허용됩니다.
* **alpha** (number?): RGBA에서 A값을 입력합니다. 입력하지 않을 경우 기본값은 1로, 불투명한 색상을 반환합니다.

입력이 올바르지 않을 경우 'rgba(0, 0, 0, 0)'이 반환됩니다.

### example
```typescript
const white = hexToRgbA('#ffffff', 0.5); // 'rgba(255, 255, 255, 0.5)'
const black = hexToRgbA(ColorPalette.BLACK, 0.5); // 'rgba(0, 0, 0, 0.2)'
```

---
## isEnumType (`src/utils/index.ts`)

### params
* **enumObject** (Enum): enum 타입 object를 입력받습니다. value가 enumObject 타입인지 체크할 것입니다.
* **value** (unknown): 이 값이 enumObject 타입인지 아닌지를 반환합니다.

### example
```typescript
const iconType: BasicType | HighlightType = XXXX;

if (isEnumType(BasicType, iconType)) {
  // 이 스코프에서 iconType은 BasicType입니다.
}
else {
  // 이 스코프에서 iconType은 HighlightType입니다.
}
```