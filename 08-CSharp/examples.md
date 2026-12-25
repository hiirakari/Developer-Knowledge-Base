# C# — 실전 예제

[Home](../README.md) · [Index](README.md)

## 실습 목표
인벤토리 클래스를 작성하고 아이템 추가 이벤트를 구현한다.

## 시작 코드
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
class Program {
    static void Main() {
        var scores = new List<int> { 10, 20, 30 };
        foreach (var score in scores.Where(x => x >= 20)) Console.WriteLine(score);
    }
}
```

## 검증
- [ ] 정상 입력 테스트
- [ ] 빈 값 또는 경계 조건 테스트
- [ ] 실행 결과와 배운 점 기록
