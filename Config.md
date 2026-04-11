UniverseLib에는 간단한 설정 구성이 있지만, 이것은 실제 설정 구현은 아닙니다. 사실상 단일 클래스일 뿐이며 파일에 저장되지도 않습니다. 이 설정은 전역으로 공유되므로, 이를 변경하면 UniverseLib를 사용하는 다른 모드에도 영향을 미칩니다. 각 게임의 값은 모든 모드가 동일하게 사용하게 될 것으로 예상됩니다.

## UniverseLibConfig

`UniverseLib.Config.UniverseLibConfig` 클래스는 설정 값들을 위한 간단한 래퍼이며, 주로 설정 과정에 사용됩니다.

이 클래스의 모든 값은 **null 허용**이며, null 값은 ConfigManager가 설정을 불러올 때 무시됩니다. 즉, 특정 설정이 중요하지 않다면 그냥 무시하고 기본값으로 두면 되며, 그 설정을 중요하게 여기는 다른 모드에 간섭하는 일을 막을 수 있습니다.

## ConfigManager

`UniverseLib.Config.ConfigManager` 클래스는 설정이 실제로 구현되는 곳이며, UniverseLib는 실행 중 관련 기능을 판단하기 위해 이 클래스의 속성을 사용합니다.

속성은 무엇이든 직접 설정할 수 있습니다. 이 설정들을 자신의 모드에 직접 구현하고, 설정이 변경되거나 파일에서 불러와질 때 관련 `ConfigManager` 값을 갱신하는 방식을 사용할 수 있습니다.

### Configs

**`Disable_EventSystem_Override`**

- true이면 UniversalUI 사용 중에 UniverseLib가 게임의 EventSystem을 재정의하지 않도록 합니다.

**`Force_Unlock_Mouse`**

- true이면 UniversalUI 사용 중에 마우스를 강제로 잠금 해제하려고 시도합니다 ().

**`Unhollowed_Modules_Folder`**

- IL2CPP 게임의 경우, Unhollowed 어셈블리가 들어 있는 폴더의 전체 경로여야 합니다. 이 속성은 초기 시작 과정에서만 사용됩니다.