## Features

JavaComp implements the following features:

 * Code completion (via [textDocument/completion])
 * Method signature (via [textDocument/signatureHelp])
 * Symbol documentation (via [textDocument/hover])
 * Go to definition (via [textDocument/definition])

## Roadmap

I plan to implement the following features:

 * Symbol documentation with javadoc
 * Symbol reference
 * Symbol highlight
 * Support build systems (Maven, Gradle, Bazel)
 * Lazy module loading for large code base
 * [Done] ~~Auto-import~~
 * [Done] ~~Support .jar files and .class files~~
 

[textDocument/completion]: https://microsoft.github.io/language-server-protocol/specification#textDocument_completion
[textDocument/signatureHelp]: https://microsoft.github.io/language-server-protocol/specification#textDocument_signatureHelp
[textDocument/hover]: https://microsoft.github.io/language-server-protocol/specification#textDocument_hover
[textDocument/definition]: https://microsoft.github.io/language-server-protocol/specification#textDocument_definition
