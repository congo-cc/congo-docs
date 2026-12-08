Injected Code Across Languages
==============================

A grammar's embedded code, such as code actions (``{ … }``), semantic
lookaheads, assertions, and :doc:`INJECT </docs/reference/injection>` blocks,
is written in **Java**, whichever language you generate (apart from the raw
code blocks described at the end of this chapter). The Java target uses the
code as written, and the Python, C#, and Rust targets translate it. The Rust
target translates only a subset of Java, however, so a grammar with much
embedded code usually needs some of it ported to Rust by hand. This chapter
explains how injected code maps onto each target and how to keep a grammar
multi-target.

The per-type model (Java, Python, C#)
-------------------------------------

In Java, Python, and C#, each node type is a class, so injected members go
straight into the corresponding class body. ``INJECT KeyValue : { … }`` adds the
members to the generated ``KeyValue`` class, in whichever of the three languages
you are generating. For Python and C#, the members are translated from Java,
and methods are renamed to follow each language's conventions: a method
``canBeThrown()``, for example, becomes ``can_be_thrown()`` in Python and
``CanBeThrown()`` in C#.

Members injected into the parser, the lexer, and the base token class are
translated in the same way. Python and C# leave out the members injected into
``Node``, into the base node class, and into the class of a token type, as
``INJECT NUMBER : { … }`` does, unless the token type is named in
``EXTRA_TOKENS``. Only the Java target has those members, and CongoCC does not
report that the others leave them out.

The Python and C# translators handle the large amount of Java embedded in the
bundled Java, C#, and Python grammars, but not all of Java. When they meet code
that they cannot translate, generation stops: CongoCC prints a Java stack
trace, whose ``Caused by`` line names the problem, and exits with status 1. A
``switch`` statement written with ``->`` cases, for example, stops it with
``Currently can only transform the classic switch statement``.

The translators also handle only a few methods of the Java class library,
mostly string and collection methods such as ``size()`` and ``charAt()``.
Other library calls are copied with their names converted, and CongoCC does not
report them. The code action ``total += Integer.parseInt(n.toString());``, for
example, becomes ``total+=Integer.parse_int(str(n))`` in Python, which raises
``NameError: name 'Integer' is not defined`` when the parser runs it, and
``total += Integer.ParseInt(n.ToString());`` in C#, which does not compile.
Build and test the generated parser for each target that you support.

Rust's arena model
------------------

.. versionchanged:: 2026-11-30
   ``inject.rs`` holds only the code injected into node classes. The members
   injected with ``INJECT PARSER_CLASS`` and ``INJECT LEXER_CLASS`` are
   translated into the ``Parser`` and ``Lexer`` structs, and ``FIXME.md`` now
   includes a report of the Java code that could not be translated.

Rust is different. Its AST is **arena-based** — a flat array of nodes addressed
by ``NodeId`` — so there are no per-type node structs to inject into. Code that
other targets would put in a node class must instead be written against the
``(&Ast, NodeId)`` pair that identifies a node in the arena.

What happens to an ``INJECT`` block therefore depends on the class it injects
into:

``INJECT PARSER_CLASS`` and ``INJECT LEXER_CLASS``
   The fields and methods become members of the generated ``Parser`` and
   ``Lexer`` structs. They are translated like the rest of the grammar's Java
   code: only the subset of Java described in the generated ``FIXME.md`` is
   translated, and the rest is reported, as an error when parsing depends on
   it. See :ref:`docs/targets/rust:Java code in the grammar`.

A node class (``INJECT KeyValue : { … }``)
   Nothing is translated. Each field and method is copied into ``inject.rs``
   as a comment that holds its Java code, marked ``FIXME(congocc)``, and the
   class is listed under "Node Injections" in ``FIXME.md``. No warning is
   printed: the parser is generated as usual, without those members. Grammar
   code that uses them and affects parsing, such as an ``ASSERT`` that calls
   one of the methods, is reported as an error, like any other Java code that
   the Rust target cannot translate.

Any other class
   Fields and methods injected into any other class, such as ``Token``, the
   class of a token type (``INJECT NUMBER : { … }``), ``Node``, or
   ``BaseNode``, are left out of the crate, and this is not reported.

The bundled arithmetic example (``examples/arithmetic/Arithmetic2.ccc``)
injects an ``evaluate()`` method into each of its node classes, and into its
``NUMBER`` token class. Its ``inject.rs`` has a section for each node class,
such as this one:

.. code-block:: rust

   impl Ast {
       // FIXME(congocc): Manual Rust implementation needed for INJECT ParentheticalExpression
       // Original Java code:
       /*
       public double evaluate() {
               return get(1).evaluate();
           }
       */
   }

There is no section for ``NUMBER``, which is a token class.

In ``FIXME.md``, the "Node Injections" section lists the node classes and is
followed by a reference for the ``Ast``/``NodeId`` API, while the "Translation
report" covers the grammar's other Java code. For a grammar whose Java code
was all translated and that injects nothing into node classes, the report and
the "Node Injections" section read:

.. code-block:: text

   ### Translation report

   All the Java code embedded in the grammar was translated to Rust.

   ...

   ## Node Injections

   No INJECT blocks add code to node classes in this grammar.

In that case ``inject.rs`` holds only a comment saying that no code is injected
into node classes.

Porting node-class code to Rust
-------------------------------

``inject.rs`` and ``FIXME.md`` are rewritten every time the parser is
generated, so do not put your Rust code in them. Put it in one of these places
instead:

- **A crate of your own** that depends on the generated crate. Rust does not
  let one crate add methods to a type defined in another with ``impl Ast``, so
  write functions that take ``&Ast`` and a ``NodeId``, as in the example
  below, or define a trait and implement it for ``Ast``.
- **Your own copy of** ``inject.rs``, kept outside the output directory and
  copied over the generated file after each generation. It is then compiled
  as part of the generated crate, so it can use ``impl Ast``. The bundled
  arithmetic example works this way: its ``rust-gen`` Ant target copies the
  files in ``examples/arithmetic/rust-saved`` over the crates it generates.

Once node-class code has been ported, you can keep it out of ``inject.rs`` and
``FIXME.md`` by putting its ``INJECT`` blocks inside
``#if !__rust__ … #endif``; the other targets still get it.

The arithmetic example's ``evaluate()`` methods port to a single Rust function
that dispatches on the kind of node. It belongs in a crate that depends on the
crate generated from ``Arithmetic2.ccc``, which is named ``ex2`` after the
grammar's ``PARSER_PACKAGE``:

.. code-block:: rust

   use ex2::{Ast, NodeId, NodeKind, TokenType};

   /// The grammar's evaluate() methods, ported to Rust: one match arm
   /// for each node class that the grammar injected evaluate() into.
   pub fn evaluate(ast: &Ast, id: NodeId) -> f64 {
       let child = |i| ast.child_at(id, i).unwrap();
       match ast.kind(id) {
           NodeKind::Root => evaluate(ast, child(0)),
           NodeKind::ParentheticalExpression => evaluate(ast, child(1)),
           NodeKind::AdditiveExpression | NodeKind::MultiplicativeExpression => {
               let mut result = evaluate(ast, child(0));
               for i in (1..ast.child_count(id)).step_by(2) {
                   let operand = evaluate(ast, child(i + 1));
                   match ast.token_type(child(i)) {
                       Some(TokenType::PLUS) => result += operand,
                       Some(TokenType::MINUS) => result -= operand,
                       Some(TokenType::TIMES) => result *= operand,
                       _ => result /= operand,
                   }
               }
               result
           }
           NodeKind::Token(_) => ast.text(id).parse().unwrap(), // a NUMBER
       }
   }

Evaluating the tree that ``Parser::parse`` builds for ``2 + 3 * 4`` gives
``14.0``, the same as ``evaluate()`` on the Java parser's tree.

Keeping a grammar multi-target
------------------------------

Keeping a grammar multi-target is mostly a matter of the code that the Rust
target cannot translate, and of calls into the Java class library, which the
other targets mostly do not translate. These approaches can be combined:

- **Keep to the Rust subset.** Code that uses only the subset of Java that the
  Rust target translates, which is listed in the generated ``FIXME.md``, needs
  no Rust-specific work.
- **Give each target its own code.** A raw code block tagged with a target
  letter, ``{J% … %}`` for Java, ``{P% … %}`` for Python, ``{C% … %}`` for C#,
  or ``{R% … %}`` for Rust, is copied into the code generated for that target
  without translation, and the other targets ignore it. A code action or
  semantic lookahead can have one block per target, each using its own
  target's names. In this lookahead, which limits how deeply blocks nest, the
  ``depth`` field injected into the parser is ``self.depth`` in Python and
  Rust:

  .. code-block:: ccc

     INJECT PARSER_CLASS : {
         int depth;
     }

     Statement :
         SCAN {J% depth < 2 %} {P% self.depth < 2 %}
              {C% depth < 2 %} {R% self.depth < 2 %}
         => Block
         |
         <ID> <SEMI>
     ;

     Block : <LB> {depth++;} (Statement)* <RB> {depth--;} ;

  The ``{depth++;}`` and ``{depth--;}`` actions are ordinary Java, which works
  for every target. A target that has no block of its own gets no code at
  all, which in a semantic lookahead means no condition, so give a block to
  every target that you generate.
- **Guard with the preprocessor.** Exactly one of the symbols ``__java__``,
  ``__python__``, ``__csharp__``, and ``__rust__`` is defined, according to
  ``-lang`` (:doc:`/docs/reference/grammar-file`), so
  ``#if __rust__ … #else … #endif`` can give any part of the grammar, such as
  an ``INJECT`` block or a production, a different version for Rust. With a
  raw ``{R% … %}`` block in the ``#if __rust__`` branch and the Java in the
  ``#else`` branch, only Rust needs hand-written code; the other targets keep
  using the Java, translated for Python and C#.
- **Keep actions out of the grammar.** A grammar with no embedded code generates
  for every target unchanged; do as much processing as you can by walking the
  tree afterward (:doc:`/docs/userguide/howto/trees`) rather than in actions.
