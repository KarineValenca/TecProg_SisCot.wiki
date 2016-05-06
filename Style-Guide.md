## 1. Introduction
Aiming to reduce the effort in software development proccess and, consequently, maintenance activities, we developed this artifact to standardize the understading of the code. The development of this project is part of the course Programming Techniques from Faculty of Gama - Universidade de Brasília and has as resource 4 students. As the development will be individualized and the code will not be kept by only one person, the need of reduce the code dependency was identified.

##2. Comments
###2.1 Innitial Comments 
####2.1.1 Files

All files of code must init with a comment equals the comment below:

``` java
/** 
 * File name:
 * Purpose of file:   
 * Copyright: 
 */ 
```

Example:
``` java
/** 
 * File name: DeleteProduct.java
 * Purpose of file: This file contains the DeleteProduct class and its methods.   
 * Copyright: Copyright: This software follows GPL license.
 */ 
```

####2.1.2 Class

All class of code must init with a comment equals the comment below:

``` java
/** 
 * Class name:
 * Purpose of class:   
 */ 
```

Example:
``` java
/**
 * Class name: DeleteProdut
 * Purpose of class: This class is used to exclude a provider from database.
 */
```

####2.1.3 Method

All mehtods of code must init with a comment equals the comment below:

``` java
/** 
 * Method name:
 * Purpose of method:   
 * @param:
 * @return:
 */ 
```

Example:
``` java
/** 
 * Method name: deleteProduct
 * Purpose of method: this method is used to delete a product from database.  
 * @param productName: this string gets the product name from the view.
 * @return wasDeleted: This boolean value is used to verify if the product 
 * was deleted.
 */
```

###2.2 Short Comments
Comments with just one line must begin the phrase with lowercase preceded of "//" e finish without markers.
``` java
// short comment model
```

###2.3 Long Comments
Comments with more than one line must begin the phrase with lowercase and finish with "*/"
``` java
/*long comment model | long comment model | long comment model |
long comment model | long comment model | long comment model |*/
```

###2.4 Alert Comments
Alert Comments are comments related to notifications that you want to inform the others programmers. It can be some issue that is not resolved, comments like "NOTHING TO DO", or problematic parts of the code. These comments must be written in upercase, following patterns of long or short comments.

**Long**
``` java
/* COMMENT MODEL | COMMENT MODEL |COMMENT MODEL |COMMENT MODEL 
|COMMENT MODEL |COMMENT MODEL |COMMENT MODEL |COMMENT MODEL | */

```

**Short**
``` java
// COMMENT MODEL

```

##3. Indent, Spacing, Brank Lines, Length and Line Break
###3.1 Indent
The indentation should be done with four blank spaces or equivalent tab.

###3.2 Spacing
The braces that start the body of a class, method or control structure must be in the same line of the parameters, separated from this one by a unique blank space.
``` java
public class InsertProduct extends HttpServlet {

public void setProductName(String productName) {
```

A blank space must be inserted after each comma in a list of parameters or at initialising a array elements.

``` java
public Product(String productName, double productPrice, Provider productProvider) {
```

All binary operators are separated from the operands by a blank space, according the example below:
``` java
a += c + d;
a = (a + b) / (d * c);
```

A cast must followed by a blank space:
``` java
String providerName = (String) session.getAttribute("user");
```

###3.3 Brank Lines
A brank line must be used in the following cases:

* Between header comments blocks and package clause.
* Between packagem clause and imports.
* Between method declarations.
* Between local variables of a methods and the first sentence.
* Between logic blocks inside the method body.

###3.4 Length and Line Break
As general rule, a code line may not has more than 80 characters. Below, we have some guidelines for line breaking:

* Insert a line break after commas;
* Use a line break before operators;
* The new line is a lined with the beginning of the expression at the same level of the previous line. Example:
``` java
// example a line break
System.out.println(((x * 42) + (z - 343) + (x % z) 
                   + numberOfParsecs));
```

##4. Nomenclature
###4.1 Files
* The file must have the same name that of the public class that contains it;
* Files that hava more than 2000 characters must be avoided
* The java language imposes the following code organization
    * Package statement
    * Import statement
    * Class statement

Example:
``` java
package model;

import java.sql.Date;
import java.util.ArrayList;
import java.util.List;

public class Blog {
…
}
```
* The sequency of statements in the files recommended is:
    * Class comments
    * Package statement
    * Import statement
    * Class statement
    * Static variables
    * Instance variables
    * Constructors
    * Methods

Example:
``` java
package model;

import java.sql.Date;
import java.util.ArrayList;
import java.util.List;

public class Blog {
	
    private int idBlog;
    private String titulo;
    private String categoria;
	
    public Blog() {
    }

    public int getIdBlog() {
	return idBlog;
    }
```

###4.2 Packages
* The packages must be the first valid statement
* The packages names are in lowercase and can not have special characters.
* The package name must be in english.

Example:
``` java
src.controller
```

###4.3 Classes
The class statement must be performed as below:
* Start the name with upercase
* The classes must be named as nouns
* The class name is always in singular
* The class name is in english
* When the class name is composed, the separation between the words is made by upercase
* The braces "{" are in the same line that the class statement

###4.4 Variables (attributes)
* The variables names must:
    * Be in english
    * Be short, but significant
    * Be written in lowercase, but when the word is composed the separation between the words is made by upercase
* The variables names with just one character must be avoided, except for temporary variables considered "disposable". Common names for temporary variables are i, j, k, m and n for integers and c, d and e for characters.
* Only one variable declaration by line.
``` java
int size; 
String name;
```

###4.5 Constraints
* To define a constraint, this one must be labeled as static and final
* The constraints are written all in UPERCASE
* The constraints must be written in english
* When composed by two or more words the separation is made by a underscore (_)

Example:
``` java
TAX, AVERAGE_VALUE
```

###4.6 Methods
* Constructors methods must be listed before static methods and instances
* At method signature must not be spaces between the method name and the opening parentheses "("
* The opening brace "{" must appear at the same line of method declaration with a blank space after ")"
* The methods are grouped by funcionallity and not by the way of access or its condition (static or instance)
* Acess methods to attributes begin with get or set and finalize with the variable name, the first letter of variable is upercase

Example:
``` java
public String getName() {
    return name;
}

public void setName(String name) {
    this.name = name;
}
```

* The method name must be in infinitive, representing method funcionality
* Methods that returns booleans values begin with a verb in present
* In method name doesn't use especial characters
* The names can not be shorten

Furthermore, all methods must contain a documentation hearder to provide enough information for understanding and correct use. The method function and why it do that is documented. After that, all parameters necessary are listed, their return and possible exceptions.


##5. Import statement
* You should use an Import statement as the following example:
``` java
import java.awt.peer.CanvasPeer;
``` 


##6. Commands

###6.1 Control Structures: If Statements
* It should be used with keys to avoid ambiguity in the scope of the command
* There should be a blank space immediately after the 'if'
* The operators '==' '<=', '> =', '<', '>', '!=' '&&', '||' They must have a blank space immediately to the right and left
* After the parenthesis that closes the condition if there should be a blank space, followed by the key that unlocks the body's condition
* The body of the 'if" should always come between the keys, even when composed of only one statement
* The 'else' is mandatory 
* The 'else if' or 'else', this should start on the line below the key that closes the body 'if', following the same standardization of 'if'

Example:
``` java
if(wasDeleted) {
    messageDeletedConfirmation = "Produto Excluído com Sucesso!";
}
else {
    messageDeletedConfirmation = "Erro!";
}
```

###6.2 Control Structures: While Statements
* The 'While' you should follow the same standardization of 'if'

Example:
``` java
while (teste.hasMoreElements()) {
    currentProduct = teste.nextElement();
    if...
}
```

###6.3 Control Structures: Do-While Statements
* The 'Do-While' you should follow the same standardization of 'if'

Example:
``` java
do {
    commands; 
} while (condition);
```

###6.4 Control Structures: For Statements
* The 'For' you should follow the same standardization of 'if'

Example:
``` java
for (Product product : productList) {
    String productName;
    productName = product.getProductName();

    String nameProduct;
    nameProduct = request.getParameter(productName);    
 
    if…
}
```

###6.5 Control Structures: Switch Statements
* The 'cases' and 'default' should be indented
* Statements of each 'case' or 'default' , should be the next and indented line

Example:
``` java
switch (wasAdd) {
    case 0:
        messageAddConfirmation = "Produto Não Foi Adicionado!";
        break;
    case 1:
        messageAddConfirmation = "Produto adicionado";
        break;
    case 2:
        messageAddConfirmation = "Nome do Produto em branco!";
        break;
    default:
        messageAddConfirmation = "Valor inválido!";
        break;
}
```


##7. Exception handling
*You should follow the examples:

Example 01:
``` java
try {
    // commands to be executed
}
catch(exception) {
    // instruction exception
}
finally {
    // instructions of finally
}
```

Example 02:
``` java
try {
    Connection connections = getConnections();
    PreparedStatement pstm = connections.prepareStatement("INSERT INTO Publication (titlePublication, 
                                                         categoryPublication, "+ "contentPublication, idBlog,
                                                         notaPublication, statusPublication) VALUES  
                                                         (?,?,?,?,0,false)");
    pstm.setString(1, publicationCollaborative.getTitlePublication());
    pstm.setString(2, publicationCollaborative.getCategoryPublication());
    pstm.setString(3, publicationCollaborative.getContentPublication());
    pstm.setInt(4, idBlog);
    pstm.execute();
    pstm.close();
    connections.close();                    
}
catch(exception e) {
    System.out.println("Erro adicionar Publicação Colaborativa");
e.printStackTrace();
}
finally {
    // instructions of finally
}
```

##8. References

Clean Code - A handbook of agile software craftsmanship (Robert C. Martin Series) 

http://www.devmedia.com.br/convencoes-de-codigo-java/23871

http://www.cin.ufpe.br/~phmb/ip/MaterialDeEnsino/PadraoDeCodificacaoJava.pdf

http://www.oracle.com/technetwork/java/codeconventions-135099.html

http://siep.ifpe.edu.br/anderson/blog/?page_id=950