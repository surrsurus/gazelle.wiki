Gazelle by default tends to force it's conventions upon the user, however there are some stylistic things to be aware of.
  
  1. Use 2 Space Indentation
      - This might be a contentious topic, and therefore this one can be enforced as you see fit. However, all `.gel` files associated with this repository will follow it.
  2. Use syntactic sugar
      - Use `'` over `quote`, `,@` over `unquotesplicing`, etc.
      - Use `\` over `lambda` unless inside a `def`inition
      - Use the shorthand `def` notation unless it must be apparent that you are `def`ining a procedure
  3. Use two semicolons for your line comments