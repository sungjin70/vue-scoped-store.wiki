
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



