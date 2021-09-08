# Part 1 - Queries
## React-query
 - 데이터 fetching 라이브러리
 - props를 사용하지 않고 데이터의 캐싱이 가능
 - infinite 쿼리 제공
 - mutation을 사용하여 캐시를 직접 관리
 - dev tool 제공

## React-query with nextjs
```typescript
const reactQueryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 1000,
    }
  }
})

const MyApp: FC<AppProps> = ({ Component, pageProps }): AppProps) => {
  return (
    <QueryClientProvider client={reactQueryClient}>
      <ReactQueryDevtools initialIsOpen={false} />
      <Component {...pageProps} />
    </QueryClientProvider>
  )
}
```
 - nextjs에서 react-query 사용시 _app.js 페이지를 QueryClientProvider로 감싸야 한다
 - ReactQueryDevtools로 감싸면 dev tools의 사용이 가능하다
   - 브라우저 아래에 꽃 모양이 생기며 누르면 dev tools를 사용하여 데이터의 추적 및 캐싱 여부의 확인이 가능하다
   - key의 값에 따라 어떠한 데이터가 들어있는지 확인이 가능하다

## React-query의 3가지 주요 기능
 1. queries: 비동기 데이터를 받아오기 위한 기능
 2. mutation: post/update/delete의 요청을 위한 기능
 3. queries cache: 데이터 캐싱  


 
 - staleTime: 기본 쿼리가 stale 상태가 되기까지 소요되는 시간, default는 바로 stale 상태로 변함
 - cacheTime: inactive 쿼리가 캐시에서부터 삭제되기까지 소요되는 시간, default는 5분
   - inactive: 캐싱되어 있는 데이터가 사용되고 있지 않을 경우 inactive 상태가 된다 -> 캐시 데이터의 사용 여부 확인
   - stale: stale 상태가 되면 데이터를 더 이상 사용하지 못하며 re-fetch를 해야 사용 할 수 있다 -> re-fetch의 필요 여부 확인
```typescript
// get request
const { isLoading, isError, error, data }: UseQueryResult<IPerson, Error> = useQuery<IPerson, Error, IPerson, string>(
  'person', // query key
  async () => {
    const res = await fetch('/api/person');
    return res.json();
  }, {
    staleTime: 5 * 1000,
    cacheTime,
    select: (person) => person.name // 원하는 person 데이터만 응답으로 넘길 수 있음, 3번째 타입을 string으로 변경해줘야 함
    // 보통은 설정하지 않고 default로 사용함
  }
);

if (isLoading) {
  return (
    <div>
      <p>Loading...</p>
    </div>
  )
}

if (isError) return <p> Error is {error?.message}</p>;

return (
  <>
    <p>{data?.id}</p>
    <p>{data?.name}</p>
    <p>{data?.age}</p>
  </>
)
```

 - 