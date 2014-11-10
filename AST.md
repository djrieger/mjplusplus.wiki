# Conventions:
* AST classes have a "toString" method.
* AST has a print() method, prettyprinting the AST.

# AST Nodes

**Type**
* Attr Dimension (0 for non-array types, n > 0 for n-dimensional array)
* Attr Primitive Type (Enum: `NONE, INT, BOOLEAN`)
* Attr User Defined Type (String: Class name)

**Statement**

**Expression**
* Children: AddExpression, MultExpression, whatever

**Program**

**Method**
