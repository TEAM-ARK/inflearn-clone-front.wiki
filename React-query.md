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
- query data에 'person'과 같은 특별한 key를 지정 할 수 있다( cache key)
- 쿼리가 실행 될 때 데이터가 같은 경우 캐싱이 되며 다를 경우 새로운 데이터를 가져온다
- 쿼리 key는 string이 아닌 array로도 가능하다
  - dynamic page의 각 페이지에서 데이터를 다룰 때 ['todos', 5]이와 같이 설정이 가능하다
- page에 접근 할 때 마다 react-query가 데이터를 자동으로 fetch 해준다
  - 여러 페이지를 브라우저에 켜 놓은 경우 다른 페이지에 있다가 탭을 눌러 접속하면 re-fetch를 자동으로 실행한다
- staleTime과 같은 옵션을 전역에서 사용하고 싶은 경우 _app.js에서 정의한 QueryClient 객체 인스턴스에서 파라미터 값으로 넣으면 된다
```typescript
const fetchPerson = async (): Promise<IPerson> => {
  const res = async fetch('/api/person');
  // need to do this with fetch since doesn't automatically throw errors axios and graphql-request do
  if (res.ok) { // 200 response
    return res.json();
  }
  throw new Error('Network response not ok'); // need to throw because react-query functions need to have error throw
}

const { isLoading, isError, error, data }: UseQueryResult<IPerson, Error> = useQuery<IPerson, Error, IPerson, string>(
  'person', // query key
  fetchPerson
```
- fetch를 정의하는 부분은 보통 fetchPerson과 같이 함수로 따로 정의한다
  - fetch를 사용하지 않고 axios를 사용하면 try / catch 문으로 정의가 가능하다
## dynamic page에서의 react-query
```typescript
const getPersonById = async(id: string | string[] | undefined): Promis<IPerson> => {
  if (typeof id === 'string') {
    const res = await fetch(`/api/person/${id}`);
    if(res.ok) {
      return res.json();
    }		
    throw new Error('error fetching user with id');
  }
  throw new Error('invalid id');
}

const PersonPage: FC = () => {
  const {
    query: { id },
  } = useRouter();

  const { isLoading, isError, error, data } = useQuery<IPerson, Error>(['person', id], () => getPersonById(id), {
    enabled: !!id, // enabled will stop a query from running, so will only call when id is available (dependent queries)
  });
}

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
- react-query의 key는 각 페이지에서 자신만의 key를 가진다
- 함수에 파라미터를 넘기고 싶을 경우에는 콜백함수로 넘긴다
- enabled가 false일 경우 react-query가 동작하지 않는다
- 페이지 안에 컴포넌트가 있고 페이지와 컴포넌트가 같은 key를 가질 경우 쿼리가 2번 불리어진다. staleTime을 설정해 놓으면 캐싱 된 값을 사용하므로 한 번만 불리어진다
- retry 옵션이 있으며 default는 3이다. 서버의 통신이 실패한 경우 몇 번까지 재시도를 할지 설정하는 옵션이다. retryTime으로 몇 초마다 실행할지도 설정이 가능하다
- 한 컴포넌트에서 react-query를 여러개 사용 할 경우 비동기로 동작한다
```typescript
const id = useQuery(getUserId);

const { isLoading, isError, error, data } = useQuery<IPerson, Error>(['person', id], () => getPersonById(id), {
  enabled: !!id,
});
```
- depending query는 쿼리를 동기적으로 동작하고 싶을때 사용한다. 위와 같이 설정하면 첫 번째 useQuery 훅이 실행되기까지 두 번째 훅은 동작하지 않는다
## 참고
[React tutorial](https://www.youtube.com/watch?v=KSi7KVc4IDU&list=PLzYM-WGWIJDTMei3yRgQtiDGlUdP1ydw3)  


[React query 서버 상태 관리](https://blog.rhostem.com/posts/2021-02-01T00:00:00.000Z)