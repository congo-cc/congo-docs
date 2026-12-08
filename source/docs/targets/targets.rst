Target Language Guide
=====================

CongoCC generates parsers in Java, Python, C#, and Rust from a single
grammar. The code embedded in a grammar is written in Java whichever target
you choose, and the other targets translate it, so the main differences are
how much of that code each target can translate, the generated code, and the
runtime. This guide centralizes everything target-specific.

.. toctree::
   :maxdepth: 1

   overview
   injected-code
   java
   python
   csharp
   rust
   examples-matrix
   build-and-runtime
