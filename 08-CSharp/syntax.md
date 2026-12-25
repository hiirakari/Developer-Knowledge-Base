# C# — 기본 문법

[Home](../README.md) · [Index](README.md)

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

코드를 한 줄씩 읽고 입력, 처리, 출력 또는 상태 변화를 구분한다. 실행 환경에 맞게 파일명과 의존성을 설정한다.
