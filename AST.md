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

# AST as abstract algebra
    ???/* super class "Node" of all AST classes not shown (only needed for simplifying programming) */???
    Program :: ClassDeclaration
    ClassDeclaration :: Ident Classmembers*
    Ident :: String
    Classmember = FieldDeclaration | MethodDeclaration | 
    FieldDeclaration :: TypeIdent
    MethodDeclaration :: TypeIdent TypeIdent* Statement
    MainMethodDeclaration = MethodDeclaration
    TypeIdent :: Type Ident
    Type = BasicType | ArrayType
    BasicType :: Primitive_type std::string /* only one field is set (otherwise none or "", respectively) */
    Primitive_type = INT | BOOLEAN | VOID | NONE /* is an enum */
    ArrayType :: BasicType
    Statement = Block??? | EmptyStatement??? | IfElseStatement | IfStatement | ExpressionStatement | WhileStatement | ReturnStatement | LVDStatement | InitLVDStatement
    Block???
    EmptyStatement???
    IfElseStatement :: IfStatement Statement /* IfStatement is stored imlicitly through inheritance */
    IfStatement :: Expression Statement
    ExpressionStatement :: Expression
    WhileStatement :: Expression Statement
    ReturnStatement :: Expression ???
    LVDStatement :: TypeIdent
    InitLVDStatement :: LVDStatement Expression /* LVDStatement is stored imlicitly through inheritance */
    Expression = BinaryExpression | PostfixExpression | PrimaryExpression | UnaryExpression
    BinaryExpression :: Expression Expression Token_type
    PostfixExpression :: PrimaryExpression PostfixOp*
    PrimaryExpression = Node??? Expression*???
    UnaryExpression :: Unary_Operator* PostfixExpression
    Token_type = OPERATOR_EQ | OPERATOR_OROR | OPERATOR_ANDAND | OPERATOR_EQEQ | OPERATOR_NOTEQ | OPERATOR_LT | OPERATOR_LTEQ | OPERATOR_GT | OPERATOR_GTEQ | OPERATOR_PLUS | OPERATOR_MINUS | OPERATOR_MULT | OPERATOR_SLASH | OPERATOR_MOD /* is an enum, only relevant token types shown */
    PostfixOp = ArrayAccess | FieldAccess | MethodInvocation
    Unary_Operator = UNARY_NOT | UNARY_MINUS /* enum in class UnaryExpression */
    ArrayAccess :: Expression
    FieldAccess :: Ident
    MethodInvocation :: Ident Expression*
    BoolLiteral :: bool /* primitive C++ value */
    IntegerLiteral :: std::string
    ObjectLiteral :: Object_Type
    Object_Type = NULL_OBJECT | THIS_OBJECT /* enum in class ObjectLiteral */