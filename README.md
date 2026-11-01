# MYDataContainerSystem

C++ 템플릿으로 직접 만들어 보려던 데이터 컨테이너(`ArrayList`, `LinkedList`)의 시작 단계 프로젝트입니다. `ArrayList`의 기본 골격과 `push_back`만 동작하고 나머지는 뼈대입니다.

## 소개

- 2021-12-03에 커밋 2건(Initial commit, "ArrayList Base")으로 올라온 뒤 갱신이 없습니다. 저장소 설명은 없습니다.
- 파일 주석에 "Array 기반 데이터 컨테이너이므로 연속된 메모리 배열을 가지며, capacity를 초과해 삽입되면 새로 할당 후 이동한다"는 설계 의도가 적혀 있습니다. STL `vector`와 같은 동작을 직접 구현해 보려는 시도입니다.

## 핵심 구현

### `ArrayList<_Ty>` (`MyDataContainer/ArrayList.cpp`)

- 멤버: 동적 배열 포인터 `_Container`, 용량 `_Capacity`, 원소 수 `_Size`. 헤더 안에서 `DataType`, `Container`, `iterator`를 `using`으로 정의합니다.
- 기본 생성자가 `reserve(4)`를 호출해 초기 배열을 마련합니다.
- `reserve(newSize)`: `assert(_Size <= newSize)` 후 새 배열을 `new`로 할당하고, 기존 원소를 복사한 뒤 이전 배열을 해제하고 포인터를 교체합니다.
- `push_back(data)`: `_Container[_Size++]`에 값을 기록합니다.
- `print()`: 각 원소의 값과 주소를 출력합니다.
- `Const_ArrayList_Iterator<_Ty>`: 컨테이너 포인터와 현재 위치 포인터를 갖는 반복자 클래스의 틀입니다. 연산자는 아직 없습니다.
- 복사 생성자, 이동 생성자, 배열/가변 인자 생성자, `erase`는 본문이 비어 있습니다.

```cpp
void reserve(size_t newSize)
{
    assert(_Size <= newSize);

    Container newContainer = new DataType[newSize];
    if (_Container != nullptr)
    {
        for (int i = 0; i < _Size; i++)
            newContainer[i] = _Container[i];
        delete _Container;
    }
    _Container = newContainer;
}
```

### `LinkedList<T>` (`MyDataContainer/LinkedList`)

확장자 없는 헤더 파일로, `push_back()`만 있고 본문은 비어 있는 껍데기입니다.

### 호출부 (`MyDataContainer/Main.cpp`)

`ArrayList<int>`를 만들어 5, 6, 7을 `push_back`하고 `print`한 뒤 `reserve(5)`를 호출하고 다시 `print`합니다. 구현 파일 `ArrayList.cpp`를 직접 `#include`하는 방식입니다.

## 프로젝트 구조

| 경로 | 설명 |
|---|---|
| `MyDataContainer/ArrayList.cpp` | `ArrayList<T>`와 반복자 클래스 (템플릿이라 헤더 역할) |
| `MyDataContainer/LinkedList` | `LinkedList<T>` 껍데기 |
| `MyDataContainer/Main.cpp` | 동작 확인용 `main` |
| `MyDataContainer.sln` | Visual Studio 솔루션 |

## 기술 스택

- C++ (클래스 템플릿, `using` 별칭, 이동 생성자 선언)
- Visual Studio 프로젝트: `MyDataContainer.sln`, 플랫폼 도구 집합 v141, Windows SDK 10.0.17763.0

## 실행 방법

1. Visual Studio와 C++ 데스크톱 개발 워크로드가 필요합니다.
2. `MyDataContainer.sln`을 열어 빌드하고 실행하면 콘솔에 값과 주소가 출력됩니다.

빌드는 당시 환경 기준입니다. `Main.cpp`가 `#include "LinkedList"`로 확장자 없는 헤더를 포함합니다.

## 현재 상태

미완성 상태에서 중단된 학습용 프로젝트입니다. 코드상 알려진 한계는 다음과 같습니다.

- `reserve`가 `_Capacity`를 갱신하지 않고, `push_back`에도 용량 검사와 자동 확장이 없어 초기 용량(4)을 넘겨 넣으면 범위를 벗어납니다.
- `erase`는 반환값이 없는 빈 함수입니다.
- 배열을 `new[]`로 할당하고 `delete`(`delete[]`가 아님)로 해제하며, 소멸자가 없습니다.
- 저장소에 Visual Studio 캐시와 빌드 산출물(`.vs/`, `Debug/`, `Release/`, `x64/`)이 함께 올라가 있어 정리가 필요합니다.
