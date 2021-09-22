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
이 경우, myData값을 변경해도 다른 컴퍼넌트로 변경 사항이 전파되지 않는다. 하지만, 다른 컴포넌트에서의 변경 사항은 수신한다.

</p>
</details>  


<details>
<summary>Usage with decoration</summary>
<p>

외부에서 변경된 상태 수신만 하도록 하는 예.

`@GlobalStore decorator`
```ts
@GlobalStore({direction:'read'})
private myData = 'this is my data'
```

`@PageStore decorator`
```ts
@PageStore({direction:'read'})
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
<summary>Usage without decoration</summary>
<p>
ComponentA와 ComponentB가 있고 myData 속성을 공유한다고 가정해보자.
공교롭게도 ComponentB에서는 myData라는 속성을 이미 다른 용도로 사용하고 있어서 myData라는 이름을 사용할 수 없는 경우가 생긴다면 path옵션을 이용해 이 상황을 해결할 수 있다.

`pageStore 사용예`
```js
var ComponentA = new Vue({
  data: () => ({
    myData:"this is myData"
  }),
  pageStore:{
    myData:{}
  }
})

...

var ComponentB = new Vue({
  data: () => ({
    myData:"this data is being used in another way",
	myAnotherData:""
  }),
  pageStore:{
    myAnotherData:{path:'myData'}
  }
})

```

`globalStore 사용예`
```js
var ComponentA = new Vue({
  data: () => ({
    myData:"this is myData"
  }),
  globalStore:{
    myData:{}
  }
})

...

var ComponentB = new Vue({
  data: () => ({
    myData:"this data is being used in another way",
	myAnotherData:""
  }),
  globalStore:{
    myAnotherData:{path:'myData'}
  }
})

```

ComponentB에서 myAnotherData의 path를 myData로 지정해서 ComponentA의 myData와 데이터를 공유하는 예다

</p>
</details>  


<details>
<summary>Usage with decoration</summary>
<p>

`@GlobalStore decorator 사용예`
```ts

@Component
class ComponentA extends Vue {
	@GlobalStore()
	private myData:"this is myData"

}

...

@Component
class ComponentB extends Vue {

	private myData:"this data is being used in another way"
	
	@GlobalStore({path:'myData'})
	private myAnotherData:""

}


```

`@PageStore decorator 사용예`
```ts

@Component
class ComponentA extends Vue {
	@PageStore()
	private myData:"this is myData"

}

...

@Component
class ComponentB extends Vue {

	private myData:"this data is being used in another way"
	
	@PageStore({path:'myData'})
	private myAnotherData:""

}

```

</p>
</details>  



<br />

### deep

-Type: `boolean`

-Default: `false`

-Description: `대상 속성 안에 중첩된 속성의 변화를 감시할지 여부.<br />내부적으로 ScopedStore는 속성값 변화를 감지하기 위해 Vue의 watch 옵션을 이용한다. deep은 watch의 인자로 사용되므로 더 자세한 내용을 알기 원한다면 본 문헌을 참고하기 바란다. [Vue에서 중첩 데이터를 감시하는 법](https://ui.toast.com/weekly-pick/ko_20190307)`

<details>
<summary>Usage without decoration</summary>
<p>

`pageStore option`
```js
  data: function () {
    return {
      myData:{
	    data1:'some data',
		someDeep: {
		  nestedData1:'nested data1',
		  nestedData2:'nested data2'
		}
	  }
    }
  },
  pageStore:{
    myData:{
      deep:true, 
    },
  }
```

`globalStore option`
```js
  data: function () {
    return {
      myData:{
	    data1:'some data',
		someDeep: {
		  nestedData1:'nested data1',
		  nestedData2:'nested data2'
		}
	  }
    }
  },
  globalStore:{
    myData:{
      deep:true, 
    },
  }
```

이 코드에서 myData안의 내부 속성값이 변경될 경우 기본적으로 ScopedStore는 감지하지 못한다.
```
myData.data1 = 'change some'
myData.someDeep.nestedData1 = 'change nested data1'
myData.someDeep.nestedData2 = 'change nested data2'
```
이런 경우 deep을 true로 설정하면 ScopedStore가 오브젝트의 내부 변화도 감지하여 상태 공유가 이루어진다.
[to-do 데모](https://github.com/sungjin70/scoped-store-todo-demo-wod)의 ToDoFilter.vue에서 deep 옵션을 사용하므로 참고하기 바란다.

</p>
</details>  


<details>
<summary>Usage with decoration</summary>
<p>

`@GlobalStore decorator`
```ts
@GlobalStore({deep:true})
private myData = {
	    data1:'some data',
		someDeep: {
		  nestedData1:'nested data1',
		  nestedData2:'nested data2'
		}
	  }
	  
```

`@PageStore decorator`
```ts
@PageStore({deep:true})
private myData = {
	    data1:'some data',
		someDeep: {
		  nestedData1:'nested data1',
		  nestedData2:'nested data2'
		}
	  }
	  
```
이 코드에서 myData안의 내부 속성값이 변경될 경우 기본적으로 ScopedStore는 감지하지 못한다.
```
myData.data1 = 'change some'
myData.someDeep.nestedData1 = 'change nested data1'
myData.someDeep.nestedData2 = 'change nested data2'
```
이런 경우 deep을 true로 설정하면 ScopedStore가 오브젝트의 내부 변화도 감지하여 상태 공유가 이루어진다.
[to-do 데모](https://github.com/sungjin70/scoped-store-todo-demo)의 ToDoFilter.vue에서 deep 옵션을 사용하므로 참고하기 바란다.

</p>
</details>  


<br />

### immediate

-Type: `boolean`

-Default: `false`

-Description: `watch의 immediate 옵션.`

<details>
<summary>Usage without decoration</summary>
<p>

`pageStore option`
```js
  data: function () {
    return {
      myData:'this is my data'
    }
  },
  pageStore:{
    myData:{
      immediate:true, 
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
      immediate:true
    },
  }
```

</p>
</details>  


<details>
<summary>Usage with decoration</summary>
<p>

`@GlobalStore decorator`
```ts
@GlobalStore({immediate:true})
private myData = 'this is my data'
	  
```

`@PageStore decorator`
```ts
@PageStore({immediate:true})
private myData = 'this is my data'
	  
```

</p>
</details>  



<br />

### onBeforeSend

-Type: `function(val:any, oldVal:any, options:{proceed:boolean})`

-Default: `undefined`

-Description: ``

<details>
<summary>Usage without decoration</summary>
<p>


</p>
</details>  


<details>
<summary>Usage with decoration</summary>
<p>

</p>
</details>  



<br />

### onBeforeReceive

-Type: `function(val:any, oldVal:any, options:{proceed:boolean})`

-Default: `undefined`

-Description: `스토어 속성이름. 기본적으로 path를 설정할 필요 없으나, 경우에 따라 특정 속성 이름을 이미 다른 변수가 사용하고 있을 수 있다. 이 옵션을 이용해 스토어 송성 명을 명시적으로 지정 할 수 있다.`

<details>
<summary>Usage without decoration</summary>
<p>


</p>
</details>  


<details>
<summary>Usage with decoration</summary>
<p>

</p>
</details>  


<br />

### onReceived

-Type: `function(val:any)`

-Default: `undefined`

-Description: `스토어 속성이름. 기본적으로 path를 설정할 필요 없으나, 경우에 따라 특정 속성 이름을 이미 다른 변수가 사용하고 있을 수 있다. 이 옵션을 이용해 스토어 송성 명을 명시적으로 지정 할 수 있다.`

<details>
<summary>Usage without decoration</summary>
<p>


</p>
</details>  


<details>
<summary>Usage with decoration</summary>
<p>

</p>
</details>  

