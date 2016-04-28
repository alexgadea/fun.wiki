Un programa Fun es un módulo que contiene imports de otros módulos, seguido de declaraciones.

```
<mod> ::= 
<pragma>*
module <name> 
<import>* 
<decl>*

<pragma> ::= {# AC : <ops> #}
<import> ::= import <name>
<decl>  ::= <spec> | <prop> | <fun> | <val> | <der> | <thm>
```
Las declaraciones posibles son:

1. especificaciones: 
```<spec> ::= let spec <fname> <args>* = <expr>```
2. proposiciones:
```<prop> ::= let prop <pname> = <expr>```
3. funciones:
```<fun> ::= let fun <fname> <args>* = <expr>```
4. valores
```<val> ::= let val <name> = <expr>```
5. derivaciones:
```<der> ::= let deriv <fname> rec on <vname> by <case>*```
6. teoremas:
```<thm> ::= let thm <pname> ```

Los casos son asociaciones de patrones con expresiones:
```<case> ::= <ptn> → <expr>```

Las expresiones son variables, constantes, análisis por casos, condicionales o aplicaciones.
```
<expr> ::= <var> | <const> | <case-expr> | <if-expr> | <expr>.<expr>

<case-expr> ::= case <expr> of
                 <case>*
                end

<if-expr> ::= if <expr> then <expr> else <expr>

``` 
