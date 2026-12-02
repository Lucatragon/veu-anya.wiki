Note that if a keyword is not listed and the Tadashii script has a weird keyword, it is either a function, variable or array, or is completely ignored by the runtime - this is something not other languages can do, and Tadashii implements this exact logic both in comments and in codeblocks.

Note that if a codeblock contains ``.[]``, it accepts inputs, and those inputs may or may not actually make it into keywords.

## Variables and Arrays
### What are they? (Explained)

Variables and arrays in Tadashii are simply special markers (variables are NNNNNNNNN in class-10 and NNNNNNNNNNNNXXXX in class-16 (NNNNNNNNNNNNNNNN in class-16 preformed), arrays are LLXXXXXXXX in class-10 and LLLLLLXXXXXXXXXX in class-16 (LLXXXXXXXXXXXXXX in class-16 preformed) that are stored in two arrays: named "0000000000" ("0000000000000000" in class-16 and class-16 preformed) of type function (``fnr``), and "0101010101" ("0101010101010101" in class 16 and class 16 preformed) of type commandline down-line (``cdl``). 

A sub-variable is called a slave in Tadashii. A sub-array is called a sleeve. A variable that controls sub-variables is called a master in Tadashii. An array that controls sub-arrays or entries is called a repository.

### Initialization
#### ``new`` ``allow.[]`` ``deny`` ``set`` <br>
``new`` creates variable <br>
``allow.[]`` with inputs ``new`` ``var`` ``int`` ``rea`` ``bol`` ``ops`` ``cdl`` ``fnr`` ``fnn`` ``ray`` ``ray-n`` ``ray-f`` ``ray-c`` allows to create:
* ``new`` new initialization
* ``var`` variable
* ``int`` variable of type integer
* ``rea`` variable of type real/float
* ``bol`` variable of type boolean
* ``ops`` variable of type operator (can execute commands on its own with zero input or output needed)
* ``cdl`` variable of type command-line down line reporter (can debug data and information about commands and other variables)
* ``fnr`` variable of type function {reporter} (can execute commands on its own but outputs "true" if it can execute successfully, or "false" if not. By default, executed functions [``function()`` or ``new function Function()``] are variables of type fnr with contents that are scripts to execute sandboxed code)
* ``fnn`` variable of type function {null} (can execute commands on its own but cannot store any information regardless of what its name is)
* ``ray`` array; ``int`` is array of type int, ``rea`` is array of type real, et cetera, however this does not actually need executed and ``new ray Array`` is perfectly fine.
  * likewise, Arrays are not required to have a designated length or contents, which not a lot of other languages typically have either.
* ``ray-n`` array of type null function (can execute commands on its own but cannot actually store any information onto it.
* ``ray-f`` array of type reporter function (can execute commands on its own and can store information of multiple types like other arrays)
* ``ray-c`` array of type collateral (can execute commands on its own, and store other commands outputs, inputs, and other variables seamlessly inside of it, and can even store entire arrays inside of itself)

``deny`` prevents variables and arrays from having specific values and types <br>
``set`` allows you to set values of variables and arrays <br>
### Setup
``init`` allows you to set types of items in variables and arrays <br>
``add`` allows you to add types to variable slaves and array sleeves <br>
#### The following commands can be used conjoined or separate (example: ``rem ty Scoreboard`` and ``remty Scoreboard`` are the same thing)<br>
``remvar`` removes the designated variable in its entirety<br>
``remty`` removes the designated variable type (such as int or bool) while still keeping the variable. For arrays using ``remty no6 on [array name]`` it deletes the type of a single array sleeve<br>
``remray`` removes the designated array in its entirety<br>
``rempref`` removes the designated preferences of a variable or an array<br>
``remfix`` removes the designated type fixes on a variable slave or an array sleeve<br>
``rement`` removes a designated array sleeve, and must be used with one of the following inputs:
* ``free`` removes both the sleeve and the data allotication inside of it freeing resources to Systemd or equivalent
* ``reign`` removes just the sleeve and leaves the data unchanged for another sleeve or a variable slave to claim
* ``reset`` removes just the sleeve and resets the data back to null characters
* ``post`` removes just the sleeve and leaves the data unchanged, sending it to the repository 

{unfinished}