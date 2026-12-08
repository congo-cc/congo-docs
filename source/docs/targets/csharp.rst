C#
==

CongoCC generates a ready-to-build C# project from the same grammar used for any
other target. Code embedded in the grammar is written in Java, and CongoCC
translates it to C#, but not all Java can be translated: :doc:`injected-code`
describes the limits and how to give the C# target code of its own.

Output layout
-------------

The output is a project directory named ``cs-`` plus the last component of
``PARSER_PACKAGE`` plus ``parser`` — ``demo.lang`` becomes ``cs-langparser/`` —
containing a ``.csproj`` (named after the full package) and the generated
sources:

.. code-block:: text

   cs-langparser/
   ├── demo.lang.csproj
   ├── Lexer.cs
   ├── Parser.cs
   ├── Tokens.cs
   └── Utils.cs

The generated code uses the full ``PARSER_PACKAGE`` as its namespace. To use a
different namespace, set the ``cs.package`` preprocessor symbol with ``-p``:
with ``-p cs.package=Demo.Lang``, the namespace is ``Demo.Lang`` and the
project file is ``Demo.Lang.csproj``, so the assembly that it builds is
``Demo.Lang.dll``. The directory name still comes from ``PARSER_PACKAGE``.

Using the parser
----------------

The API follows C# conventions: a constructor taking the input, production
methods named ``Parse`` followed by the production's name, and ``RootNode`` as
a property rather than a method:

.. code-block:: csharp

   var parser = new Parser(input);
   parser.ParseNumberList();
   Node root = parser.RootNode;

``ParseException`` derives from ``System.Exception``.

Runtime
-------

Build with ``dotnet build`` against the generated ``.csproj``. Generated parsers
need only the .NET standard library; there is no package to add.
