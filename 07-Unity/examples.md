# Unity — 실전 예제

[Home](../README.md) · [Index](README.md)

## 실습 목표
작은 방을 만들고 상호작용 가능한 문과 대화 UI를 구현한다.

## 시작 코드
```csharp
using UnityEngine;
public class RotateObject : MonoBehaviour {
    void Update() {
        transform.Rotate(0, 30f * Time.deltaTime, 0);
    }
}
```

## 검증
- [ ] 정상 입력 테스트
- [ ] 빈 값 또는 경계 조건 테스트
- [ ] 실행 결과와 배운 점 기록
