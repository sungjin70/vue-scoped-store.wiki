

![architecture](https://github.com/sungjin70/vue-scoped-store/blob/main/CopedStore.m.png)


globalStore와 pageStore는 ScopedStore가 제공하는 주요 상태관리 컨테이너이다.
<br />
두 상태관리 컨테이너는 개념이나 사용 방법에 있어서 공통점이 많고 두 컨테이너 사이의 개념적인 차이는 상태가 유지되는 기간뿐이다.
<br />
globalStore에 의해 관리되는 상태는 어플리케이션이 종료될때까지 보존되는 반면 pageStore에 의해 관리되는 상태는 페이지 이동을 하면 사라진다.
<br />
이 차이를 제외하면 globalStore와 pageStore에서 사용할 수 있는 옵션이 같기 때문에 지원 속성들을 같이 나열하였다.



```
@GlobalStore와 @PageStore는 globalStore와 pageStore 컨테이너를 직접 다루지않고 
타입스크립트에서 간편하게 상태관리를 하기위한 데코레이터들이다. 
@GlobalStore와 @PageStore로 작성한 코드는 빌드 후에 
globalStore와 pageStore 컨테이너를 이용하는 자바스크립트로 변환된다.
```


>[API데모](https://github.com/sungjin70/vue-scoped-store-demo)는 ScopedStore의 전반적인 기능들을 보여준다. 
>여기서 설명하는 옵션들을 사용한 코드들을 API데모에서 확인 할 수 있다.


<br />

### direction

-Type: `'read' | 'write' | 'both'`

-Default: `both`

-Description: *상태의 흐름 방향을 설정. 기본적으로 속성들은 상태를 서로 송신과 수신을 하지만 필요에 따라 송신만 하거나 수신만하도록 할 수 있음.*

옵션 | 설명
------------ | -------------
both | 송신과 수신 모두 가능
read | 수신만 가능
write | 송신만 가능


<details>
<summary>Usage without a decorator</summary>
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
<summary>Usage with a decorator</summary>
<p>

외부에서 변경된 상태 수신만 하는 예.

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

-Description: *스토어 속성이름. 기본적으로 path를 설정할 필요 없으나, 경우에 따라 특정 속성 이름을 이미 다른 변수가 사용하고 있을 수 있다. 이 옵션을 이용해 스토어 속성 명을 명시적으로 지정 할 수 있다.*


<details>
<summary>Usage without a decorator</summary>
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
    private myData:"this data is being used for other purposes and is not shared",
    myAnotherData:"this property will be shared"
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
    myData:"this data is being used for other purposes and is not shared",
    myAnotherData:"this property will be shared"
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
<summary>Usage with a decorator</summary>
<p>

`@GlobalStore decorator 사용예`
```ts

@Component
class ComponentA extends Vue {
    @GlobalStore()
    private myData="this is myData"

}

...

@Component
class ComponentB extends Vue {

    private myData = "this data is being used for other purposes and is not shared"
	
    @GlobalStore({path:'myData'})
    private myAnotherData="this property will be shared"

}

```

`@PageStore decorator 사용예`
```ts

@Component
class ComponentA extends Vue {
    @PageStore()
    private myData="this is myData"

}

...

@Component
class ComponentB extends Vue {

    private myData = "this data is being used for other purposes and is not shared"
	
    @PageStore({path:'myData'})
    private myAnotherData="this property will be shared"

}

```
ComponentB에서 myAnotherData의 path를 myData로 지정해서 ComponentA의 myData와 데이터를 공유하는 예다

</p>
</details>  

<details>
<summary>세부경로(narrowed path)</summary>
<p>

*path의 또 다른 활용법으로 세부경로(narrowed path)가 있다. 세부경로는 컴마(.)를 사용해 오브젝트 멤버에 대한 위치를 전체 경로로 명시하는 것이다. 이 방법으로 오브젝트 안쪽의 특정 멤버의 값만 공유하게 할 수 있다*

```js
var ComponentA = new Vue({
  data: () => ({
	someObject:{
	  strVal:'',
	  numberVal:0,
	  nestedObj :{
		nestedStrVal:'',
		nestedNumberVal:0
	  }
	}
  }),
  pageStore:{
    someObject:{}
  }
})


```
위 소스처럼 someObject객체가 있다면 각 속성에 대하여 다음과 같은 path를 설정하는 것이 가능하다.
```
{path:'someObject.strVal'} 
{path:'someObject.numberVal'} 
{path:'someObject.nestedObj.nestedStrVal'} 
{path:'someObject.nestedObj.nestedNumberVal'} 
```
다음은 앞의 ComponentA와 상태를 공유하기 위해 세부경로를 이용하는 예다.
```js
var ComponentB = new Vue({
  data: () => ({
    myStrVar:''
  }),
  pageStore:{
    myStrVar:{path:'someObject.nestedObj.nestedStrVal'}
  }
})

```
ComponentB의 myStrVar 속성은 ComponentA의 someObject.nestedObj.nestedStrVal와 값을 공유한다.

</p>
</details>



<br />

### deep

-Type: `boolean`

-Default: `false`

-Description: *대상 속성 안에 중첩된 속성의 변화를 감시할지 여부. 내부적으로 ScopedStore는 속성값 변화를 감지하기 위해 Vue의 watch 옵션을 이용한다. deep은 watch의 인자로 사용되므로 더 자세한 내용을 알기 원한다면 본 문헌을 참고하기 바란다. [Vue에서 중첩 데이터를 감시하는 법](https://ui.toast.com/weekly-pick/ko_20190307)*

<details>
<summary>Usage without a decorator</summary>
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
<summary>Usage with a decorator</summary>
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

-Description: *[watch](https://kr.vuejs.org/v2/api/index.html#watch)의 immediate 옵션.*

<details>
<summary>Usage without a decorator</summary>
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
<summary>Usage with a decorator</summary>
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

### isPage

-Type: `boolean`

-Default: `false`

-Description: *컴포넌트가 페이지 인지 설정. pageStore 전용 옵션. isPage가 true면 pageStore로 관리되는 속성들은 해당 컴포넌트가 destory될 때 같이 소멸됨*

<details>
<summary>Usage without a decorator</summary>
<p>

`pageStore option`
```js
  pageStore:{
    isPage:true
	...
  }
```

</p>
</details>  


<details>
<summary>Usage with a decorator</summary>
<p>


`@Page decorator`
```ts  
@Page()
@Component
export default class extends Vue {
...
} 
```

</p>
</details>  



<br />

### onBeforeSend

-Type: `function(val:any, oldVal:any, options:{proceed:boolean})`

-Function Parameter: `val:변경된 데이터, oldVal: 변경 전 값, options: proceed의 값을 false로 설정하면 변경 값 전달을 하지 안음`

-Default: `undefined`

-Description: *공유할 데이터를 전달하기 직전에 호출되는 콜백함수.*
*ScopedStore는 속성 값은 변화를 감시하기 위해 [watch](https://kr.vuejs.org/v2/api/index.html#watch)를 이용한다. 따라서, onBeforeSend 콜백이 호출되는 시점을 watch의 handler가 호출되는 때와 동일하게 생각하면 된다.*

<details>
<summary>Usage without a decorator</summary>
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
	  //myData 값이 변경될 때마다 콜백이 호출됨
      onBeforeSend: function(val, oldVal, options) {
	    if (someCondition) {
	    //만약 이 코드가 실행되면 myData의 변경을 공유하지 않는다.
	      options.proceed = false;
	    }
        console.log('onBeforeSend for myData', val, oldVal, options);
      }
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
	  //myData 값이 변경될 때마다 콜백이 호출됨
      onBeforeSend: function(val, oldVal, options) {
	    if (someCondition) {
	    //만약 이 코드가 실행되면 myData의 변경을 공유하지 않는다.
	      options.proceed = false;
	    }
        console.log('onBeforeSend for myData', val, oldVal, options);
      }
    },
  }
```

</p>
</details>  


<details>
<summary>Usage with a decorator</summary>
<p>

`@PageStore decorator`
```ts
  @PageStore()
  private myData = 'my data'
  
  //myData 값이 변경될 때마다 콜백이 호출됨
  @PageStoreBeforeSend('myData')
  onBeforeSendMyData(val:any, oldVal:any, options:{proceed:boolean}) {
	if (someCondition) {
	  //만약 이 코드가 실행되면 myData의 변경을 공유하지 않는다.
	  options.proceed = false;
	}
    console.log('onBeforeSendMyData called', val, oldVal, options);
  }
	  
```


`@GlobalStore decorator`
```ts

  @GlobalStore()
  private myData = 'my data'
  
  //myData 값이 변경될 때마다 콜백이 호출됨
  @GlobalStoreBeforeSend('myData')
  onBeforeSendMyData(val:any, oldVal:any, options:{proceed:boolean}) {
	if (someCondition) {
	  //만약 이 코드가 실행되면 myData의 변경을 공유하지 않는다.
	  options.proceed = false;
	}
    console.log('onBeforeSendMyData called', val, oldVal, options);
  }

```

</p>
</details>  



<br />

### onBeforeReceive

-Type: `function(val:any, oldVal:any, options:{proceed:boolean})`

-Function Parameter: `val:새 데이터, oldVal: 현재 값, options: proceed의 값을 false로 설정하면 변경 값 수신하지 안음`

-Default: `undefined`

-Description: *다른 컴포넌트에서 발생한 변경이 수신 측 속성에 설정되기 직전에 호출되는 콜백함수.*

<details>
<summary>Usage without a decorator</summary>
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
	  //다른 컴포넌트의 myData 값이 변경될 때마다 콜백이 호출됨
      onBeforeReceive: function(val, oldVal, options) {
	    if (someCondition) {
	      //만약 이 코드가 실행되면 myData가 변경 내용을 수신하지 안는다.
	      options.proceed = false;
	    }
        console.log('onBeforeReceive for myData', val, oldVal, options);
      }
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
	  //다른 컴포넌트의 myData 값이 변경될 때마다 콜백이 호출됨
      onBeforeReceive: function(val, oldVal, options) {
	    if (someCondition) {
	    //만약 이 코드가 실행되면 myData가 변경 내용을 수신하지 안는다.
	      options.proceed = false;
	    }
        console.log('onBeforeReceive for myData', val, oldVal, options);
      }
    },
  }
```

</p>
</details>  


<details>
<summary>Usage with a decorator</summary>
<p>

`@PageStore decorator`
```ts
  @PageStore()
  private myData = 'my data'
  
  //다른 컴포넌트의 myData 값이 변경될 때마다 콜백이 호출됨
  @PageStoreBeforeReceive('myData')
  onBeforeReceiveMyData(val:any, oldVal:any, options:{proceed:boolean}) {
	if (someCondition) {
	  //만약 이 코드가 실행되면 myData가 변경 내용을 수신하지 안는다.
	  options.proceed = false;
	}
    console.log('onBeforeReceiveMyData called', val, oldVal, options);
  }
	  
```


`@GlobalStore decorator`
```ts

  @GlobalStore()
  private myData = 'my data'
  
  //다른 컴포넌트의 myData 값이 변경될 때마다 콜백이 호출됨
  @GlobalStoreBeforeReceive('myData')
  onBeforeReceiveMyData(val:any, oldVal:any, options:{proceed:boolean}) {
	if (someCondition) {
	  //만약 이 코드가 실행되면 myData가 변경 내용을 수신하지 안는다.
	  options.proceed = false;
	}
    console.log('onBeforeReceiveMyData called', val, oldVal, options);
  }

```

</p>
</details>  


<br />

### onReceived

-Type: `function(val:any)`

-Function Parameter: `val:변경된 데이터`

-Default: `undefined`

-Description: *다른 컴포넌트에서 발생한 변경을 수신 측 속성에 설정한 직후에 호출되는 콜백함수. 변경을 수신하는 속성이 포함된 컴포넌트의 콜백이 호출된다. 만약 onBeforeReceive 콜백에서 options.proceed를 false로 설정했다면 이 콜백은 호출되지 안는다*

<details>
<summary>Usage without a decorator</summary>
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
	  //다른 컴포넌트의 myData 값이 변경될 때마다 콜백이 호출됨
      onReceived: function(val) {
        console.log('onReceived for myData', val);
      }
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
	  //다른 컴포넌트의 myData 값이 변경될 때마다 콜백이 호출됨
      onReceived: function(val) {
        console.log('onReceived for myData', val);
      }
    },
  }
```

</p>
</details>  


<details>
<summary>Usage with a decorator</summary>
<p>

`@PageStore decorator`
```ts
  @PageStore()
  private myData = 'my data'
  
  //다른 컴포넌트의 myData 값이 변경될 때마다 콜백이 호출됨
  @PageStoreReceived('myData')
  onReceivedMyData(val:any) {
    console.log('onReceivedMyData called', val);
  }
	  
```


`@GlobalStore decorator`
```ts

  @GlobalStore()
  private myData = 'my data'
  
  //다른 컴포넌트의 myData 값이 변경될 때마다 콜백이 호출됨
  @PageStoreReceived('myData')
  onReceivedMyData(val:any) {
    console.log('onReceivedMyData called', val);
  }

```

</p>
</details>  

