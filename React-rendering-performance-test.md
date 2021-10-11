이번에 styled components를 사용 시 re-rendering 되는 것을 확인했다.
하지만 react에서 re-rendering 되는 것과 실제 브라우저에서 re-rendering 되는 것을 달랐다.
virtual dom이 실제로 변경된 영역만 re-rendering을 하도록 한다.
그래도 react에서 re-rendering 영역으로 잡히는 것은 그 함수를 다시 실행하면서 실행되는 자바스크립트 코드양이 많아지는 것과 같다.
이것이 실제로 성능에 얼마나 차이가 있는지 테스트를 해보려 한다.

이번에 렌더링 관련해서 개선한 코드를 적용하기 전과 적용 후의 성능을 측정해보았다.

### 개선 전 코드로 테스트
![](https://images.velog.io/images/gth1123/post/0e26bc5e-98bb-4bce-954e-ddd2ae29630f/%EC%88%98%EC%A0%95%EC%A0%84%EB%85%B9%ED%99%94.gif)

#### 크롬 개발자 도구 React Profiler
![](https://images.velog.io/images/gth1123/post/b62020de-4acd-47bb-90b4-5ba7a0dd2da2/%EB%A0%8C%EB%8D%94%EB%A7%81%EC%88%98%EC%A0%95%EC%A0%84.PNG)

#### 크롬 개발자 도구 Performance
![](https://images.velog.io/images/gth1123/post/a28737c9-fade-4fd5-b4b7-96e389f5a011/%EB%A0%8C%EB%8D%94%EB%A7%81%EC%88%98%EC%A0%95%EC%A0%842.PNG)


### 개선 후 코드로 테스트
![](https://images.velog.io/images/gth1123/post/56a23a84-7dd1-4ec7-bef3-59708a80dffb/%EC%88%98%EC%A0%95%ED%9B%84%EB%85%B9%ED%99%94.gif)

#### 크롬 개발자 도구 React Profiler
![](https://images.velog.io/images/gth1123/post/1ef3f71d-b002-4e94-a674-fb976445a75e/%EB%A0%8C%EB%8D%94%EB%A7%81%EC%88%98%EC%A0%95%ED%9B%84.PNG)

#### 크롬 개발자 도구 Performance
![](https://images.velog.io/images/gth1123/post/297d82ed-44e8-4592-b22f-0aaabc6aa041/%EB%A0%8C%EB%8D%94%EB%A7%81%EC%88%98%EC%A0%95%ED%9B%841.PNG)


### 비교 및 분석

- 지난번 [렌더링 관련 글](https://velog.io/@gth1123/re-rendering-conditions)에서 알아봤지만 실제로 브라우저에서 렌더링 되는 부분에서 차이는 없었다.

#### 실제 렌더링 표시
##### 개선 전 코드로 실제 렌더링
![](https://images.velog.io/images/gth1123/post/439c9954-e500-4db6-a3fb-1f51930444a5/%EC%88%98%EC%A0%95%EC%A0%84%EC%8B%A4%EC%A0%9C%EB%A0%8C%EB%8D%94%EB%A7%81.gif)


##### 개선 후 코드로 실제 렌더링
![](https://images.velog.io/images/gth1123/post/0f837353-8e93-4688-b1d1-1196013f4907/%EC%88%98%EC%A0%95%ED%9B%84%EC%8B%A4%EC%A0%9C%EB%A0%8C%EB%8D%94%EB%A7%81.gif)

그러나 성능 테스트를 해보면 유의미한 차이가 났다.
리액트 프로파일러로 측정한 경우엔 10배정도 차이가 났고
브라우저에서 성능테스트를 한 경우 3~4배 차이가 났다.

사람이 부드럽게 느끼는 프레임이 60Hz, 16.7ms인점을 감안하면
개선 전 코드의 렌더링 시간은 약 47ms, 약 21Hz로 매우 느린반면

개선 후 코드의 렌더링 시간은 약 11.3ms, 약 88Hz로 상당히 부드러운 편이었다.

##### 개선 전 코드에 useMemo 사용
![](https://images.velog.io/images/gth1123/post/66d5883e-9100-4b77-8288-61a266fa404a/%EC%88%98%EC%A0%95%EC%A0%84%EC%97%90useMemo.gif)

![](https://images.velog.io/images/gth1123/post/8cde2551-9c08-476c-9613-00bb488b218d/%EA%B0%9C%EC%84%A0%EC%A0%84%EC%97%90useMemo.PNG)

![](https://images.velog.io/images/gth1123/post/eb36223e-1a6d-45f6-ab69-d8c9439f26a7/image.png)

```typescript
          useMemo(() => {
            return lectureData.courseInfo?.category?.map((item) => (
              <CourseCommonButton
                key={item.id}
                id={item.id}
                text={item.name}
                selectedId={selectedCategoryId}
                setSelectedId={setSelectedCategoryId}
              />
            ));
          }, [lectureData.courseInfo?.category, selectedCategoryId])
```

- useMemo를 적용한 부분은 re-rendering이 되지 않았고 렌더링 시간도 줄어들었다.
  - 리액트 프로파일러 : 10ms -> 6~8ms로 약간 줄어든 모습을 보였다.
  - 크롬 퍼포먼스 : 48ms -> 31.4ms
- 헤더 쪽 까지 useMemo를 사용하진 않았으니 모든 styled-components가 적용된 부분에 useMemo를 적용한다면 더 줄어들 것으로 보인다.

### 결론
 렌더링이 느린 것이 체감이 되어 최적화를 해야된다면 styled components를 사용한 곳엔 전부 useMemo를 사용하거나 컴포넌트 분리 시 최대한 useState를 사용을 자제하고 useRef를 사용하는 것이 좋을 것 같다.

### 관련 글 링크
- https://github.com/Ark-inflearn/inflearn-clone-front/issues/83
- https://github.com/Ark-inflearn/inflearn-clone-front/issues/88
- https://github.com/Ark-inflearn/inflearn-clone-front/wiki/Re-rendering-%EC%A1%B0%EA%B1%B4-%ED%85%8C%EC%8A%A4%ED%8A%B8
- [원문](https://velog.io/@gth1123/React-rendering-performance-test)