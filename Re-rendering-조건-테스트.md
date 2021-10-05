https://github.com/Ark-inflearn/inflearn-clone-front/issues/83

sprint 라고 할 수 있을지 모르겠지만
Ark 프로젝트 진행을 하다보니 기술부채를 쌓고 넘어갔던 문제들을 이번에 두 가지만 해결하고자 한다.
- re-rendering 조건
- 컴포넌트를 잘 분리하는 방법

위 두 가지는 독립적인 주제가 아닐 수 있다.
그렇지만 리렌더링 조건 부터 알아보겠다.

우선 알아보기 전에 내가 알고 있는 것을 미리 적어보려 한다.
내가 알기론 state(redux store 또는 useState)와 prop이 바뀌면 렌더링이 다시 되는 것으로 대략적으로 알고 있다.

그런데 내가 착각했던 것은 state나 prop에 영향을 직접적으로 받는(그 값을 사용하는) 컴포넌트만 바뀌는 줄 알았는데
이번에 이 글 맨 윗 부분링크인 이슈83에선 state를 직접 사용하지 않는 컴포넌트도 다시 렌더링이 되는 현상을 발견했다.
이번 기회에 확실히 컴포넌트가 렌더링이 다시 되는 조건을 명확히 알고 넘어가면 좋겠다는 생각이 들었다.

## re-rendering 조건
### class component
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FKzML6%2Fbtq4sqvpoxw%2FOUpVrbyEPt0h1NdNQJiba0%2Fimg.png)
1. state 변경이 있을 때
2. 새로운 props이 들어올 때
3. 부모 컴포넌트가 렌더링 될 때
4. shouldComponentUpdate에서 true가 반환될 때
- prop, state가 바뀌면 shouldComponentUpdate를 실행 시켜서 다시 렌더링 되게 함
5. forceUpdate가 실행될 때
- props나 state가 아닌 다른 값이 변경되었을 때 리렌더링을 하고 싶다면 그때 사용할 수 있는 메서드 이다.
  
### re-rendering test
1. state 변경이 있을 때

```javascript
// app.js
import TestPage from './components/TestPage';

const DivDiv = styled.div``;

function App() {
  const [test, setTest] = useState(0);
  function onClickButton() {
    setTest(prev => (prev += 1));
  }
  return (
    <div>
      <nav>
        <button onClick={onClickButton}>test button</button>
        {test}
      </nav>
      <header>
        <div>header</div>
        <div>header</div>
        <div>header</div>
        {/* <DivDiv>header</DivDiv> */}
      </header>
      <main>
        <TestPage />
      </main>
      <footer>
        <div>footer</div>
        <div>footer</div>
        <div>footer</div>
      </footer>
    </div>
  );
}

// TestPage.js
const TestPage = () => {
  return (
    <div>test</div>
  );
};

export default TestPage;
```
#### 주석을 풀지 않은 경우(styled-components 사용안함)
![](https://images.velog.io/images/gth1123/post/00be10af-d709-4800-941f-f856262aa390/image.png)
#### 주석을 풀고 styled-components 사용한 경우
![](https://images.velog.io/images/gth1123/post/36c36ef3-b846-4b74-bccb-f2213a2d2ca0/image.png)
- state값이 변하면 해당 컴포넌트의 최상위에 위치한 element가 re-rendering된다.
- import 된 컴포넌트도 re-rendering 된다.
- styled-components를 사용한 엘리먼트도 re-rendering된다.

2. prop이 바뀐 경우
- 테스트는 했으나 첨부는 하지 않겠다.
- 바뀐 prop이 적용되는 컴포넌트만 re-rendering 된다.

### 고찰
- state가 변화하면 styled-component를 사용한 모든 컴포넌트들이 re-rendering되기 때문에 이것이 성능에 얼마나 영향을 미치는지는 따로 확인할 방법을 생각해봐야할 것이다.
- 자칫 issue #83 만 생각해서 state가 변하면 모든 엘리먼트가 re-rendering되는 줄 알았는데 그것은 아니었다.
  - styled-component를 사용하거나
  - import 된 컴포넌트 이거나
  - 해당 페이지의 최상위에 위치한 컴포넌트들이 re-rendering 되는 것을 확인 할 수 있었다.

![](https://images.velog.io/images/gth1123/post/c14e2ecb-0d6a-49c1-aaa0-d86a60425123/image.png)

- 위 예제 코드에서 최상위 div대신 <></> 를 사용한 결과 이다.
최상위에 위치한 div가 사라지면서 그 아래에 있던 nav, header, main, footer 모두가 최상위에 위치되면서 state가 변함에 따라 nav, header, main, footer 모두 re-rendering되는 것을 확인 할 수 있었다.

사실 re-rendering을 고려해서 컴포넌트를 세세하게 작성하기엔 너무 불편할 것이다.
중요한 것은 이것이 성능에 얼마나 악영향을 미치는지 혹은 생각보다 너무 미미해서 티가 아에 안날정도일 수도 있다.

개인적으론 굳이 눈에 띄게 성능에 문제가 있는 경우가 아니라면 굳이 re-rendering을 꼼꼼하게 고려하지 않아도 될 것 같다.

### 참고
- https://seungddak.tistory.com/109
- [테스트 코드](https://github.com/TaehwanGo/playground/commit/e0fa5994ace82e68cd7dec125e26e8c13c919c42)
- [원문](https://velog.io/@gth1123/re-rendering-conditions)

### 나중에 읽어볼 글
- https://felixgerschau.com/react-rerender-components/