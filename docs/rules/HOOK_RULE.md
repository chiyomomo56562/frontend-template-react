# Hook Rules (Implementation Patterns)

이 문서는 React Query를 사용한 서버 상태 관리의 **구체적인 코드 패턴**을 정의합니다. 계층 간 호출 금지 규정 등 상위 정책은 [ARCHITECTURE.md](../ARCHITECTURE.md)를 참조하십시오.

## 1. Query Patterns (Server Data Fetching)

### Query Key Management
- 모든 Query Key는 일관성을 위해 배열 형태를 사용하며, 기능명과 파라미터를 포함합니다.
- 예: `['books', params]`, `['books', 'detail', id]`

### Implementation Example
```ts
export const useBooksQuery = (params: GetBooksParams) => {
  return useQuery({
    queryKey: ['books', params],
    queryFn: async () => {
      const data = await getBooks(params);
      // 필수: ARCHITECTURE.md의 단방향 흐름에 따라 Mapper 사용
      return data.map(mapBook);
    },
  });
};
```

## 2. Mutation Patterns (Data Changes)

### Side Effect Handling
- Mutation 성공 시에는 반드시 관련 Query를 무효화(Invalidation)하여 데이터를 최신화합니다.

### Implementation Example
```ts
export const useCreateBookMutation = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: createBook,
    onSuccess: () => {
      // 관련 쿼리 키 무효화
      queryClient.invalidateQueries({ queryKey: ['books'] });
    },
  });
};
```

## 3. Naming Conventions (Strict)

### 3.1 Function Naming (Hooks)
- **Standard**: 모든 커스텀 훅은 `use` 접두사를 사용하며, 성격에 따라 `Query` 또는 `Mutation` 접미사를 **무조건** 붙입니다.
    - **Query**: `use{Action}Query` (예: `useBooksQuery`, `useBookDetailQuery`)
    - **Mutation**: `use{Action}Mutation` (예: `useCreateBookMutation`, `useRentBookMutation`)
- **Forbidden (Wrapper Pattern)**: 여러 훅을 하나의 객체로 묶어 반환하면서 `Mutation` 접미사를 제거하는 패턴(예: `useBookActions` -> `rentBook`)은 **엄격히 금지**합니다. 모든 훅은 개별적으로 export 되어야 합니다.

### 3.2 File Naming
- **Single Hook File**: 파일 내에 단일 훅만 존재하는 경우, 훅 이름과 파일명을 일치시킵니다.
    - 예: `useBooksQuery.ts`, `useCreateBookMutation.ts`
- **Grouped Hook File (Actions)**: 동일 도메인의 여러 훅을 한 파일에 관리할 경우, `{Entity}Actions.ts` 형식을 사용합니다.
    - 예: `useBookActions.ts` (내부에는 `useRentBookMutation`, `useReturnBookMutation` 등이 포함됨)

## 4. Hook Internal Structure

- Hook 내부에서 복잡한 데이터 가공을 하지 않습니다. 가공이 필요한 경우 `mapper.ts`나 `utils/`를 활용하십시오.
- 여러 API 호출이 필요한 경우 `useQueries` 또는 별도의 `Logic` 훅으로 추상화합니다.

## 5. Hook Consolidation Policy (Grouping)

- **원칙**: 불필요한 파일 파편화를 방지하고 응집도를 높이기 위해, 아래 조건 충족 시 하나의 파일로 통합합니다.
- **통합 기준**:
  1. **동일 엔티티(Entity)**: 동일한 도메인 객체를 다루는 경우.
  2. **동일 생명주기(Lifecycle)**: 동일한 컴포넌트나 페이지 내에서 함께 사용되는 경우.
- **파일 예시 (`useBookActions.ts`)**:
  ```ts
  // [CORRECT] 역할과 엔티티가 명확한 파일명 내에서 개별 훅으로 분리
  export const useBooksQuery = () => { ... };
  export const useCreateBookMutation = () => { ... };
  export const useDeleteBookMutation = () => { ... };
  ```

- **Forbidden Example (Wrapper Hook 패턴 금지)**:
  ```ts
  // [WRONG] 하나의 훅으로 묶어서 Mutation 접미사를 숨기는 행위
  export const useBookActions = () => {
    const createMutation = useMutation(...);
    return {
      createBook: createMutation.mutate // X: Mutation 접미사가 사라짐
    };
  };
  ```

## 6. Directory Structure

- **Location**: 모든 커스텀 훅은 각 기능(Feature) 또는 도메인 디렉토리 하위의 `hooks/` 폴더 내에 위치시켜 관리합니다.
