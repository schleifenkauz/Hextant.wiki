This article is currently being revised, since the API of Hextant changed.
<!---
In this tutorial, we will build an editor for arithmetic expressions, which can be used as a calculator.
The tutorial is divided into three parts: 
- The model: Building and combining Editables
- The view: Displaying the models
- The editor (controller): Communication between view and model  
The full source code is available [here](https://github.com/NKb03/Hextant/tree/master/hextant-expr).
## The Editables
As you may have noticed by the names of the chapters, Hextants architecture strongly resembles the Model-View-Controllers pattern. In Hextant the *Editables*
represent the model. Editables holds different values that they combine into the Abstract-Syntax-Tree being edited. As this sounds pretty abstract it would be good to see an actual example of an Editables. Let's take an `EditableIntLiteral`.
It allows to set text and compiles it to an `IntLiteral` Editables implement the `Editable` interface, which specifies to properties:
- `isOk`: a reactive boolean value, which is `true` only if the `Editable` has no errors. You will soon see, what this means.
- `edited`: a reactive value holding the compiled AST edited by this `Editable`

```
class IntLiteral(val value: Int): Expr
class EditableIntLiteral : Editable<IntLiteral> {
    val text = reactiveVariable("")

    val edited = text.map { t -> t.toIntOrNull()?.let { v -> IntLiteral(value) }}

    val isOk = edited.notNull() 
}
```
Now when one sets the text of such an `EditableIntLiteral` it will automatically update the edited IntLiteral accordingly: 
```
val e = EditableIntLiteral()
e.text.set("123")
assert(e.edited.now == IntLiteral(123))
assert(e.isOk.now)
```
### Combining Editables
To build larger components, we need a way of composing different Editables. For example we want to have an `EditableOperatorApplication`, that composes two editable operands and one editable operator into an operator application: 
```
class OperatorApplication(val left: Expr, val operator: Operator, val right: Expr)
class EditableOperatorApplication: AbstractEditable() {
    val leftOperand: EditableExpr = TODO()
    val rightOperand: EditableExpr = TODO()
    val operator = EditableOperator()

    override val edited = 
        binding(dependencies(leftOperand.edited, rightOperand.edited, operator.edited)) { 
            val left = leftOperand.edited.now ?: return@binding null
            val right = rightOperand.edited.now ?: return@binding null
            val operator = operator.edited.now ?: return@binding null
            OperatorApplication(left, operator, right)
        }
}
```
You may have noticed, that the creation of the editable operands is still unimplemented. Why? Because we don't know that should go in there. Should it be an in literal or another operator application or something entierly differnt. Therefore we have the so called Expandables. You can think of them as placeholders for either text or some Editable.
```
class ExpandableExpr : Expandable<Expr, EditableExpr>()
class OperatorApplication(val left: Expr, val operator: Operator, val right: Expr)
class EditableOperatorApplication: AbstractEditable() {
    val leftOperand: EditableExpr = ExpandableExpr()
    val rightOperand: EditableExpr = ExpandableExpr()
    val operator = EditableOperator()

    override val edited = 
        binding(dependencies(leftOperand.edited, rightOperand.edited, operator.edited)) { 
            val left = leftOperand.edited.now ?: return@binding null
            val right = rightOperand.edited.now ?: return@binding null
            val operator = operator.edited.now ?: return@binding null
            OperatorApplication(left, operator, right)
        }
}
```
### The connection between Editables and BNF-forms
The BNF for you small expression-language could look like this:
```
INT_LITERAL = [1-9][0-9]*
OPERATOR = "+" | "-" | "*" | "/"
operator_application = expr OPERATOR expr
expr = INT_LITERAL | operator_application
```
Notice that for each definition in the BNF we have one Editable-class. One for int literals, one for operators, one for operator applications and one  for the definition of `expr` which an alternative between either an int literal or an operator application. When designing the Editables it is very advisable to first write down the BNF and then implement one Editable for each definition.
I can even think of a tool that automatically generates classes from the BNF-notation.
--->