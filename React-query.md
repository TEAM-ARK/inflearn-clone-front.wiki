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