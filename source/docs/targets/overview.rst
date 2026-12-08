Overview
========

CongoCC generates parsers in **Java, Python, C#, and Rust** from a single
grammar. The grammar language, the parsing behavior, and the shape of the syntax
tree are the same whichever target you choose, and so is the language of the
code you embed in the grammar, which is Java. What changes is how much of that
code is translated for the target, the layout and naming of the generated
output, and how you build and run it. This guide covers those differences.

Choosing a target
------------------

The ``-lang`` flag selects the target; Java is the default:

.. code-block:: console

   $ java -jar congocc.jar -lang python  MyGrammar.ccc
   $ java -jar congocc.jar -lang csharp  MyGrammar.ccc
   $ java -jar congocc.jar -lang rust -d my-parser MyGrammar.ccc

The same grammar can be generated for every target. Its embedded code, such as
code actions and ``INJECT`` blocks, is written in Java: the Java target uses it
as written, and the other targets translate it. Each translation has limits,
the Rust target's being the narrowest, so a grammar with much embedded code may
need some of it written separately for a target, for example in a raw code
block that only that target uses, such as ``{R% … %}`` for Rust.
:doc:`injected-code` describes the limits and the ways to give a target code
of its own.

What differs between targets
----------------------------

For a grammar with ``PARSER_PACKAGE = "demo.lang"``, the four targets produce
noticeably different output:

.. list-table::
   :header-rows: 1
   :widths: 12 30 28 30

   * - Target
     - Output layout
     - Start production call
     - Root of the tree
   * - Java
     - a package directory tree (``demo/lang/…`` plus an ``ast/`` subpackage)
     - ``parser.NumberList()``
     - ``parser.rootNode()``
   * - Python
     - a package, ``langparser/`` (``*.py`` modules)
     - ``parser.parse_NumberList()``
     - ``parser.root_node``
   * - C#
     - a project, ``cs-langparser/`` (with a ``.csproj``)
     - ``parser.ParseNumberList()``
     - ``parser.RootNode``
   * - Rust
     - a self-contained crate (``Cargo.toml`` plus ``*.rs``, flat in ``-d``)
     - ``Parser::parse(input, Some("name"))``
     - ``ast.root()``

Production methods are named after their productions: Java uses the
production's name unchanged, Python adds a ``parse_`` prefix, and C# adds a
``Parse`` prefix, while Rust folds them into a single ``Parser::parse`` entry
point for its arena-based AST.

Self-contained output
---------------------

Whichever target you pick, the generated code is **self-contained**: it includes
its own lexer, parser, token, and node types and does not depend on a CongoCC
runtime library. Rust crates have zero external dependencies (with optional
``serde``); the others rely only on their standard libraries. The per-language
chapters — :doc:`java`, :doc:`python`, :doc:`csharp`, :doc:`rust` — give the
details, and :doc:`build-and-runtime` summarizes how to build and run each.
