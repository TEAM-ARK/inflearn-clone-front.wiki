# 컴파일러 변경으로 인한 refresh, build 시간 감소 비교
이번 next.js 12버전 업데이트에서 Babel 컴파일러에서 SWC(Rust) 컴파일러로 바뀌었다.

### TL;DR
#### refresh, build 시간 비교

- build time
  - 11버전 : 1분 50초(빌드에 걸리는 총 시간)
  - 12버전 : 1분 38초(빌드에 걸리는 총 시간)
- refresh time
  - 11버전 : 강의 만들기 -> 강의 정보 : 5.41초
  - 12버전 : 강의 만들기 -> 강의 정보 : 3.16초
  
  
### Refresh 시간 비교
  ![](https://images.velog.io/images/gth1123/post/7f2630f9-5278-48ac-9993-00527242ba83/%EB%85%B9%ED%99%94_2021_11_12_22_53_06_766.gif)
  
  강의 만들기 페이지 -> 강의 정보 페이지
  - 11버전 : 강의 만들기 -> 강의 정보 : 5.41초
  - 12버전 : 강의 만들기 -> 강의 정보 : 3.16초
  
  캐시때문에 페이지 이동시간을 비교해서 측정했다.
  생각보다 유의미한 차이를 보여주었다.
  next.js는 개발모드일 때 페이지 이동 시 매번 동적으로 페이지를 새로 만드는데 이때 컴파일러가 달라져서 속도가 빨리진 것이 체감이 되었다.
  
### Build 시간 비교
#### 버전 11
  ![](https://images.velog.io/images/gth1123/post/e3efcc15-488b-47d0-851d-0ca7a5670f88/build11_1.PNG)
  ![](https://images.velog.io/images/gth1123/post/dafc1311-eff7-4b82-be7d-a69a6035875f/build11_2.PNG)
  
#### 버전 12
  ![](https://images.velog.io/images/gth1123/post/eda024a8-49bd-4fa9-b0dc-483bccd7d5a8/build12_1.PNG)
  ![](https://images.velog.io/images/gth1123/post/afb8ede8-8c01-4cc7-8d6e-302f96b893cd/build12_2.PNG)
  
  
- 11버전 : 1분 50초(빌드에 걸리는 총 시간)
- 12버전 : 1분 38초(빌드에 걸리는 총 시간)
  
- 빌드에 포함된 항목
  - 타입체크
  - ESLint 에러 확인
  - 컴파일
  - 정적 페이지 생성


### 고찰
공식홈페이지나 유튜브로 홍보했던 것 처럼 드라마틱하게 3배 또는 5배까지 빨라지진 않았다.
컴파일이나 정적 페이지 생성에선 빨라진 것 같은데 타입체크나 ESLint 에러 확인 하는 부분은 별 차이가 없는 것 같았다.
시간측정을 손으로 스탑워치를 들고 측정한 것이기 때문에 정확하지 않을 수도 있다.


## 참고
- https://velog.io/@gth1123/Next.js-11-vs-12-%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC-%EB%B9%84%EA%B5%90