# Conventions:
* All AST classes have a "toString" method.

# Abstract Algebra for AST
    /* super class "Node" of all AST classes not shown */
    Ident :: std::string

    Program :: ClassDeclaration*
    ClassDeclaration :: Ident Classmember*
    Classmember = FieldDeclaration | MethodDeclaration
    MethodDeclaration = MainMethodDeclaration
    FieldDeclaration :: TypeIdent
    MethodDeclaration :: TypeIdent TypeIdent* Statement
    
    // Type declarations
    Type = BasicType | ArrayType
    BasicType :: PrimitiveType | std::string /* class name */
    PrimitiveType = INT | BOOLEAN | VOID | NONE /* is an enum */
    ArrayType :: BasicType dimension /* dimension is an int */
    
    // Statements and Blocks
    Statement = Block | IfStatement | ExpressionStatement | WhileStatement | ReturnStatement | LVDStatement 
    Block :: Statement*
    IfStatement :: Expression Statement Statement?
    ExpressionStatement :: Expression
    WhileStatement :: Expression Statement
    ReturnStatement :: Expression?
    LVDStatement :: TypeIdent Expression?
    
    // Expressions
    Expression = BinaryExpression | PostfixExpression | PrimaryExpression | UnaryExpression
    BinaryExpression :: Expression Expression Token_type
    PostfixExpression :: PrimaryExpression PostfixOp*
    PrimaryExpression = pe::Bool | pe::ExpressionWithParens | pe::Ident | pe::Integer | pe::NewArrayExpression | pe::NewObjectExpression | pe::Object
    UnaryExpression :: PostfixExpression Unary_Operator* 
    Token_type = OPERATOR_EQ | OPERATOR_OROR | OPERATOR_ANDAND | OPERATOR_EQEQ | OPERATOR_NOTEQ | OPERATOR_LT | OPERATOR_LTEQ | OPERATOR_GT | OPERATOR_GTEQ | OPERATOR_PLUS | OPERATOR_MINUS | OPERATOR_MULT | OPERATOR_SLASH | OPERATOR_MOD /* is an enum, only relevant token types shown */

    Arguments :: (Expression*)?

    // Primary Expressions
    pe::Bool :: bool /* primitive type bool */
    pe::ExpressionWithParens :: Expression
    pe::Ident :: Ident
    pe::Ident = pe::MethodInvocation
    pe::MethodInvocation :: Ident Arguments
    pe::Integer :: std::string
    pe::NewArrayExpression :: BasicType Expression dimension /* dimension is an int */
    pe::NewObjectExpression :: Ident
    pe::Object :: ObjectType
    Object_Type = NULL_OBJECT | THIS_OBJECT /* enum in class pe::Object */

    // Postfix operations
    PostfixOp = ArrayAccess | FieldAccess | MethodInvocation
    Unary_Operator = UNARY_NOT | UNARY_MINUS /* enum in class UnaryExpression */
    ArrayAccess :: Expression
    FieldAccess :: Ident
    MethodInvocation :: Ident Arguments