# Pull Request Code Quality Guidelines

When coding in deercode please make sure your code adheres to the following:
- deercode does not need to follow the pep8 standard, but line length should be less 80 characters unless you absolutely need to go over, in which case try not to exceed 110 characters. If you are printing a large string or have written a large deercode program for a built in library this okay to violate, but not recommended.
- Use a `#` comment above function declarations describing the function
- Use docstring comments (`'''`) under your class definition to describe what the class does
- single-quotes > double-quotes. Use single quotes where you can.
- Separate large parts of code with 80 `#`'s with a comment above it labeling what the section is supposed to accomplish, and then follow it with 80 `#`'s after the section.
- Smaller parts of sections can be broken up with 3 `#`
- Keep everything neatly spaced in the `env.update({})` dictionary and make sure there is documentation for each non-mathematical function for each in the wiki
- Try not to use one character variable names except in lambdas in the `env.update({})` dictionary