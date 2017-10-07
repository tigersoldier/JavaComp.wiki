## Features

JavaComp implements the following features:

 * Code completion (via [textDocument/completion])
 * Method signature (via [textDocument/signatureHelp])
 * Symbol documentation (via [textDocument/hover])
 * Go to definition (via [textDocument/definition])

## Roadmap

I plan to implement the following features:

 * Symbol documentation with javadoc
 * Auto-import
 * Symbol reference
 * Symbol highlight
 * Support build systems (Maven, Gradle, Bazel)
 * Lazy module loading for large code base
 * Support .jar files and .class files

[textDocument/completion]: https://github.com/Microsoft/language-server-protocol/blob/master/protocol.md#textDocument_completion
[textDocument/signatureHelp]: https://github.com/Microsoft/language-server-protocol/blob/master/protocol.md#textDocument_signatureHelp
[textDocument/hover]: https://github.com/Microsoft/language-server-protocol/blob/master/protocol.md#textDocument_hover
[textDocument/definition]: https://github.com/Microsoft/language-server-protocol/blob/master/protocol.md#textDocument_definition