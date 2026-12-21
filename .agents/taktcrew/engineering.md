# Engineering rules

What holds in every project, whatever its language. The project's own files win where they say otherwise, and a
section about something the project does not have (a server, a database, screens) does not apply.

## Fit in

- **Sibling code is the first rule.** Before you write a module, a command, an endpoint, a screen or a test, read
  the nearest one and do it the same way: structure, names, error handling, style.
- **Follow the framework's own convention** before inventing one. Add a dependency only when it replaces real
  work; name it and the reason in the spec or the summary.
- **No abstraction for later.** A shared piece appears with its second user. Remove what your change makes unused.

## Structure

- Rules of the product live apart from input and output: a command, an endpoint or a screen reads input, calls the
  rule and shows the answer. A rule exists in one place.
- Dependencies point one way: the rules know nothing of the network, the terminal or the screen.
- Calls to one outside system go through one module.
- Configuration comes from the environment, with a local default that works; what has no safe default stops the
  start with a message naming the variable.

## Outside input

- Every input is checked where the product trusts it — on the server, whatever the client checked: type, length,
  range, allowed values.
- Queries are parameterized. No command, path, URL or markup is built from input without its proper escaping or
  an allowed list.
- Every endpoint decides who may call it, and reads or changes only what that person may reach: an id in the
  request is never proof of access.
- Passwords are stored with a slow password hash. A session cookie is `HttpOnly`, `SameSite` and, outside local
  work, `Secure`. State-changing requests that rely on cookies are protected against forgery.
- No secret, token or personal data in the repository, a log, a URL or a response that does not need it.

## Failure

- A failure is handled where something can be done about it, else it goes up; it is never swallowed. The log line
  says what was being done and with which id.
- A wrong request or argument gets the right status or exit code and a message a person can act on; an unexpected
  failure gets a neutral one, without a stack trace.
- An outside call has a timeout. A repeat of a request does not do the work twice where that matters.

## Data

- Writes that belong together share a transaction. Uniqueness and references are kept by the database, not by
  code alone.
- A list that can grow is paged or bounded; no query runs inside a loop over rows.
- Times are stored in UTC and shown in the person's zone. Money is never a floating-point number.

## Screens

- Every screen that loads or sends something has its loading, empty and error state, and an action shows that it
  worked or why it did not. A form keeps what was typed when it fails, and cannot be sent twice by a double click.
- It works at every size the product is used at, by keyboard, with labels on controls and readable contrast.
- A new screen looks like its siblings. The first one sets a small consistent base: spacing, type, colours,
  buttons, fields.

## Documents

- Cards leave their spec, the project keeps its profile. Another document appears only when the card asks, and a
  document your change makes wrong is corrected in the same card.
- A comment says why, never what.
