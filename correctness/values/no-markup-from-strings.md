# No HTML, SQL, or shell from string forms or concatenation

Never generate HTML from a type's string form, by concatenation, or by interpolation. Render it through an escaping
template engine, or an explicit, searchable method (`toHtml()`, `render(context)`). SQL and shell: bind parameters and
argument lists, always. A fixed HTML template with every slot escaped where it is filled is fine.

- **Escaping depends on context.** Element text, attributes, URLs, inline script, and CSS each escape differently, and
  a string form takes no argument to say which.
- **Concatenation drops the type.** `safeHtml + userInput` is a plain string holding unescaped input, and nothing
  downstream can tell. Interpolation and format strings are concatenation: `"SELECT … ${id}"` is the same string.
- **The string form already has a job.** The debugger, the logs, and every assertion message use it ([debug
  strings](../../conventions/values/debug-strings.md)).

So a safe-HTML type hands out its contents through a named method (`asString()`), never its string form. The same
applies, less strictly, to JSON and CSV: use the builder or library.

Anything another program parses is markup in this sense:

- **A terminal.** An escape sequence in a file name can hide text or rewrite the line above. Send everything through one
  writer that escapes control characters.
- **A format of lines or fields.** A newline inside a value starts a new command, header, or record. Refuse it or encode
  it, as the format says.
- **An argument list.** A value that starts with `-` is an option to the program that receives it. Put the marker that
  ends the options before it.
- **A path.** A name from outside doesn't choose where you write, or which program runs. Check that the result is still
  inside the folder it belongs to, links included.

The rule is for dynamic markup, where structure depends on the data or the slots are many. A fixed document with a
few slots, each escaped where it is filled, is fine. SQL and shell get no such allowance; binding costs nothing. What
can't be bound (a table name, a sort column) comes from a list your code owns, not from the input.
