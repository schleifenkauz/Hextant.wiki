This section will show you how to reproduce the editor for arithmetic expressions 
shown in the GIFs from [this](#how-does-it-work) section. 
The code from this section, can be found in the `hextant-expr`-submodule.  
For thinking about the language, 
we need to formalize the grammar of the expression-language in [BNF](https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_form).
Note that this is in principle not required for getting a working editor, 
but it helps you to build a mental model of how the editor should behave.
````bnf
<expr> ::= <integer-literal> | <operator-application> | <sum>
<integer-literal> ::= ['1'-'9'] ['0'-'9']*
<operator> ::= '+' | '-' | '*' | '/'
<operator-application> ::= <expr> <operator> <expr>
<sum> ::= 'sum' <expr>+
````
From this syntax-definition we can now build the data structures that store the Abstract Syntax Tree.
Each production rule corresponds to one class which is used to store the AST.
````kotlin
package hextant.expr

import kotlin.text.Regex

//corresponding rule: <expr> ::= <integer-literal> | <operator-application> | <sum>
sealed class Expr

//corresponding rule: <int-literal> ::= ['1'-'9'] ['0'-'9']*
data class IntLiteral(override val value: Int) : Expr() {
    companion object {
        private val REGEX = Regex("[1-9][0-9]*")

        fun isValid(token: String) = token.matches(REGEX)

        fun parse(token: String) = IntLiteral(token.toInt())
    }
}

//corresponding rule: <operator> ::= '+' | '-' | '*' | '/'
sealed class Operator(val name: String) {
    object Plus : Operator("+")
    object Minus : Operator("-")
    object Times : Operator("*")
    object Div : Operator("/")

    companion object {
        private val map = mapOf("+" to Plus, "-" to Minus, "*" to Times, "/" to Div)

        fun of(text: String) = map[text] ?: throw NoSuchElementException("No such operator '$text'")

        fun isValid(text: String) = map.containsKey(text)
    }
}

//corresponding rule: <operator-application> ::= <expr> <operator> <expr>
data class OperatorApplication(val op1: Expr, val op2: Expr, val operator: Operator)

//corresponding rule: <sum> ::= 'sum' <expr>+
data class Sum(val expressions: List<Expr>) : Expr()
````
Now that we have a **model** of the AST of our expression-language,
it is time to create the **editors** that are produce the different kinds of expressions.  
The editors for integer literals can be easily implemented as token editors.
A token editor is represented on the screen as a text field.
In the background, everytime the user types into that text field, 
the token editor checks, whether the content of the text field is valid 
and then produces an AST-node corresponding to the text typed in.
Hextant offers an abstract class ``hextant.core.editor.TokenEditor<R, V>``, 
that implements just this functionality.
The only thing you have to override is the function `compile(token: String): Validated<R>`,
which tries to make a valid leave node from the given token.
````kotlin
package hextant.expr.editor

import hextant.codegen.ProvideImplementation
import hextant.context.Context
import hextant.context.EditorFactory
import hextant.core.editor.TokenEditor
import hextant.core.view.TokenEditorView
import hextant.expr.IntLiteral
import validated.*

class IntLiteralEditor(context: Context, text: String = "") : TokenEditor<IntLiteral, TokenEditorView>(context, text) {
    override fun compile(token: String): Validated<IntLiteral> {
        val value = token.toIntOrNull()
        return if (value == null) invalid("Invalid integer literal '$token'")
        else valid(IntLiteral(value))
    }
}
````

The next thing we want to have, is an editor for binary expressions.
For that we first need an editor for operators.
Because operators are also leave nodes of the AST, they can be edited using token editors.
````kotlin
package hextant.expr.editor

import hextant.context.Context
import hextant.core.editor.TokenEditor
import hextant.core.view.TokenEditorView
import hextant.expr.Operator
import validated.*

class OperatorEditor constructor(context: Context, text: String = ""): TokenEditor<Operator, TokenEditorView>(context, text) {
    constructor(context: Context, operator: Operator) : this(context, operator.name)

    override fun compile(token: String): Validated<Operator> =
        if (!Operator.isValid(token)) invalid("Invalid operator '$token'") else valid(Operator.of(token))
}

````
Now, an operator application consists of two expressions and one operator.
For such cases, there is the abstract class `hextant.core.editor.CompoundEditor`.
Compound editors are composed of one or more component editors 
and produce their result by putting together the results of their component editors.
Often the function ``composeResult<R>(vararg editors: Editor<*>): ReactiveValidated<R>`` can be used to do this.
It is important, that you use the `child` delegating function, 
so that the component editors are recognized as children of the compound editor.
````kotlin
package hextant.expr.editor

import hextant.context.Context
import hextant.core.editor.CompoundEditor
import hextant.core.editor.composeResult
import hextant.expr.Operator
import hextant.expr.OperatorApplication
import validated.reaktive.ReactiveValidated

class OperatorApplicationEditor(context: Context) : CompoundEditor<OperatorApplication>(context) {
    val operator by child(OperatorEditor(context, text))
    val operand1 by child(ExprExpander(context))
    val operand2 by child(ExprExpander(context))

    override val result: ReactiveValidated<OperatorApplication> = composeResult(operand1, operand2, operator)
}
````

To learn how to automate the task of creating editors, visit the next tutorial: [Code-Generation annotations](Code-Generation-annotations.md).