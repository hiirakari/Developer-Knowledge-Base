# Unity — 문법 사전

[도서관](../README.md) · [목차](README.md)

아래 코드는 각 문법을 설명하는 독립적인 짧은 조각입니다. 하나의 파일로 합쳐 실행하는 코드가 아니며 필요한 import, 클래스, 변수, DB 테이블 또는 Unity 환경을 준비해야 합니다.

## 1. GameObject · ゲームオブジェクト

씬 기본 객체

```csharp
GameObject obj = new GameObject("Item");
```

## 2. Component · コンポーネント

객체 기능 구성

```csharp
var rb = GetComponent<Rigidbody>();
```

## 3. Transform · トランスフォーム

위치 회전 크기

```csharp
transform.position = new Vector3(0,1,0);
```

## 4. MonoBehaviour · モノビヘイビア

Unity 컴포넌트 스크립트 기반

```csharp
public class Player : MonoBehaviour {}
```

## 5. Awake/Start · 初期化

초기화 생명주기

```csharp
void Awake(){ } void Start(){ }
```

## 6. Update · 更新

프레임마다 호출

```csharp
void Update(){transform.Rotate(0,30f*Time.deltaTime,0);}
```

## 7. FixedUpdate · 固定更新

물리 시간 간격 호출

```csharp
void FixedUpdate(){ }
```

## 8. SerializeField · シリアライズ

private 필드를 Inspector에 노출

```csharp
[SerializeField] private float speed=5f;
```

## 9. Prefab · プレハブ

재사용 객체 템플릿

```csharp
Instantiate(prefab,transform.position,Quaternion.identity);
```

## 10. Destroy · 破棄

객체 제거

```csharp
Destroy(gameObject);
```

## 11. Collider · コライダー

충돌 영역

```csharp
void OnTriggerEnter(Collider other){Debug.Log(other.name);}
```

## 12. Rigidbody · リジッドボディ

물리 시뮬레이션

```csharp
GetComponent<Rigidbody>().AddForce(Vector3.up);
```

## 13. Scene · シーン

게임 공간과 객체 집합

```csharp
SceneManager.LoadScene("Title");
```

## 14. Coroutine · コルーチン

프레임을 넘겨 실행

```csharp
IEnumerator Wait(){yield return new WaitForSeconds(1f);}
```

## 15. Animator · アニメーター

애니메이션 상태 제어

```csharp
GetComponent<Animator>().SetBool("Walking",true);
```

## 16. AudioSource · オーディオソース

소리 재생

```csharp
GetComponent<AudioSource>().Play();
```

## 17. Canvas · キャンバス

UI 렌더링 공간

```csharp
canvas.enabled=true;
```

## 18. ScriptableObject · スクリプタブルオブジェクト

공유 데이터 에셋

```csharp
[CreateAssetMenu] public class ItemData:ScriptableObject{public string itemName;}
```

## 19. Raycast · レイキャスト

광선 충돌 검사

```csharp
if(Physics.Raycast(transform.position,transform.forward,out RaycastHit hit,3f)) Debug.Log(hit.collider.name);
```

## 20. PlayerPrefs · プレイヤー設定

간단한 로컬 설정 저장

```csharp
PlayerPrefs.SetInt("Volume",5); PlayerPrefs.Save();
```

## 21. Time.deltaTime · デルタタイム

프레임 간 경과 시간

```csharp
transform.position += Vector3.forward*speed*Time.deltaTime;
```

[이전 장](concepts.md) · [다음 장](examples.md)
