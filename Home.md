# 홈

rainbowblood님이 2023년 5월 10일에 이 페이지를 편집함 · [15개 판](https://github.com/sinai-dev/UniverseLib/wiki/Home/_history)

## NuGet 꾸러미 사용하기

[#using-the-nuget-package](#using-the-nuget-package)

UniverseLib를 사용하려면 프로젝트에 NuGet 꾸러미를 추가하세요.

UniverseLib에는 두 가지 NuGet 꾸러미가 있습니다:

- Mono 빌드용 [rainbowblood.UniverseLib.Mono](https://www.nuget.org/packages/rainbowblood.UniverseLib.Mono)
- IL2CPP 빌드용 [rainbowblood.UniverseLib.IL2CPP](https://www.nuget.org/packages/rainbowblood.UniverseLib.IL2CPP)

모드가 IL2CPP 또는 Mono 중 하나만 대상으로 한다면(둘 다가 아니라), 해당하는 NuGet 꾸러미만 참조로 추가하면 됩니다. 이 문서의 나머지 내용은 해당되지 않습니다.

## 범용 Mono+IL2CPP 프로젝트

[#universal-monoil2cpp-projects](#universal-monoil2cpp-projects)

Mono와 IL2CPP를 모두 대상으로 하는 모드를 빌드하는 경우, 각 대상마다 별도의 빌드 구성이 필요합니다.

dotnet SDK 형식 프로젝트에서는 각 `PackageReference`를 조건부 `ItemGroup`에 넣으면 됩니다. 이 예시는 빌드 구성 이름이 `IL2CPP`와 `Mono`라고 가정하고 있으니, 필요에 따라 바꾸세요.

```
<!-- IL2CPP NuGet -->
<ItemGroup Condition="'$(Configuration)'=='IL2CPP'">
<PackageReference Include="rainbowblood.UniverseLib.IL2CPP" Version="2.*" />
</ItemGroup>
<!-- Mono NuGet -->
<ItemGroup Condition="'$(Configuration)'=='Mono'">
<PackageReference Include="rainbowblood.UniverseLib.Mono" Version="2.*" />
</ItemGroup>
```