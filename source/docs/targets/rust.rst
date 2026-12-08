Rust
====

CongoCC generates **complete, self-contained Rust parser crates**. Rust is a
first-class target: the generated crate includes a lexer, a recursive-descent
parser, an arena-based AST, a visitor trait, an AST mapper, and a pretty-printer,
with no external dependencies.

Enabling Rust generation
------------------------

Every ``congocc.jar`` can generate Rust. Select the target with ``-lang rust``
and give ``-d`` the crate directory:

.. code-block:: console

   $ java -jar congocc.jar -n -lang rust -d my-parser MyGrammar.ccc
   $ cd my-parser && cargo test

If the grammar embeds Java code that affects parsing and that the Rust target
cannot translate, CongoCC reports errors and exits with status 1; see
:ref:`docs/targets/rust:Java code in the grammar`.

Rust is gated only in CongoCC's own Ant build. When you build CongoCC from
source, Ant targets that build or test Rust code, such as ``test-rust`` and the
examples' Rust targets, run only when you pass ``-Drust.enabled=true``, because
they need ``rustc`` and ``cargo``:

.. code-block:: console

   $ ant test-rust -Drust.enabled=true

Output layout
-------------

Unlike the other targets, the crate files are written flat into the ``-d``
directory:

.. code-block:: text

   Cargo.toml            crate metadata (no dependencies required)
   lib.rs                crate root: module declarations and re-exports
   tokens.rs             token type enum and token struct
   lexer.rs              NFA-based lexer with multi-state support
   parser.rs             recursive-descent parser with scan/lookahead
   ast.rs                arena AST: NodeId, Ast, AstBuilder
   error.rs              ParseError with location and expected-set info
   visitor.rs            Visitor trait and AstMapper
   pretty.rs             Wadler-Lindig pretty-printer
   tests/parse_files.rs  integration harness for a test-data directory
   FIXME.md              translation report and the supported Java subset
   inject.rs             node-class INJECT code, as comments to port by hand

Using the parser
----------------

A single entry point parses the input and returns an owned AST; nodes are
navigated through ``NodeId`` handles rather than references:

.. code-block:: rust

   use my_parser::parser::Parser;

   let ast = Parser::parse(input, Some("filename.ext"))?;
   let root = ast.root().expect("AST has no root");
   println!("{:?} = {}", ast.kind(root), ast.text(root));

The AST is **arena-based** — a flat ``Vec`` of nodes addressed by
``NodeId(u32)`` — which avoids recursive allocations and lets you navigate with
``ast.parent(id)``, ``ast.children(id)``, and ``ast.next_sibling(id)`` without
lifetime juggling. ``ast.dump(id)`` prints a subtree for debugging.

Traversing and transforming
----------------------------

The generated crate offers three levels of AST processing:

- **Read-only**: implement the ``Visitor`` trait (override ``visit_*`` methods,
  call ``visit_children`` to recurse), use ``ast.dump()``, or render with the
  ``PrettyPrinter`` (default width 120 columns).
- **Value rewriting**: implement ``AstMapper``, a bottom-up functional transform
  that returns a *new* AST with nodes replaced, spliced, or removed.
- **Structural editing**: mutate ``&mut Ast`` in place with the synthetic-token
  API — ``new_synthetic_token``, ``new_node``, ``append_child``,
  ``insert_after``, ``detach`` — then ``unparse()`` to regenerate text or
  ``reparse()`` to validate the edited tree by running it back through the
  parser.

See `README_RUST <https://github.com/congo-cc/congo-parser-generator/blob/master/README_RUST.md>`_
for more information on these techniques and pointers to example code.


Java code in the grammar
------------------------

.. versionchanged:: 2026-11-30
   Java code that the Rust target cannot translate is now reported, as an
   error when it affects parsing, instead of being silently replaced or
   dropped. A grammar that generated before may now fail to generate until
   that code is ported, or until it is generated with ``-rust-allow-stubs``.

A grammar's embedded code is normally written in Java: code actions, semantic
lookaheads (``SCAN {...} =>``), assertions (``ASSERT`` and ``ENSURE``),
tree-building conditions, production parameters and arguments, lexical
actions, and the fields and methods injected with ``INJECT PARSER_CLASS`` and
``INJECT LEXER_CLASS``, which become members of the generated ``Parser`` and
``Lexer`` structs. The Rust target translates this code, but only the subset
of Java that is listed in the generated ``FIXME.md``, and it never guesses.
Code outside that subset is reported when the parser is generated:

- Code that can change how the input is tokenized or parsed is an **error**.
  This includes semantic lookaheads, assertions, tree-building conditions,
  lexical actions, production arguments, and code actions that run during
  lookahead. It also includes any statement in a code action that assigns a
  variable such code reads, calls a parser method that changes the parse
  state, or transfers control (such as ``return``, ``throw``, or a ``break``
  out of the action). CongoCC still writes the crate, but with a
  ``compile_error!`` carrying the message in place of the untranslated code,
  so the crate cannot be built by accident. It prints
  ``Parser generated with N error(s); the generated code is incomplete (see below).``
  and exits with status 1.
- Code that cannot affect parsing, such as a code action that only decorates
  nodes or an injected method that nothing calls, is a **warning**. The
  generated Rust leaves it out and keeps its Java source in a comment marked
  ``FIXME(congocc)``.

For example, these productions check for a contextual keyword with
``Token.toString()``, which is outside the subset:

.. code-block:: ccc

   Statement : TypeDecl | Use ;

   TypeDecl :
       SCAN {getToken(1).toString().equals("type")} => <ID> <ID> <SEMI>
   ;

   Use : <ID> <SEMI> ;

Generating the grammar for Rust reports one error (the error message is
printed on a single line; it is wrapped here):

.. code-block:: text

   Parser generated with 1 error(s); the generated code is incomplete (see below).
   Error: MyGrammar.ccc:11:11:Cannot translate the semantic lookahead
   'getToken(1).toString().equals("type")' to Rust: the Token method 'toString'
   is not supported by the Rust target in parser code. The generated Rust code
   contains a compile_error! here. Possible remedies: rewrite the code using the
   subset of Java that the Rust target translates (it is described in the
   FIXME.md file of the generated crate); or provide Rust code for this site in
   a raw code block ({R% ... %}), inside '#if __rust__ ... #endif' if the
   grammar also targets other languages; or generate with -rust-allow-stubs to
   replace it with a stub.

As the message says, each error can be resolved in one of three ways:

#. Rewrite the code using the subset of Java that the Rust target translates.
#. Write the Rust code for that site yourself, in a raw code block
   (``{R% ... %}``). If the grammar also targets other languages, keep the Java
   code for them with ``#if __rust__ ... #else ... #endif``: the raw Rust block
   in the ``#if`` branch and the Java code in the ``#else`` branch (see
   :doc:`injected-code`). The generated ``FIXME.md`` describes the names that
   raw Rust code can use.
#. Generate with ``-rust-allow-stubs`` (next section) to replace the code with
   a stub.

Code injected into AST node classes (``INJECT SomeNode : {...}``) is the
exception: the arena AST has no per-type node structs to receive it, so it is
not translated. It is kept as comments in ``inject.rs`` and listed in
``FIXME.md``, to be ported by hand against the ``(&Ast, NodeId)`` API; see
:doc:`injected-code`.

.. _rust-allow-stubs:

Stubbing untranslatable code (``-rust-allow-stubs``)
----------------------------------------------------

.. versionadded:: 2026-11-30

The ``-rust-allow-stubs`` command-line flag (also written
``--rust-allow-stubs``) turns the errors described above into warnings and
replaces each piece of untranslatable code with a stub, so that the crate
builds before all of the grammar's Java code has been ported:

.. code-block:: console

   $ java -jar congocc.jar -n -lang rust -rust-allow-stubs -d my-parser MyGrammar.ccc

The flag changes only what would otherwise be an error:

.. list-table::
   :header-rows: 1
   :widths: 40 15 45

   * - Untranslatable code
     - Without the flag
     - With ``-rust-allow-stubs``
   * - Semantic lookahead
     - error
     - warning; replaced by ``true``
   * - Assertion (``ASSERT``, ``ENSURE``)
     - error
     - warning; not checked
   * - Tree-building condition
     - error
     - warning; the node is always created, with all the children of its scope
   * - Lexical action
     - error
     - warning; not executed
   * - Production argument
     - error
     - warning; default values are passed
   * - Code-action statement, or assignment of a parsed element
       (``x = NonTerminal``), that affects parsing
     - error
     - warning; skipped
   * - ``INJECT PARSER_CLASS`` or ``INJECT LEXER_CLASS`` member used by
       code that affects parsing
     - error
     - warning; the member is not generated, and the code that uses it is
       stubbed
   * - ``TRY``/``CATCH`` or ``ATTEMPT``/``RECOVER`` block
     - error
     - warning; the expansion is parsed without the ``CATCH``/``FINALLY``
       code or the recovery
   * - Code that cannot affect parsing, such as a code action that only
       decorates nodes
     - warning
     - warning (unchanged)

The translation report at the top of ``FIXME.md`` lists every stub with its
grammar location, and records that the crate was generated with
``-rust-allow-stubs``. Most stubs are also marked in the generated code by a
``FIXME(congocc)`` comment that holds the original Java code.

.. warning::

   A stubbed parser can accept different input, or build a different tree,
   than the Java parser generated from the same grammar. In the example
   above, the stubbed lookahead is always true, so the Rust parser takes
   ``TypeDecl`` for every statement and rejects ``x;``, which the Java parser
   accepts as a ``Use``. Use the flag to bring up a grammar, getting a crate
   that compiles while you port its code, not for a parser you rely on.

Keep in mind:

- Stubs are reported only as warnings, and generation exits with status 0,
  so a build does not stop on them. Review the warnings, or the translation
  report in ``FIXME.md``, before relying on the parser.
- The flag applies only to ``-lang rust``. With any other target, CongoCC
  prints ``The -rust-allow-stubs flag only applies when generating Rust (-lang rust); it is ignored.``
  and generates as usual.
- It is a command-line flag; no grammar setting corresponds to it.

The bundled Java, C#, and Python grammars use Java types and APIs that the
Rust target does not translate, so the Rust targets of those examples pass
``-rust-allow-stubs``. Their crates build, but their stubbed code must be
ported by hand before those parsers behave like their Java counterparts. Every
other bundled grammar that targets Rust (JSON, JSONC, Lua, CICS, SqlExpr, the
arithmetic examples, and the Rust grammar itself, ``examples/rust/Rust.ccc``)
generates without the flag. The Rust grammar's build leaves the flag out on
purpose, so that any untranslatable code fails the build. See
`README_RUST <https://github.com/congo-cc/congo-parser-generator/blob/master/README_RUST.md>`_
for the status of each example.

Optional serialization (``serde``)
----------------------------------

Generated crates have no dependencies, but the ``Cargo.toml`` is set up so you
can opt into `serde <https://serde.rs/>`_ serialization of the AST. Add the
``serde`` dependency and feature as described in the project's Rust README, then
build with it on:

.. code-block:: console

   $ cargo build --features serde
   $ cargo build --release --features serde

Runtime
-------

Generated crates require **Rust 1.89 or later** (2024 edition) and, by default,
nothing else. Build and test with ``cargo``; the bundled examples also provide
``ant rust-gen`` and ``ant test-rust`` targets that regenerate the crates and run
their ``cargo test`` suites.
