UniverseLib에는 [`UniverseLib.Utility`](https://github.com/sinai-dev/UniverseLib/tree/main/src/Utility) 이름공간에 속한 여러 일반 유틸리티 클래스가 있습니다.

## ParseUtility

[`ParseUtility`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Utility/ParseUtility.cs)는 사용자 입력을 받아, 자주 파싱하게 되는 몇 가지 공통 클래스 형태로 변환할 수 있게 해 주는 강력한 파싱 API입니다.

주로 사용하게 될 메서드는 다음과 같습니다:

- `CanParse(Type)` - ParseUtility가 제공된 형식을 파싱할 수 있으면 true를 반환합니다.
- `TryParse(string, type, out object, out Exception)` - 어떤 값을 파싱할 수 있는지 시도할 때 사용하면 되는 유일한 메서드입니다.

## SignatureHighlighter

[`SignatureHighlighter`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Utility/SignatureHighlighter.cs)는 Unity 리치 텍스트 서명 강조기이며, 형식, 메서드, 속성 및 필드를 구문 강조할 수 있습니다.

- `Parse(Type, bool, MemberInfo)` - 형식, 이름공간, 그리고 선택적 MemberInfo를 파싱하는 주요 메서드입니다.
- `HighlightMethod(MethodInfo)` - MethodInfo와 그 인수들, 그리고 포함하는 형식을 함께 강조해 주는 도우미입니다.
- `ParseGenericArgs(Type[], bool)` - 형식 배열을 `<T1, T2, ...>` 형식으로 강조해 주는 도우미입니다.

## ToStringUtility

[`ToStringUtility`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Utility/ToStringUtility.cs)는 주로 UnityExplorer에서 객체의 ToString 값을 형식에 맞게 표시하는 데 사용됩니다.

## UnityHelpers

[`UnityHelpers`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Utility/UnityHelpers.cs)에는 다양한 일반 Unity 도우미 메서드가 들어 있습니다.

## MiscUtility

[`MiscUtility`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Utility/MiscUtility.cs)에는 기존 범주에 들어가지 않았던 여러 잡다한 도우미 메서드가 들어 있습니다.

## IOUtility

[`IOUtility`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Utility/IOUtility.cs)에는 몇 가지 IO 관련 도우미가 들어 있습니다.

## ArgumentUtility

[`ArgumentUtility`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Utility/ArgumentUtility.cs)는 몇 가지 공통 인수 작업(예: `Array.Empty` 등)을 돕기 위한 작은 클래스입니다.