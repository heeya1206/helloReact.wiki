# React란?

* 프론트엔드 라이브러리 
* 지속해서 데이터가 변화하는 대규모 애플리케이션을 구축하기 위한용도로 만들어짐
* 웹개발을 할때 DOM의 관리와 상태값 업데이트를 최소화하고 오직 기능개발에 집중할 수 있게 해준다.
  (비슷한 대표적으로 AngularJs, VueJs, React 등이 있다.)
* React는 사용자 인터페이스를 구축하기 위한 선언적이고 효율적이며 유연한 자바스크립트 라이브러리다. 
* React는 작고 분리된 조각으로 복잡한 UI를 작성할 수 있다. 
   https://reactjs.org/tutorial/tutorial.html?no-cache=1#overview
* 데이터가 변경되면 React는 효율적으로 구성요소를 업데이트하고 다시 랜더링 한다. (Virtual DOM)
   * https://d2.naver.com/helloworld/9297403
   * https://www.youtube.com/watch?v=muc2ZF0QIO4
   * Virtual DOM은 Dom의 변화를 최소화 시켜주는 역할을 한다.
* React Start Code
   * https://codepen.io/gaearon/pen/oWWQNa?editors=0010
   * 컴포넌트를 호출할때 props를 이용해서 값을 전달 할 수 있다.    
* 인기있는 UI Framework 많음
   ex) Ant Design React
 
# React 시작하기
* create-react-app으로 시작하기
   * https://facebook.github.io/create-react-app/
   * react팀에서 제공한 boilerplate로 react기본 구조가 잡혀 있어 사용하기 편리함  
* Node.js 설치
* Create-react-app 설치
   * 방법1) yarn > yarn global add create-react-app
   * 방법2) npm > npm install -g create-react-app
* create-react-app hello_react
* cd hello_react 
* yarn start 또는 npm start 


# Virtual DOM
> https://d2.naver.com/helloworld/9297403

> JSX문법을 사용한 render()호출을 하면 VirtualDOM을 만든다.
> ` ReactDOM.render(`
`       <App/>,`
`     document.getElementById('root')`
`   )`

> 앞의 코드의 JSX문법을 변환하면 아래와 같은 javascript코드가 만들어진다.
> render()함수를 호출할때 React.createElement(App) 객체를 파라메터로 전환하며, render()함수는 React에서 사용하는 타입의 컴포넌트를 사용한다.
> ` ReactDOM.render(`
`     React.createElement(App)`
`   , document.getElementById('root'));`



# React특징 

* JSX
  * html과 비슷한 문법으로 작성하면 React.createElement를 사용하는 자바스크립트 형태로 변환시켜줌
  * 태그는 꼭 닫혀야 한다. 
  * 두 개 이상의 엘리먼트는 무조건 하나의 엘리먼트로 감싸져 있어야 한다. (`<div></div> 또는 <></>` 등으로 전체를 감싸야 함)
  * JSX내부에서 조건부 렌더링을 할때는 삼항연산자를 사용하거나 AND연산자를 사용한다.
    (https://github.com/heeya1206/helloReact/blob/master/hello-react/src/Sample.js)

* 컴포넌트 
  * react는 컴포넌트 단위로 구성됨 ( 재사용 및 읽기 쉬운 코드를 위해 )

* props / state
  * props : 부모 컴포넌트가 자식에게 주는 값으로 자식컴포넌트에서는 props를 받아오기만 하고 수정이 불가하다.
  * state : 내부에서 선언하며 내부에서 값을 변경할 수 있다.

* Life Cycle
  * 컴포넌트가 브라우저에서 나타날때, 사라질때, 업데이트 될 때 호출되는 API
  * 컴포넌트 초기 생성 
     * constructor : 컴포넌트가 새로 만들어질때마다 호출 
     * componentDidMount : 컴포넌트가 화면에 나타나게 됐을때 호출, 외부라이브러리 연동, ajax요청, DOM의 속성을 읽거나 직접변경하는 작업을 진행함 
  * 컴포넌트 업데이트 
    * shouldComponentUpdate : 변화가 발생한 부분만 감지하기 위해서 Virtual Dom에 한번 그리는 작업을 하는데 CPU처리량을 줄여주기 위해서 VirtualDOM에 리랜더링하는 것도 불필요한 경우에 방지하기 위해 사용한다. 이 함수는 기본적으로 true를 반환하고 조건에 따라 false를 반환하면 해당 조건에는 render함수를 호출하지 않는다.
    * componentWillUpdate : shouldComponentUpdate에서 true를 반환할 때만 호출된다. 
    * componentDidUpdate : render()를 호출하고 난 다음에 발생한다. 이 시점에서는 this.props.와 this.state가 바뀌어 있고 이전값인 prevProps, prevState를 조회할 수 있다. 
  * 컴포넌트 제거
    * componentWillUnmount : 이벤트를 제거하고 만약 setTimeout을 걸은 것이 있다면 clearTimeout을 통해 제거한다. 



# React 에 디자인 입히기
 * 컴포넌트단위로 디자인 

# React 에서 API 호출하기

# React 라우터
 

# 참고 
https://d2.naver.com/helloworld/9297403
