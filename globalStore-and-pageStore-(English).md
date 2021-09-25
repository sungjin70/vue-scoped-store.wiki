
ScopedStore has two major containers for managing state, which are globalStore and pageStore.
<br />
The two state management containers have a lot in common in terms of concepts and ways of use.
<br />
The conceptual difference between the two is the period during which the state is maintained.
<br />
The state managed by the globalStore is retained until the application is terminated, while the state managed by pageStore disappears when a page is moved to another page.
<br />
Except for this difference, the support properties are listed once because the options available on the globalStore and the pageStore are the same.


```
@GlobalStore and @PageStore are decorators for easy state management in TypeScripts 
without directly dealing with globalStore and pageStore containers.
Source code written using @GlobalStore and @PageStore is converted into 
JavaScript code using globalStore and pageStore containers after build.
```


>[API demo](https://github.com/sungjin70/vue-scoped-store-demo) introduces the overall functionalities of the ScopedStore.
>Options described herein can also be found in the source of [the API demo](https://github.com/sungjin70/vue-scoped-store-demo).


<br />

### direction

-Type: `'read' | 'write' | 'both'`

-Default: `both`

-Description: *Sets the direction in which the state flows; by default, properties exchange states with each other, but only transmit or receive as needed.*

<details>
<summary>Usage without a decorator</summary>
<p>

An example of receiving only.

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
In this case, changes to myData values do not spread to other components, however changes that happen in other components are received.

</p>
</details>  


<details>
<summary>Usage with a decorator</summary>
<p>

An example of receiving only.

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

In this case, changes to myData values do not spread to other components, however changes that happen in other components are received.

</p>
</details> 


<br />

### path

-Type: `string`

-Default: `null`

-Description: *Specify a store name; it is not necessary to set `path` by default because the name of a property becomes its store name, but in some cases, a specific property name may already be used by another. this option allows you to explicitly specify the name of a store property.*

*Path can be expressed as a narrowed path for object members using a comma (.) as well as a basic property name. the narrowed path allows only the value of the specific member inside a object to be sent and received*

```
private someObject = {
  strVal:'',
  numberVal:0,
  nestedObj :{
    nestedStrVal:'',
    nestedNumberVal:0
  }
}
```
Say there is an object of this structure, it is possible to set the following path.
```
{path:'someObject.strVal'} 
{path:'someObject.numberVal'} 
{path:'someObject.nestedObj.nestedStrVal'} 
{path:'someObject.nestedObj.nestedNumberVal'} 
```


<details>
<summary>Usage without a decorator</summary>
<p>
Suppose that there is ComponentA and ComponentB and they share a myData property.
Coincidentally, ComponentB already uses the property named myData for other purposes, so if the name myData is not available, you can use the path option to resolve this scenario.

`pageStore container`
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

`globalStore container`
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

This is an example of sharing data with myData of ComponentA by specifying `path` of myAnotherData as myData in ComponentB.

</p>
</details>  


<details>
<summary>Usage with a decorator</summary>
<p>

`@GlobalStore decorator`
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

`@PageStore decorator`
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

This is an example of sharing data with myData of ComponentA by specifying `path` of myAnotherData as myData in ComponentB.

</p>
</details>  



<br />

### deep

-Type: `boolean`

-Default: `false`

-Description: *Set whether to monitor changes in the properties nested within the target property. Internally, ScopedStore uses Vue's watch option to detect changes in property values. deep is used as a parameter in watch, so please refer to this document if you want to know more details.. [How to Watch Deep Data Structures in Vue](https://michaelnthiessen.com/how-to-watch-nested-data-vue/)*



<details>
<summary>Usage without a decorator</summary>
<p>

`pageStore container`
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

`globalStore container`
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

When the internal property value in myData is changed in this code, basically the ScopedStore cannot detect it.
```
myData.data1 = 'change some'
myData.someDeep.nestedData1 = 'change nested data1'
myData.someDeep.nestedData2 = 'change nested data2'
```
In this case, if the deep is set to true, ScopedStore detects and shares any changes within the object.
You can see an example of using deep in ToDoFilter.vue of the [to-do demo](https://github.com/sungjin70/scoped-store-todo-demo-wod).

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

When the internal property value in myData is changed in this code, basically the ScopedStore cannot detect it.
```
myData.data1 = 'change some'
myData.someDeep.nestedData1 = 'change nested data1'
myData.someDeep.nestedData2 = 'change nested data2'
```
In this case, if the deep is set to true, ScopedStore detects and shares any changes within the object.
You can see an example of using deep in ToDoFilter.vue of the [to-do demo](https://github.com/sungjin70/scoped-store-todo-demo-wod).

</p>
</details>  


<br />

### immediate

-Type: `boolean`

-Default: `false`

-Description: *the immediate option of the [watch](https://vuejs.org/v2/api/#watch)*

<details>
<summary>Usage without a decorator</summary>
<p>

`pageStore container`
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

`globalStore container`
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

-Description: *Set whether the component is a page. PageStore only option. If the isPage is true, any properties managed by the pageStore disappear together when the component is destroyed.*

<details>
<summary>Usage without a decorator</summary>
<p>

`pageStore container`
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


`@PageStore decorator`
```ts
  @AsPage()
  private isPage = true
	  
```

</p>
</details>  



<br />

### onBeforeSend

-Type: `function(val:any, oldVal:any, options:{proceed:boolean})`

-Function Parameter: `**val**:new value, **oldVal**: old value, options: If you set the _**proceed**_ property to false, the change will be not delivered.`

-Default: `undefined`

-Description: *OnBeforeSend is a callback function called immediately before delivering data to be shared. *
*ScopedStore uses [watch](https://vuejs.org/v2/api/#watch) to monitor changes in a property. Accordingly, the time point at which the onBefore Send callback is called may be considered the same as when the [watch](https://vuejs.org/v2/api/#watch) handler is called.*

<details>
<summary>Usage without a decorator</summary>
<p>

`pageStore container`
```js
  data: function () {
    return {
      myData:'this is my data'
    }
  },
  pageStore:{
    myData:{
	  //this callback is called whenever myData's value changes
      onBeforeSend: function(val, oldVal, options) {
	    if (someCondition) {
	      //If this code is executed, the change will not be shared.
	      options.proceed = false;
	    }
        console.log('onBeforeSend for myData', val, oldVal, options);
      }
    },
  }
```

`globalStore container`
```js
  data: function () {
    return {
      myData:'this is my data'
    }
  },
  globalStore:{
    myData:{
	  //this callback is called whenever myData's value changes
      onBeforeSend: function(val, oldVal, options) {
	    if (someCondition) {
	      //If this code is executed, the change will not be shared.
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
  
  //this callback is called whenever myData's value changes
  @PageStoreBeforeSend('myData')
  onBeforeSendMyData(val:any, oldVal:any, options:{proceed:boolean}) {
	if (someCondition) {
	  //If this code is executed, the change will not be shared.
	  options.proceed = false;
	}
    console.log('onBeforeSendMyData called', val, oldVal, options);
  }
	  
```


`@GlobalStore decorator`
```ts

  @GlobalStore()
  private myData = 'my data'
  
  //this callback is called whenever myData's value changes
  @GlobalStoreBeforeSend('myData')
  onBeforeSendMyData(val:any, oldVal:any, options:{proceed:boolean}) {
	if (someCondition) {
	  //If this code is executed, the change will not be shared.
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

-Description: *다른 컴포넌트에서 발생한 변경을 수신 측 속성에 설정하기 직전에 호출되는 콜백함수. 변경을 수신하는 속성이 포함된 컴포넌트의 콜백이 호출된다.*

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

