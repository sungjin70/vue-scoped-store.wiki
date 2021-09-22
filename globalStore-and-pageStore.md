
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




### direction

-Type: `'read' | 'write' | 'both'`

-Default: `both`

-Description: `상태를 공유하는 방향`

<details>
<summary>Usage with decoration</summary>
<p>

외부에서 변경된 상태 수신만 하도록 하는 예.
```ts
  @GlobalStore({direction:'read'})
  private myData = 'this is my data';
```
이 경우, myData값을 변경해도 다른 컴퍼넌트로 변경 사항이 전파되지 않는다. 하지만, 다른 컴포넌트에서의 변경 사항은 수신한다.

</p>
</details>  


<details>
<summary>Usage without decoration</summary>
<p>

외부에서 변경된 상태 수신만 하도록 하는 예.
`pageStore option`
```js
  data: function () {
    return {
      myData:'this is my data'
    }
  },
  pageStore:{
    myData:{
      direction:'read', 
    },
  }
```

`globalStore option`
```js
  data: function () {
    return {
      myData:'this is my data'
    }
  },
  globalStore:{
    myData:{
      direction:'read', 
    },
  }
```

`@GlobalStore decorator`
```js
@GlobalStore({direction:'read')
private myData = 'this is my data'
```

`@PageStore decorator`
```js
@PageStore({direction:'read')
private myData = 'this is my data'
```

이 경우, myData값을 변경해도 다른 컴퍼넌트로 변경 사항이 전파되지 않는다. 하지만, 다른 컴포넌트에서의 변경 사항은 수신한다.

</p>
</details> 


<br />

### path

-Type: `string`

-Default: `null`

-Description: `스토어 속성이름. 기본적으로 path를 설정할 필요 없으나, 경우에 따라 특정 속성 이름을 이미 다른 변수가 사용하고 있을 수 있다. 이 옵션을 이용해 스토어 송성 명을 명시적으로 지정 할 수 있다.`

<details>
<summary>Usage with decoration</summary>
<p>


</p>
</details>  


<details>
<summary>Usage without decoration</summary>
<p>

</p>
</details>  



<br />

### deep

-Type: `string`

-Default: `null`

-Description: `스토어 속성이름. 기본적으로 path를 설정할 필요 없으나, 경우에 따라 특정 속성 이름을 이미 다른 변수가 사용하고 있을 수 있다. 이 옵션을 이용해 스토어 송성 명을 명시적으로 지정 할 수 있다.`

<details>
<summary>Usage with decoration</summary>
<p>


</p>
</details>  


<details>
<summary>Usage without decoration</summary>
<p>

</p>
</details>  


<br />

### immediate

-Type: `string`

-Default: `null`

-Description: `스토어 속성이름. 기본적으로 path를 설정할 필요 없으나, 경우에 따라 특정 속성 이름을 이미 다른 변수가 사용하고 있을 수 있다. 이 옵션을 이용해 스토어 송성 명을 명시적으로 지정 할 수 있다.`

<details>
<summary>Usage with decoration</summary>
<p>


</p>
</details>  


<details>
<summary>Usage without decoration</summary>
<p>

</p>
</details>  



<br />

### onBeforeSend

-Type: `function(val:any, oldVal:any, options:{proceed:boolean})`

-Default: `undefined`

-Description: `스토어 속성이름. 기본적으로 path를 설정할 필요 없으나, 경우에 따라 특정 속성 이름을 이미 다른 변수가 사용하고 있을 수 있다. 이 옵션을 이용해 스토어 송성 명을 명시적으로 지정 할 수 있다.`

<details>
<summary>Usage with decoration</summary>
<p>


</p>
</details>  


<details>
<summary>Usage without decoration</summary>
<p>

</p>
</details>  



<br />

### onBeforeReceive

-Type: `function(val:any, oldVal:any, options:{proceed:boolean})`

-Default: `undefined`

-Description: `스토어 속성이름. 기본적으로 path를 설정할 필요 없으나, 경우에 따라 특정 속성 이름을 이미 다른 변수가 사용하고 있을 수 있다. 이 옵션을 이용해 스토어 송성 명을 명시적으로 지정 할 수 있다.`

<details>
<summary>Usage with decoration</summary>
<p>


</p>
</details>  


<details>
<summary>Usage without decoration</summary>
<p>

</p>
</details>  


<br />

### onReceived

-Type: `function(val:any)`

-Default: `undefined`

-Description: `스토어 속성이름. 기본적으로 path를 설정할 필요 없으나, 경우에 따라 특정 속성 이름을 이미 다른 변수가 사용하고 있을 수 있다. 이 옵션을 이용해 스토어 송성 명을 명시적으로 지정 할 수 있다.`

<details>
<summary>Usage with decoration</summary>
<p>


</p>
</details>  


<details>
<summary>Usage without decoration</summary>
<p>

</p>
</details>  

