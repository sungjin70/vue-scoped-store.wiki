
globalStore와 pageStore의 ScopedStore가 제공하는 주요 상태관리 컨테이너입니다.
ScopedStore has two major containers for managing state, which are globalStore and pageStore.
<br />
두 상태관리 옵션은 개념이나 사용 방법에 있어서 공통점이 많다.
The two status management options have a lot in common in terms of concepts and ways of use.
<br />
두 옵션 사이의 개념적인 차이는 상태가 유지되는 기간이다.
The conceptual difference between the two options is the period during which the state is maintained.
<br />
globalStore에 의해 관리되는 상태는 어플리케이션이 종료될때까지 보존되는 반면 pageStore에 의해 관리되는 상태는 페이지 이동을 하면 사라진다.
The state managed by globalStore is retained until the application is terminated, while the state managed by pageStore disappears when the page is moved.
<br />
이 차이를 제외하면 globalStore와 pageStore에서 사용할 수 있는 옵션이 같기 때문에 동일한 테이블에 지원 속성들을 나열하였다.



|   속성 이름    |     설명      | 사용 가능한 값 |     sample    |
| ------------- | ------------- | ------------- | ------------- |
| direction | 상태를 공유하는 방법  | read / write / both<br />default:both |  direction:'read'  |
| path  | 속성 경로. 컴포넌트 안에 선언된 변수이름과 공유하는 변수이름 달라야 할 경우 사용 | 공유 속성 경로<br />default:null |  path:'myPropertyName'  |
| deep | 중첩된 변수들의 변화를 감시할지여부  | true / false<br />default:false |    |
| immediate | watch의 옵션 | true / false<br />default:false |    |
| onBeforeSend | 속성 값을 전송하기 직전에 발생하는 콜백 | function(val:any, oldVal:any, options:{proceed:boolean}) | |
| onBeforeReceive | 속성 값을 수신하기 전에 발생하는 콜백 | function(val:any, oldVal:any, options:{proceed:boolean}) | |
| onReceived | 속성 값을 수신한 후 발생하는 콜백 | function(val:any) | |


###direction
-Type: `'read' | 'write' | 'both'`
-Default: 'both`
-Description: 상태를 공유하는 방법 
<details>
<summary>Usage</summary>
<p>

```c#
public class Order
{
    public int OrderId { get; set; }
    public int CustomerId { get; set; }

    public List<int> Products { get; set; }
}
\```

</p>
</details>  



