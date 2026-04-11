[`InputManager`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Input/InputManager.cs) 클래스에는 게임에서 어떤 입력 패키지(Legacy 또는 InputSystem)를 사용하든 관계없이 Unity의 입력 API를 사용할 수 있는 메서드가 포함되어 있습니다.

`MousePosition`, `MouseScrollDelta`, `GetKey`/`Down`, `GetMouseButton`/`Down` 등과 같은 공통 입력 API 기능을 지원합니다.

InputManager는 `Universe.Init`의 `startupDelay`가 끝난 뒤에만 사용할 수 있으므로, 그 이전에 해당 메서드를 호출하면 `default`를 반환합니다.

사용 가능한 메서드에 대한 자세한 내용은 [`InputManager`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Input/InputManager.cs) 소스를 참조하십시오.

## 키 재지정

InputManager에는 간단한 키 재지정을 위한 "rebinding" 도우미가 있습니다(아직 키 조합은 지원하지 않습니다).

```cs
void OnBeginRebindPressed()
{
    InputManager.BeginRebind(OnSelection, OnFinished);
}

void OnEndRebindPressed()
{
    InputManager.EndRebind();
}

void OnSelection(KeyCode pressed)
{
    // 사용자가 누른 키를 표시 라벨에 반영하여 피드백을 제공할 수 있습니다.
}

void OnFinished(KeyCode? bound)
{
    // bound된 키는 null일 수 있으며, 이는 사용자가 아무것도 누르지 않았음을 뜻합니다.
}
```

## KeyCode/Key

모든 키 관련 InputManager 메서드는 `UnityEngine.InputSystem.Key` 대신 `UnityEngine.KeyCode`를 받습니다. `KeyCode`는 모든 Unity 빌드에 항상 포함되지만, `Key`는 InputSystem 패키지를 사용하는 게임에만 존재하기 때문입니다.

게임이 실제로 InputSytem을 사용하는 경우, UniverseLib는 `KeyCode`를 가능한 한 가장 적절하게 대응되는 `Key`로 변환합니다. 지원되지 않는 `Key`를 발견하면 이 저장소에 이슈를 등록해 주십시오.