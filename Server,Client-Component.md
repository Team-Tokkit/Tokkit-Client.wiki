

# 🧑‍💻 **Next.js에서 서버 컴포넌트 & 클라이언트 컴포넌트 학습**

## 학습하게 된 이유
[🔗 윤주 PR](https://github.com/Team-Tokkit/Tokkit-Client/pull/3)
- 윤주의 PR을 보다가 공지사항의 비동기 데이터 로딩이 늦어지면 어떻게 되지? 하는 생각에서 시작해서 까먹었던 서버 컴포넌트와 클라이언트 컴포넌트를 다시 학습해야겠다고 느꼈다. 
- 학습한 내용을 정리해 팀원과 함께 학습하기 위함.

<br><br><br>

## 구현하고 싶었던 것 
![화면 기록 2025-04-26 오후 4 32 27](https://github.com/user-attachments/assets/9d2ee709-3d9b-4fd0-a50c-24b4444857b0)

> 수업때 데이터가 Fetch가 필요한 부분을 loading창으로 대체하고 정적인 UI는 빠르게 제공하여 UX를 높이는 유저페이지를 구현해보고 싶었다.

---

## **서버 컴포넌트와 클라이언트 컴포넌트 개념 요약**

### **1. 서버 컴포넌트 (Server Component)**

**서버 컴포넌트**는 **서버에서 렌더링**된 콘텐츠를 **클라이언트로 전달**하는 방식입니다. 데이터가 **서버에서 미리 처리**되고 **HTML로 변환**되어 **클라이언트로 전달**되기 때문에 **초기 로딩 속도**와 **SEO 최적화**에 유리합니다.

- **서버에서 데이터를 처리**하고 **미리 렌더링**된 HTML을 클라이언트에 전달합니다.
- **서버 측에서 비동기 데이터를 처리**하고, 클라이언트에는 **렌더링된 HTML만 전달**합니다.
- 오직 서버에서 로직을 처리하기 때문에, 기존의 SSR의 단점인 Hydration을 방지할 수 있고 서버측에서 렌더링 되는 부분은 절대 클라이언트에 전송되지 않기 때문에 JavaScript 파일을 다운로드 해야하는 부담또한 줄일 수 있어요 😄 
  
#### **서버 컴포넌트 예시**

```tsx
// app/users/page.tsx (서버 컴포넌트)

import { Suspense } from "react";
import Main from "@/app/main/client"; // 클라이언트 컴포넌트 import

interface User {
    id: number;
    name: string;
    email: string;
}

async function fetchUsers(): Promise<User[]> {
    const res = await fetch("https://jsonplaceholder.typicode.com/users");

    // 3초 대기
    await new Promise((resolve) => setTimeout(resolve, 3000));

    const data: User[] = await res.json();
    return data;
}

export default async function UsersPage() {
    const users: User[] = await fetchUsers(); // 서버에서 데이터를 가져옵니다.

    return (
        <div>
            <h1>사용자 목록</h1>
            <Suspense fallback={<div>Loading Client Component...</div>}>
                <Main users={users} /> {/* 클라이언트 컴포넌트에 데이터 전달 */}
            </Suspense>
        </div>
    );
}
```

### **2. 클라이언트 컴포넌트 (Client Component)**

**클라이언트 컴포넌트**는 **브라우저에서 실행**되는 컴포넌트입니다. **상태 관리**나 **동적 UI**를 처리하는 데 사용됩니다. 클라이언트에서 **동적 렌더링**이 이루어지며, **JavaScript**가 클라이언트에서 실행됩니다.

- **상태 관리**가 필요하거나 **사용자 상호작용**이 필요한 부분에 사용됩니다.
- `useState`, `useEffect`와 같은 **React 훅**을 사용할 수 있습니다.
- `use client`를 명시적으로 선언해야 클라이언트 컴포넌트로 동작합니다.
- 주의해야 할 점은

#### **클라이언트 컴포넌트 예시**

```tsx
"use client"; // 클라이언트 컴포넌트로 지정

import { useState, useEffect } from "react";

export default function Main({ users }: { users: User[] }) {
    return (
        <div>
            <ul>
                {users.map((user) => (
                    <li key={user.id}>
                        <h3>{user.name}</h3>
                        <p>{user.email}</p>
                    </li>
                ))}
            </ul>
        </div>
    );
}
```

---

# 🛠️ **트러블슈팅: Next.js 클라이언트 컴포넌트 & 서버 컴포넌트**

## 문제 1: `Suspense`가 동작하지 않음

### **문제 상황**
- `Suspense`가 **클라이언트 컴포넌트**에서 데이터를 **비동기적으로 가져오고** 있을 때, **서버에서 이미 데이터를 처리**한 후 **클라이언트로 전달**되었기 때문에 `Suspense`가 동작하지 않았습니다. 
- `Suspense`는 **비동기 데이터 로딩** 중에 **로딩 화면**을 보여주기 위해 사용되는데, 이미 서버에서 데이터를 **미리 처리**하고 렌더링을 완료해버리면 `Suspense`가 동작할 필요가 없어집니다.

### **원인**
- `Suspense`는 **비동기 데이터를 처리하는 컴포넌트**를 감싸서 로딩 상태를 관리하지만, **서버에서 이미 데이터를 가져와서 렌더링**하고 있기 때문에 **클라이언트 컴포넌트**에서는 `Suspense`가 동작하지 않습니다.

### **해결 방법**
- `Suspense`는 **부모 컴포넌트에서 자식 컴포넌트를 감싸는 방식**으로 **비동기 데이터 처리 중 로딩 화면**을 표시하도록 해야 합니다.
- **서버 컴포넌트**에서 데이터를 **미리 처리하고** **클라이언트 컴포넌트에 전달**하는 방식으로 수정해야 했습니다.

#### 트러블슈팅 코드:
```tsx
// app/users/page.tsx (서버 컴포넌트)

import { Suspense } from "react";
import Main from "@/app/main/client"; // 클라이언트 컴포넌트 import

interface User {
    id: number;
    name: string;
    email: string;
}

async function fetchUsers(): Promise<User[]> {
    const res = await fetch("https://jsonplaceholder.typicode.com/users");

    // 3초 대기
    await new Promise((resolve) => setTimeout(resolve, 3000));

    const data: User[] = await res.json();
    return data;
}

export default async function UsersPage() {
    const users: User[] = await fetchUsers();  // 서버에서 데이터를 가져옵니다.

    return (
        <div>
            <h1>사용자 목록</h1>
            {/* 하단 유저 목록은 Fetch가 일어난 후 렌더링, 이전엔 Fallback 띄우기 */}
            <Suspense fallback={<div>Loading Client Component...</div>}>
                <Main users={users} />  {/* Main에 users 데이터를 전달 */}
            </Suspense>
        </div>
    );
}
```

---

## **문제 2: 무한 재귀 호출**

### **문제 상황**
- **서버 컴포넌트**와 **클라이언트 컴포넌트**가 서로 **재귀적으로 호출**되어 **무한로딩**이 발생했습니다.
- `Suspense`로 감쌌을 때, **서버 컴포넌트**와 **클라이언트 컴포넌트**가 서로 **재귀 호출**되면서 무한 루프가 발생하게 되었습니다.

### **원인**
- 클라이언트 컴포넌트(Main)**가 **서버 컴포넌트(UsersPage)를 호출하고, `Suspense`로 감싸져서 서로 **무한으로 호출**되는 형태입니다.
- **서버에서 데이터를 미리 처리**한 후 클라이언트 컴포넌트에 전달해야 하는데, 클라이언트 컴포넌트를 `Suspense`로 감싸면서 계속해서 재귀 호출이 발생했습니다.

### **해결 방법**
- `Suspense`는 **부모 컴포넌트에서 자식 컴포넌트**를 감싸는 방식으로 사용해야 하며, **서버 컴포넌트**에서 **비동기 데이터 처리** 후 **클라이언트 컴포넌트**에서 데이터를 **props로 전달**하는 방식으로 수정했습니다.

#### **트러블슈팅 코드**:
```tsx
"use client";  // 클라이언트 컴포넌트로 지정

interface User {
    id: number;
    name: string;
    email: string;
}

export default function Main({ users }: { users: User[] }) {
    return (
        <div>
            <ul>
                {users.map((user) => (
                    <li key={user.id}>
                        <h3>{user.name}</h3>
                        <p>{user.email}</p>
                    </li>
                ))}
            </ul>
        </div>
    );
}
```


---

## 최종 해결된 코드

### `UsersPage.tsx` (서버 컴포넌트)

```tsx
// app/users/page.tsx (서버 컴포넌트)

import { Suspense } from "react";
import Main from "@/app/main/client";  // 클라이언트 컴포넌트 import

interface User {
    id: number;
    name: string;
    email: string;
}

async function fetchUsers(): Promise<User[]> {
    const res = await fetch("https://jsonplaceholder.typicode.com/users");

    // 3초 대기
    await new Promise((resolve) => setTimeout(resolve, 3000));

    const data: User[] = await res.json();
    return data;
}

export default async function UsersPage() {
    const users: User[] = await fetchUsers();  // 서버에서 데이터를 가져옵니다.

    return (
        <div>
            <h1>사용자 목록</h1>
            <Suspense fallback={<div>Loading Client Component...</div>}>
                <Main users={users} />  {/* 클라이언트 컴포넌트에 데이터를 전달 */}
            </Suspense>
        </div>
    );
}
```

### `Main.tsx` (클라이언트 컴포넌트)

```tsx
"use client";  // 클라이언트 컴포넌트로 지정

interface User {
    id: number;
    name: string;
    email: string;
}

export default function Main({ users }: { users: User[] }) {
    return (
        <div>
            <ul>
                {users.map((user) => (
                    <li key={user.id}>
                        <h3>{user.name}</h3>
                        <p>{user.email}</p>
                    </li>
                ))}
            </ul>
        </div>
    );
}
```

---

## **결론**

1. `Suspense`는 **부모 컴포넌트에서 자식 컴포넌트를 감싸는 방식**으로 동작해야 하며, **서버 컴포넌트에서 데이터를 미리 처리**하고 **클라이언트 컴포넌트로 전달**하는 방식으로 해결했습니다.
2. **무한 재귀 호출** 문제는 **서버 컴포넌트**와 **클라이언트 컴포넌트**의 **역할을 명확히 분리**하여 해결했습니다.
3. **트러블슈팅**을 통해 `Suspense`와 **데이터 로딩 방식**에 대한 이해를 다시 한 번 깊게 할 수 있었습니다.

