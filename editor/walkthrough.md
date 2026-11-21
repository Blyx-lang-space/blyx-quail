## Compare a real-qubit circuit with observed shots

Returns [predicted P(1), observed P(1), absolute discrepancy]. Gates are applied left to right. Complex phase gates and hardware execution require a different state representation. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `quail-demo.blyx`.
2. Type `blyx-quail-demo` and select **Quail — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
1
0.75
0.25
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-quail)
