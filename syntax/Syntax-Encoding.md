# Source File Encoding

While many modern programming languages are moving in a direction of being
liberal with the input they accept, we find that this often leads to the
resultant code being more difficult to use.

This file describes the source file encoding for Enso files.

## Source Encoding

All input source in Enso is UTF-8 encoded.

## Indentation

Indentation in Enso is performed using spaces, and the convention is 4 spaces
per level. The parser does not enforce a width: any line indented deeper than
the one before it opens a block, and a tab counts as 4 columns. See
[Syntax-Layout](Syntax-Layout) for the block rules.
