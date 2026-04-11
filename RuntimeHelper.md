[`UniverseLib.RuntimeHelper`](https://github.com/sinai-dev/UniverseLib/blob/main/src/RuntimeHelper.cs) 클래스에는 특히 Unity API와 관련하여 Mono와 IL2CPP 사이의 일부 차이를 정규화하기 위한 도우미가 포함되어 있습니다.

현재 이 클래스에는 주로 `Coroutine` 사용, `Resources.FindObjectsOfTypeAll`, `scene.GetRootGameObjects`, 그 밖의 Unity API 함수와 같은 UnityExplorer용 일부 도우미가 포함되어 있습니다.

사용 가능한 도우미에 대한 자세한 내용은 [`RuntimeHelper`](https://github.com/sinai-dev/UniverseLib/blob/main/src/RuntimeHelper.cs) 클래스와 [`Runtime`](https://github.com/sinai-dev/UniverseLib/tree/main/src/Runtime) 네임스페이스를 참조하십시오.

## TextureHelper

[`TextureHelper`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Runtime/TextureHelper.cs) 클래스에는 `Texture2D`와 특별히 관련된 런타임 도우미가 포함되어 있습니다.

여기에는 일반적으로 제거되는 메서드를 대체하는 몇 가지 메서드와 `ForceReadTexture`(읽을 수 없는 텍스처를 읽기 위한 기능), `SaveTextureAsPNG` 등의 일반 유틸리티가 포함되어 있습니다.

## IL2CPP 도우미

IL2CPP에는 일반적으로 제거되거나 특별한 사용 방식이 필요한 항목을 위한 몇 가지 추가 도우미 클래스가 있습니다.

- [`UniverseLib.AssetBundle`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Runtime/Il2Cpp/AssetBundle.cs)은 기능이 손상되었거나 제거된 게임에서 `UnityEngine.AssetBundle`을 대체하는 클래스입니다.
- [`UniverseLib.Runtime.Il2Cpp.ICallManager`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Runtime/Il2Cpp/ICallManager.cs)은 icall(네이티브 Unity 메서드에 대한 내부 호출)을 호출하기 위한 도우미 클래스입니다.