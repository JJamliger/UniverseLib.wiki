UniverseLib를 사용하려면 먼저 무언가가 그것을 초기화해야 합니다. 안전하게 하려면 항상 직접 Initialize를 호출해야 하며, Initialize를 여러 번 호출해도 UniverseLib에는 아무 문제가 발생하지 않습니다.

UniverseLib에는 기본 `Universe` 클래스에 `Init`라는 메서드가 있습니다. 이 메서드는 다음과 같은 효과가 있습니다:

- **즉시** `ReflectionUtility`, `RuntimeHelper`, `ConfigManager` 및 모든 `Utility` 클래스를 초기화합니다.
- `startupDelay`를 기다린 뒤 `InputManager`와 `UniversalUI`를 초기화하는 코루틴을 시작합니다.

UI 기능을 사용 중이라면, 그것들을 만들기 전에 UniverseLib의 시작 지연이 지난 뒤까지 기다려야 합니다. 편의를 위해 Initialize 메서드는 지연 후 호출되는 `onInitialized` 동작을 받을 수 있습니다.

UniverseLib가 초기화되기 전에 `InputManager`를 호출하면 모두 `default`를 반환하지만, 예외를 던지지는 않습니다.

UI 기능을 사용하지 않는다면, 대부분의 경우 아무 오버로드 없이 메서드를 호출하면 됩니다:

```
UniverseLib.Universe.Init();
```

UI 기능을 사용하거나 시작 과정에 대해 더 세밀한 제어가 필요하다면 전체 오버로드를 사용하십시오. [`UniverseLibConfig`](https://github.com/sinai-dev/UniverseLib/wiki/Config#UniverseLibConfig)는 config에서 null이 아닌 값을 가져와 [`ConfigManager`](https://github.com/sinai-dev/UniverseLib/wiki/Config#ConfigManager) 클래스에 적용합니다.

```cs
void MyModEntryPoint()
{
float startupDelay = 1f;
UniverseLib.Config.UniverseLibConfig config = new()
{
Disable_EventSystem_Override = false, // 또는 null
Force_Unlock_Mouse = true, // 또는 null
Unhollowed_Modules_Folder = System.IO.Path.Combine("Some", "Path", "To", "Modules") // 또는 null
};

UniverseLib.Universe.Init(startupDelay, OnInitialized, LogHandler, config);
}

void OnInitialized() 
{
// ...
}

void LogHandler(string message, LogType type)
{
// ...
}
```