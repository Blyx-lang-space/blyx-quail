# Blyx Quail

Simulate a short real-amplitude single-qubit circuit and compare shot counts.

This extension includes the Blyx Quail 0.1.0 source, a runnable example and completions for its public functions. It uses the Blyx Language extension for syntax highlighting and execution.

## Run in the editor

1. Open an empty file named `quail-demo.blyx`.
2. Type `blyx-quail-demo` and select **Quail — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
1
0.75
0.25
```

## Use Quail in a project

Extract the starter into a new folder. It contains `main.blyx`, the licensed framework source in `vendor/quail`, and a VS Code task. With the Blyx 0.2.1 compiler and host toolchain installed, run `blyxc native-run main.blyx` from that folder. Type `blyx-quail-` in a Blyx file to see the framework completions. [Download the starter ZIP](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-quail-starter-0.1.0.zip)

[API and input requirements](https://www.blyx-lang.space/packages/quail) · [Framework source](https://github.com/Rahulchaube1/blyx-quail/tree/9581131fd8b756845514466746e209d790396011) · [Report an issue](https://github.com/Rahulchaube1/blyx-quail/issues)

[GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) · [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube)
