[`ReflectionUtility`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Reflection/ReflectionUtility.cs) 및 [`ReflectionExtensions`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Reflection/Extensions.cs) 클래스에는 `HarmonyX`가 제공하지 않는 일반 반사 API 사용을 위한 도우미가 포함되어 있습니다. 대부분의 도우미는 IL2CPP 반사를 더 쉽게 만들기 위한 것입니다.

특히 주요 도우미는 다음과 같습니다:

- `ReflectionUtility.GetTypeByName("Some.Full.Name");` - `type.FullName`으로 `Type`을 찾습니다.
    - 제네릭 형식의 경우 `` `1 `` 표기법을 사용해야 합니다.
- `object.GetActualType()` - IL2CPP 객체 형식을 포함하여 객체의 실제 기반 형식을 반환합니다. 또한 IL2CPP 게임의 형식 이름 난독화를 해제합니다.
- `object.TryCast(type)` - IL2CPP에서 안전한 형변환을 위한 도우미

사용 가능한 모든 도우미는 소스에서 확인하십시오.