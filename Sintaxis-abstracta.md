Un programa Fun es un módulo que contiene imports de otros módulos, seguido de declaraciones.

```
<mod> ::= Module <name> <import>* <decl>*
<import> ::= import <name>
<decl>  ::= <spec> | <prop> | <fun> | <val> | <der> | <thm>
```