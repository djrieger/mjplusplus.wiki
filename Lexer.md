# Lexer-Design

* Wir verwenden die Pull-Parser-Variante.

* token-Datenstruktur enthält tokentype (enum), Position und lexval.

* Der lexikalische Wert von Integer wird im Lexer als der eingelesene String abgespeichert und erst später bei Bedarf tatsächlich geparst.

* Schlüsselwörter werden wie Identifier in der Stringtabelle gespeichert und mit einem Flag von "echten" Identifiern unterschieden.