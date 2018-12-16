# React란?

* 프론트엔드 라이브러리 
* 웹개발을 할때 DOM의 관리와 상태값 업데이트를 최소화하고 오직 기능개발에 집중할 수 있게 해준다.
  (비슷한 대표적으로 AngularJs, VueJs, React 등이 있다.)
* React는 사용자 인터페이스를 구축하기 위한 선언적이고 효육적이며 유연한 자바스크립트 라이브러리다. 
* React는 작고 분리된 조각으로 복잡한 UI를 작성할 수 있다. 
   https://reactjs.org/tutorial/tutorial.html?no-cache=1#overview
* 데이터가 변경되면 React는 효율적으로 구성요소를 업데이트하고 다시 랜더링 한다. (Virtual DOM)
   https://www.youtube.com/watch?v=muc2ZF0QIO4
* React Start Code
   https://codepen.io/gaearon/pen/oWWQNa?editors=0010
   컴포넌트를 호출할때 props를 이용해서 값을 전달 할 수 있다.    
* 인기있는 UI Framework 많음
   ex) Ant Design React
 


# React 시작하기
* create-react-app으로 시작하기
* Node.js 설치
   Create-reac-app 설치
   방법1) yarn > yarn global add create-react-app
   방법2) npm > npm install -g create-react-app


# React특징 

* JSX
  html과 비슷한 문법으로 작성하면 React.createElement를 사용하는 자바스크립트 형태로 변환시켜줌
  태그는 꼭 닫혀야 한다. 
  두 대 이상의 엘리먼트는 무조건 하나의 엘리먼트로 감싸져 있어야 한다. (<div></div> / <></> 등으로 전체를 감싸야 함)
  JSX내부에서 조건부 렌더링을 할때는 삼항연산자를 사용하거나 AND연산자를 사용한다.

* props / state
* Life Cycle


`class App extends Component {
  render() {
    return (
      <div>
        {
          1 + 1 === 2 
            ? (<div>맞아요!</div>)
            : (<div>틀려요!</div>)
        }
      </div>
    );
  }
}`