> To maintain consistency and code quality, adhere to the following conventions:

### Code Style
- **Functions**:
  - Use `function()` for top-level functions.
    ```javascript
    function fetchUserData(userId) {
      // Function logic
    }
    ```
  - Use arrow functions for anonymous functions or callbacks.
    ```javascript
    const userData = users.map((user) => user.name);
    ```
- **Naming**:
  - Use `camelCase` for variables and functions.
    ```javascript
    const userProfile = getUserProfile();
    ```
  - Use `PascalCase` for components and types.
    ```typescript
    interface UserProfile {
      name: string;
      age: number;
    }
    ```
  - Use `UPPER_SNAKE_CASE` for constants.
    ```javascript
    const API_KEY = "xxxxxxxxxxxxxxxx";
    ```
  - Use `Sentence case` for enums and type names.
    ```typescript
    enum OrderStatus {
      Pending = "Pending",
      Shipped = "Shipped",
      Delivered = "Delivered",
    }
    ```
- **Types**:
  - Avoid using `any`. Always define specific types.
    ```typescript
    function addNumbers(a: number, b: number): number {
      return a + b;
    }
    ```

### Component Design
- **Reusability**: If an HTML structure or function is reused more than twice, abstract it into a component or utility function.
  - Example: A reusable `Button` component:
    ```javascript
    function Button({ children, onClick }) {
      return (
        <button onClick={onClick} className="bg-blue-500 text-white p-2 rounded">
          {children}
        </button>
      );
    }
    ```
- **Dynamic Island Approach**:
  - Maximize the use of server components for performance.
    ```javascript
    export default async function UserProfile({ userId }) {
      const user = await fetchUserData(userId);
      return <div>{user.name}</div>;
    }
  - Use client components only for interactive parts of the UI.
    ```javascript
    "use client";
    export default function Counter() {
      const [count, setCount] = useState(0);
      return (
        <div>
          <p>{count}</p>
          <button onClick={() => setCount(count + 1)}>Increment</button>
        </div>
      );
    }
    ```
- **Suspense**: Wrap data-fetching components in `Suspense` and provide fallback placeholders for a better user experience.
  ```javascript
  <Suspense fallback={<div>Loading...</div>}>
    <UserProfile userId={1} />
  </Suspense>
  ```

### Validation and Data Handling
- **Validation**: Always use `Zod` for schema validation.
  ```javascript
  import { z } from "zod";

  const userSchema = z.object({
    name: z.string(),
    age: z.number().positive(),
  });

  const user = userSchema.parse({ name: "John", age: 25 });
  ```
- **Mutations**: Use `useMutation` from Tanstack Query or server actions for mutation requests.
  ```javascript
  const mutation = useMutation({
    mutationFn: (newUser) => axios.post("/api/users", newUser),
  });
  ```

### Error Handling
- Always handle errors gracefully. Use try-catch blocks for asynchronous operations and provide meaningful error messages.
  ```javascript
  try {
    const data = await fetchData();
  } catch (error) {
    console.error("Failed to fetch data:", error);
  }
  ```

### Documentation
- Add inline comments and JSDoc annotations to explain complex logic.
  ```javascript
  /**
   * Fetches user data from the API.
   * @param {number} userId - The ID of the user.
   * @returns {Promise<User>} - The user data.
   */
  async function fetchUserData(userId) {
    // Function logic
  }
  ```
- Maintain a comprehensive README and update it as the project evolves.

### Code Quality
- Ensure code is clean, readable, and well-commented.
- Regularly run linting and formatting tools to maintain consistency.

