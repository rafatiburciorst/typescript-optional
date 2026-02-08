# optional

A TypeScript utility type that makes selected properties optional on a given type.

## Usage

```typescript
import { Optional } from 'optional'

type Post = {
  id: string
  name: string
  email: string
}

// id and email become optional, name remains required
type CreatePost = Optional<Post, 'id' | 'email'>

// Equivalent to:
// {
//   id?: string
//   name: string
//   email?: string
// }
```

## How it works

The `Optional<T, K>` type combines `Pick<Partial<T>, K>` (makes selected keys optional) with `Omit<T, K>` (keeps the rest unchanged), allowing you to selectively make only certain properties optional while leaving the others required.

## License

ISC
