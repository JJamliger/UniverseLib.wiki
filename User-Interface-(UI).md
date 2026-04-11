UniverseLib의 UI 기능은 [`UniverseLib.UI`](https://github.com/sinai-dev/UniverseLib/tree/main/src/UI) 네임스페이스에 있습니다. UI는 Unity의 uGUI 프레임워크(`UnityEngine.UI`)를 기반으로 구축되었으며, 사용을 더 쉽게 하기 위해 몇 가지 추가 도우미와 래퍼 클래스가 포함되어 있습니다.

UniverseLib의 UI 시스템을 사용하기 전에 Unity UI에 어느 정도 익숙할 것을 권장합니다. 이는 GameObject 기반 UI가 작동하는 방식을 이해하고 있다고 가정하기 때문입니다. [여기의 문서](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/index.html)를 참고하십시오. 다만 Unity Editor가 아니라 C#을 사용해 UI를 생성하고 제어하므로, [DefaultControls](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/UI.DefaultControls.html) 클래스를 다루는 것에 더 가깝습니다.

## UniversalUI

[`UniverseLib.UI.UniversalUI`](https://github.com/sinai-dev/UniverseLib/blob/main/src/UI/UniversalUI.cs) 클래스는 모든 [`UIBase`](https://github.com/sinai-dev/UniverseLib/blob/main/src/UI/UIBase.cs) 인스턴스를 처리합니다. UniverseLib의 UI 입력 지원을 활용하려면 `UIBase` 시스템 사용이 필요합니다.

`UIBase`를 생성하려면 `UniversalUI.RegisterUI`를 사용하십시오. 가장 단순한 구현은 다음과 같습니다:

```cs
public static UIBase UiBase { get; private set; }

void Universe_OnInitialized()
{
    UiBase = UniversalUI.RegisterUI("my.unique.ID", UiUpdate);
}

void UiUpdate()
{
// UI가 표시되는 동안 프레임마다 1회 호출됩니다.
}
```

`UniversalUI` 클래스에는 다음도 있습니다:

- `GameObject CanvasRoot` - 모든 UiBase 캔버스가 위치하는 루트 객체입니다. 다만 자체적으로 `Canvas` 컴포넌트를 포함하고 있지는 않습니다.
- `EventSystem EventSys` - 모든 `UIBase`에서 사용하는 전역 `EventSystem`입니다.
- `Font ConsoleFont` - AssetBundle이 성공적으로 로드된 경우 Consola 글꼴의 인스턴스입니다. 그렇지 않으면 Arial입니다.
- `Font DefaultFont` - Arial 또는 게임의 기본 글꼴입니다.

## UIBase

`UniversalUI.RegisterUI`에서 반환되는 [`UIBase`](https://github.com/sinai-dev/UniverseLib/blob/main/src/UI/UIBase.cs)는 UI Canvas용 래퍼입니다. 이것은 다음만 포함합니다:

### 수동으로 패널 크기 조절하기
`Rect` 속성(패널의 기본 `RectTransform`에 대한 참조)을 사용하여 PanelBase의 크기를 수동으로 조절할 수 있습니다.
패널 크기를 수동으로 변경한 경우에는 크기 조절 갱신이 정상적으로 반영되고, `onFinishedResize` 이벤트의 수신기가 알림을 받도록 `myPanel.Dragger.OnEndResize();`도 호출해야 합니다.
public class MyCellHandler : ICellPoolDataSource<MyCell>

GameObject myPanel;

GameObject panelContent;

```cs
public class MyPanel : UniverseLib.UI.Panels.PanelBase
{
    public MyPanel(UIBase owner) : base(owner) { }

    public override string Name => "내 패널";
    public override int MinWidth => 100;
    public override int MinHeight => 200;
    public override Vector2 DefaultAnchorMin => new(0.25f, 0.25f);
    public override Vector2 DefaultAnchorMax => new(0.75f, 0.75f);
    public override bool CanDragAndResize => true;

    protected override void ConstructPanelContent()
    {
        Text myText = UIFactory.CreateLabel(ContentRoot, "myText", "안녕 세상");
        UIFactory.SetLayoutElement(myText.gameObject, minWidth: 200, minHeight: 25);
    }

// 원하는 대로 다른 메서드도 재정의
}
```

패널 클래스의 인스턴스를 만들려면 생성자를 호출하기만 하면 되며, 나머지는 UniverseLib가 처리합니다.

```cs
UIBase myUIBase = UniversalUI.RegisterUI("me.mymod", MyUpdateMethod);
MyPanel myPanel = new(myUIBase);
```

- 참고: `PanelBase` 클래스는 각 패널 인스턴스마다 별도의 클래스를 만들고, 여러 패널에 같은 클래스를 재사용하지 않는다는 전제로 설계되었습니다. 하지만 그렇게 구현하고 싶다면 막는 것은 아무것도 없으며, 문제없이 작동할 것입니다.

### 패널 크기 수동 조절

`Rect` 속성(패널의 기본 `RectTransform`에 대한 참조)을 사용하면 `PanelBase`의 크기를 수동으로 조절할 수 있습니다.

패널 크기를 수동으로 변경했다면 크기 조절 갱신이 정상적으로 실행되고 `onFinishedResize` 이벤트의 리스너에게 알림이 전달되도록 `myPanel.Dragger.OnEndResize();`도 호출해야 합니다.

- `Rect.anchorMin` 및 `Rect.anchorMax`를 설정하여 0.0f에서 1.0f까지의 백분율 값을 지정합니다.
- 가로축 또는 세로축의 픽셀 값을 설정하려면 `Rect.SetSizeWithCurrentAnchors`를 사용합니다.
- 어떤 방법을 사용하든 이후에는 반드시 `myPanel.Dragger.OnEndResize()`를 호출하는 것을 잊지 마십시오.

## UIFactory

[`UIFactory`](https://github.com/sinai-dev/UniverseLib/blob/main/src/UI/UIFactory.cs)에는 실제 UI 요소를 생성하고, 그 요소들에 대해 몇 가지 공통 작업을 수행하는 메서드가 들어 있습니다. 이는 Unity의 [`DefaultControls`](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/UI.DefaultControls.html) 클래스를 느슨하게 바탕으로 하고 있습니다.

UIFactory는 다음 항목의 생성을 도와줄 수 있습니다:

- `Image` 배경이 있는 기본 `*LayoutGroup` 객체
- `Text`
- `InputField` (`InputFieldRef`로 래핑됨)
- `Button` (`ButtonRef`로 래핑됨)
- `Toggle`
- `Slider`
- `Scrollbar`
- `Dropdown`
- 사용자 지정 구성 요소 등

### 도우미

UIFactory에는 Unity UI 요소를 다루기 위한 몇 가지 도우미가 포함되어 있으며, 다음과 같습니다:

- `SetLayoutElement(GameObject, ...)` - 어떤 GameObject에서든 `LayoutElement`를 쉽게 생성/가져오고 설정할 수 있도록 돕는 도우미입니다.
- `SetLayoutGroup<T>(GameObject, ...)` - 어떤 GameObject에서든 `HorizontalOrVerticalLayoutGroup`을 쉽게 생성/가져오고 설정할 수 있도록 돕는 도우미입니다. 또한 모든 플랫폼과 Unity 버전을 지원하도록 런타임별 도우미도 사용합니다.

## 사용자 지정 컨트롤

UniverseLib는 ScrollPool, 더 향상된 Scrollbar와 같은 고급 UI 기능을 위해 여러 사용자 지정 UI 컨트롤 클래스를 구현했습니다.

### ScrollPool

[`ScrollPool`](https://github.com/sinai-dev/UniverseLib/blob/main/src/UI/Widgets/ScrollView/ScrollPool.cs) 클래스는 풀링을 위해 어떤 [`ICell`](https://github.com/sinai-dev/UniverseLib/blob/main/src/UI/Widgets/ScrollView/ICell.cs) 구현이든 사용하는 객체 풀링 ScrollView 구성 요소의 구현체입니다. `ScrollPool`은 반드시 [`ICellPoolDataSource`](https://github.com/sinai-dev/UniverseLib/blob/main/src/UI/Widgets/ScrollView/ICellPoolDataSource.cs)로 초기화하고 제어해야 합니다.

```cs
public class MyCell : ICell
{
// 인터페이스 멤버 구현...
}

public class MyCellHandler : ICellPoolDataSource<MyCell>
{
    GameObject myPanel;
    GameObject panelContent;
    ScrollPool<MyCell> ScrollPool;

    void ConstructUI()
    {
        myPanel = UIFactory.CreatePanel("MyPanel", UiBase.RootObject, out panelContent, Color.black);

        ScrollPool = UIFactory.CreateScrollPool<MyCell>(panelContent, "MyScrollPool", out GameObject scrollRoot, out GameObject scrollContent, Color.blue);
        ScrollPool.Initialize(this);
    }

// 인터페이스 멤버 구현...
}
```

### TransformTree

[`TransformTree`](https://github.com/sinai-dev/UniverseLib/blob/main/src/UI/Widgets/TransformTree/TransformTree.cs) 클래스는 Unity Editor의 씬 계층 구조와 비슷한 Transform 계층 구조 패널을 만드는 데 사용됩니다.

먼저 `ScrollPool<TransformCell>`을 설정하고 이를 생성자에 전달해야 합니다.

**중요하게도**, 트리를 갱신하려면 반드시 `TransformTree.RefreshData`를 호출해야 하며, 자동으로 갱신되지는 않습니다. 표시되는 Transform이 많으면 다소 비용이 큰 메서드일 수 있으므로, RefreshData는 초당 1회 이상 호출하지 않는 것을 권장합니다.

```cs
transformScrollPool = UIFactory.CreateScrollPool<TransformCell>(parent, "TransformTree", out GameObject transformObj,
    out GameObject transformContent, new Color(0.11f, 0.11f, 0.11f));

TransformTree = new TransformTree(transformScrollPool, GetTransformEntries, OnTransformCellClicked);

IEnumerable<GameObject> GetTransformEntries()
{
  // ...
}

void OnTransformCellClicked(GameObject obj)
{
  // ...
}
```

```cs
float timeOfLastTransformTreeUpdate;
void Update()
{
    if (Time.realtimeSinceStartup - timeOfLastTransformTreeUpdate > 1f)
    {
        timeOfLastTransformTreeUpdate = Time.realtimeSinceStartup;
        TransformTree.RefreshData(true, false, false, false);
    }
}
```

### AutoSliderScrollbar

[`AutoSliderScrollbar`](https://github.com/sinai-dev/UniverseLib/blob/main/src/UI/Widgets/AutoSliderScrollbar.cs)은 더 견고한 `Scrollbar`를 위한 간단한 도우미 클래스입니다. `UIFactory.CreateSliderScrollbar`로 생성한 슬라이더-스크롤바를 받아 그 뒤의 기능을 자동화합니다.

일반적으로 이 클래스는 `UIFactory.CreateScrollView` 또는 `UIFactory.CreateScrollInputField` 같은 함수에서 반환될 때만 사용하게 됩니다. AutoSliderScrollbar 설정 예시는 [`UIFactory`](https://github.com/sinai-dev/UniverseLib/blob/main/src/UI/UIFactory.cs) 소스를 참조하십시오.

### InputFieldScroller

[`InputFieldScroller`](https://github.com/sinai-dev/UniverseLib/blob/main/src/UI/Widgets/InputFieldScroller.cs)는 Unity의 구현이 완전하지 않기 때문에, `AutoSliderScrollbar`를 사용해 `InputField`의 스크롤을 처리합니다.

일반적으로 이 클래스는 `UIFactory.CreateScrollInputField`를 통해 반환될 때만 사용하게 됩니다.

원한다면 구독할 수 있는 `OnScroll` 이벤트가 있습니다.

## 객체 풀링

UniverseLib에는 원할 경우 사용할 수 있는 완전한 객체 풀링 구현이 있으며, [`UniverseLib.UI.ObjectPool.Pool`](https://github.com/sinai-dev/UniverseLib/blob/main/src/UI/ObjectPool/Pool.cs)에 있습니다.

`Pool<T>` 클래스는 모든 `IPooledObject` 구현에 대해 객체 풀을 생성하고 관리합니다.

```cs
public class MyPoolableObject : IPooledObject
{
    public GameObject UIRoot { get; set; }

    // ScrollPool에서 사용됩니다. 객체가 ICell이 아니라면 필요하지 않습니다.
    public float DefaultHeight => -1;

    public GameObject CreateContent(GameObject parent)
    {
        UIRoot = UIFactory.CreateUIObject(...);
    }
}

static void Example()
{
    var borrowed = Pool<MyPoolableObject>.Borrow();
    Pool<MyPoolableObject>.Return(borrowed);
}
```