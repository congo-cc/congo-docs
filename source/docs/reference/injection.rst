Code Injection
==============

The classes CongoCC generates — the parser, the lexer, the node types — are
often most useful with some of your own code added to them: a helper method on
a node, a field on the parser, an extra interface. The ``INJECT`` statement adds
that code **from the grammar**, so it lands in the generated files without your
ever editing them by hand and survives every regeneration. 

A first injection
-----------------

This grammar gives its ``KeyValue`` node class a ``getKey()`` method:

.. code-block:: ccc

   Config : ( Pair )+ <EOF> ;
   Pair #KeyValue : <ID> "=" <NUM> ;

   INJECT KeyValue :
   {
       public String getKey() {
           return firstChildOfType(ID.class).getSource();
       }
   }

After generation, ``KeyValue`` has the method, so consuming code can call it
directly:

.. code-block:: java

   for (KeyValue kv : parser.rootNode().descendantsOfType(KeyValue.class))
       System.out.println("key=" + kv.getKey());   // key=x, key=y

Anatomy of an injection
-----------------------

The full form names a target and may supply imports, a superclass, interfaces,
and a body of members:

.. code-block:: ccc

   INJECT TargetName :
       import java.util.List;
       extends SomeBaseClass
       implements SomeInterface
   {
       private List<Foo> foos;
       public List<Foo> getFoos() { return foos; }
   }

Every part is optional. A short injection that only sets a superclass needs no
body at all:

.. code-block:: ccc

   INJECT MyNode : extends AbstractBaseNode

Injection targets
-----------------

The target name is the class to inject into. It may be:

- a **node type** — a production's node name (``KeyValue`` above), to add
  behavior to one kind of tree node;
- the **parser** or **lexer**, referred to by the magic names ``PARSER_CLASS``
  and ``LEXER_CLASS``, which resolve to whatever those classes are actually
  named;
- the **base node or token class**, ``BASE_NODE_CLASS`` and
  ``BASE_TOKEN_CLASS``, to add behavior shared by every node or token;
- the ``Node`` interface, to add default methods to all nodes.

Because ``#abstract`` and ``#interface`` node descriptors (see
:doc:`tree-building`) let you introduce shared supertypes in the tree,
injection into those supertypes is the idiomatic way to give a family of nodes
common behavior.

Hooks
-----

A **hook** is a method with a special name that, when you inject it into the
parser, CongoCC wires into the generated code at the right place. Hooks are how
you run your own logic during lexing and tree building without a configuration
setting. The recognized hooks are:

``TOKEN_HOOK``
   Called for each token as it is produced, receiving the token and returning a
   token — possibly a different or modified one. This is the mechanism behind
   context-sensitive tokenization and synthetic tokens (see
   :doc:`tokenization-advanced`). Its signature takes and returns the base
   token type:

   .. code-block:: ccc

      INJECT PARSER_CLASS :
      {
          BASE_TOKEN_CLASS TOKEN_HOOK(BASE_TOKEN_CLASS t) {
              // inspect or transform t, then ...
              return t;
          }
      }

``OPEN_NODE_HOOK`` / ``CLOSE_NODE_HOOK``
   Called as each tree node is opened and closed, for code that needs to run on
   entry to and exit from a production's node scope.

``RESET_TOKEN_HOOK``
   Called when token processing is reset.

Defining a method with one of these names is all that is required; there is no
separate setting to enable it. (These hooks subsume the legacy
``COMMON_TOKEN_ACTION`` and ``NODE_SCOPE_HOOK`` options; see
:doc:`appendices/legacy`.)

Injected code and target languages
----------------------------------

Injected code is written in Java, whichever language you generate. The Java
target uses it as written, and the other targets translate it:

- The **Python** and **C#** targets translate the members injected into node
  classes, the parser, the lexer, and the base token class, renaming methods
  to follow each language's conventions. They leave out the members injected
  into ``Node``, into the base node class, and into the classes of token
  types, except those named in ``EXTRA_TOKENS``, without reporting it.
- The **Rust** target translates the members injected into the parser and the
  lexer, but only a subset of Java, and reports the code that it cannot
  translate. Members injected into node classes are kept as comments in the
  generated ``inject.rs`` file, to be ported to Rust by hand, and members
  injected into any other class are left out.

To give one target different code, guard the injection with the preprocessor,
which defines one of the symbols ``__java__``, ``__python__``, ``__csharp__``,
and ``__rust__`` according to the target:

.. code-block:: ccc

   #if __rust__
   INJECT PARSER_CLASS : { /* members that the Rust target can translate */ }
   #else
   INJECT PARSER_CLASS : { /* members for the other targets */ }
   #endif

:doc:`/docs/targets/injected-code` covers each target's handling of embedded
code in detail, including what the translations cannot handle and how to port
node-class code to Rust.
