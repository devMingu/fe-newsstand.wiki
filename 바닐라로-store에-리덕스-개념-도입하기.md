## 시작에 앞서
3주차동안 열심히 뉴스스탠드 미션을 수행하기위해서 달려왔다. 기능구현에있어 아쉬운 부분이 많이있지만 코드를 리팩토링하는 시간을통해 더 많은것을 얻어갈 수 있다고 생각해서 4주차에는 store구현과 옵저버 패턴을 적용시켜 볼 예정이다.

## 참고 자료
https://keeper.tistory.com/27

## 이번 위키에서 다룰 내용
- 리덕스로 구현하는 store
- 옵저버 패턴

## 리덕스로 구현하는 store
자바스크립트의 프레임워크인 리액트를 사용해 프로젝트를 진행하다보면 일관된 상태관리의 어려움을 느끼고 Redux를 도입해 상태관리를하게된다.

### 리덕스는 다음으로 구성되어있다.
- Store: 스토어는 상태가 괸리되는 단 하나의 공간이다. 
- Action: 상태 변화를위해 어떤 액션을할지 나타내는 객체 (특정 액션을위한 type 지정이 필수다)
- Reducer: 액션이 발생하면 dispatch를 호출해 실제 액션을 일으키는 함수다.

❗️리액트에서는 Redux 라이브러리를 설치해 사용하면 된다. 그렇다면 바닐라자바스크립트에서도 사용해보고 싶다.

## 언론사 구독 상태를 관리하는 기존의 store
```javascript
class SubscribeState {
  // 객체나 map를 자료구조로.
  constructor() {
    this.subList = [];
  }

  // 구독 등록
  setSubscribeState(name, src) {
    this.subList.push([name, src]);
  }

  // 구독 해지
  setUnSubscribeState(name) {
    this.subList = this.subList.filter((item) => item[0] !== name);
  }

  // 현재 구독중인 상태
  getSubscribeState() {
    return this.subList;
  }

  // id값으로 구독중인지 확인
  getSubscribeByName(name) {
    return this.subList.filter((item) => item[0] === name);
  }
}

export const subscribeState = new SubscribeState();
```
사용자가 구독하는 언론사 정보를 담기위해 get, set 메소드를 만들었다. 이번 미션에서 언론사를 구독하는 상태만 관리한다면 나쁘지는 않을것 같았다.
그렇지만 다양한 상태들이 관리되고있고 여러개의 store를 만들어서 관리하는것은 일관되지 않을것 같다.

## 누구는 store에 누구는 state에... 전혀 관리되고있지 않은 이전의 상태관리.
![state와 store](https://github.com/devMingu/fe-newsstand/assets/96288558/50d9d151-ce3d-4c50-b0c8-b1dd9751114f)

## 하나의 store만 만들어서 전역적으로 상태관리를해보자
- 스토어: 상태 값들이 저장되어있는 공간
- 액션: 상태 변화를위해 어떤 액션을할지 나타내는 객체 (type 지정이 필수)
```javascript
{
  type: "ACTION", // type을 지정하면 리듀서가 type를 분류해서 알맞은 상태변화를 실행한다. (필수)
  payload: { 
    id: 123123123,
    name: "mingu",
  }
}
```
- 리듀서: 상태 변화를위해 액션을 수행하는 함수.
```javascript
function reducer(state, action) {
  switch (action.type) {
    // 구독하기
    case ACTION.SUBSCRIBE:
      return { ...state, subList: [...state.subList, action.data] };
    // 구독 해지하기
    case ACTION.UNSUBSCRIBE:
      return {
        ...state,
        subList: state.subList.filter((sub) => sub[0] !== action.data),
      };
    default:
      return { ...state };
  }
}
```
- Dispatch: 스토어의 내장함수로 수행할 액션을 인자로 받아 리듀서를 실행시켜 상태를 바꿔주는' 역할을 수행. (액션이 리듀서에 바로 접근하는 것이 아니다) 
  - 접근 순서: 스토어의 내장함수 action -> dispatch -> reducer -> 상태변경

### store를 생성하는 createStore함수
```javascript
function createStore(reducer) {
  let state;
  let handler = [];
  reducer(state, {
    type: "@@__init__@@",
  });

  return {
    dispatch: (action) => {
      state = reducer(state, action);
      handler.forEach((h) => {
        h();
      });
    },
    subscribe: (listener) => {
      handler.push(listener);
    },

    getState: () => state,
  };
}
```
- 옵저버 패턴에서 subscribe가 사용된다. 상태가 변경되면 구독중인 함수들은 실행되어짐.


### 실제 상태변화를 수행하는 reducer 함수
```javascript
const InitState = {
  subList: [],
  navTabView: {
    all_publisher: true,
    my_publisher: false,
  },
  currentView: {
    grid: true,
    list: false,
  },
  listPage: {
    currentContents: 1,
    currentCategory: 0,
    goBefore: false,
    first_page: 0,
  },
  gridPage: {
    selectedPage: 0,
  },
};

function reducer(state = InitState, action) {
  switch (action.type) {
    // 구독하기
    case ACTION.SUBSCRIBE:
      return { ...state, subList: [...state.subList, action.data] };
    // 구독 해지하기
    case ACTION.UNSUBSCRIBE:
      return {
        ...state,
        subList: state.subList.filter((sub) => sub[0] !== action.data),
      };
    // 생략...
    default:
      return { ...state };
  }
}
```

### actionCreator
actionCreator는 type과 data를 인자로 받아 action을 반환합니다
```javascript
export function actionCreator(type, data) {
  return {
    type: type,
    data,
  };
}
```

### 미션에 사용된 reudx
```javascript

const store = createStore(reducer);

// 언론사 구독하기
function setSubscribe(name, src) {
  store.dispatch(actionCreator(ACTION.SUBSCRIBE, [name, src]));
}

// 구독 해지하기
function setUnsubscribe(name) {
  store.dispatch(actionCreator(ACTION.UNSUBSCRIBE, name));
}
```

## 하나의 store에 관리하기에는 dispatch할게 너무 많다...
`js/store/state.js`에서 확인가능하다.

## 이전보다는 체계적으로 변한 것 같아서 다행이다
![스크린샷 2023-07-24 오후 9 52 57](https://github.com/devMingu/fe-newsstand/assets/96288558/d8997de9-94da-40b5-bde1-0ad6b513f6f3)

## 아 맞다 참고로 옵셔널체이닝 연산자를 이용해서 객체에 참조하는 값이 없을때 발생하는 에러를 조심하자.
아래 코드는 subList를 참조하지 못하는 경우를 고려해서 옵셔널 체이닝 연산자(?.)를 도입했다.
```javascript
// 구독중인지 확인
export function isSubscribe(name) {
  // 참조하는 값이 없을수도 있어서 옵셔널체이닝 연산자 사용.
  return store.getState()?.subList.some((sub) => sub[0] === name);
}

```
