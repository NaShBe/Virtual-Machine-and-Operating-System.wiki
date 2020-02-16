under construction

We are considering these standards while developing our own for this project:
* https://users.ece.cmu.edu/~eno/coding/CCodingStandard.html
* https://www.gnu.org/prep/standards/html_node/Writing-C.html

# Standards:
* ## Formatting
   * ### Include Guards
      * Include guards must be prefixed with **`VMOS_`** and suffixed with **`_H`**. For example: `VMOS_FILE_H` would be the include guard for `file.h`
      * Make sure to include the name of the file as a comment after the file. It should be right next to `#endif` right after in multi-line comment formatting. For example: `#endif /* file.h */`
   * ### Preprocessor Directives and Macros
      * All macros should be capitalized *unless* they are function wrappers or function-like macros. This includes magic numbers, literals, etc.
      * Try to limit `#include` directives to implementation files only. If unavoidable, make sure to add a comment to specify why.
   * ### Function and Variable Names
      * Functions and variable names should use underscore patterns. For example: `this_variable` and `do_something()`
      * Make sure that functions are named after verbs. For variables, use a noun or (if using a boolean, for example), name it after the state it holds. For example:
         * function: `perform_action()`
         * variable: `counter`, `isPoweredOn`
   * ### Comments:
      * Comments should generally be used to explain the purpose of a section of code. Do not merely translate the line for the reader. If the section of code  contains otherwise difficult-to-comprehend statements (e.g. shortened macro names without self-explanatory meaning), then translating it to easy-to-read English to explain what it is saying is OK.
      * For documentation-based comments, use multi-line comment formatting. For explanatory or temporary comments, use single-lined comment formatting next to the line in question.
   * ### Brackets
      * Brackets should be placed on separate lines, even if they enclose only one line/statement.
      * For if/else, while/do-while, and other flow statements, brackets should always be included even if they enclose only one line.
   * ### Whitespace and New-lines
      * Every simple statement should be in its own line. Do not have more than one simple statement per line.
      * For complex statements like flow statements, indent the enclosed code once.
* ## Data Types
   * For any pointers in VMOS's virtual RAM, use arch_addr instead of pointer value.
   * When using memory within the virtual RAM, use arch_word, arch_halfword, arch_byte, and arch_doubleword.
   * When writing instructions for the CPU, either use the data structures provided in `instruction.h` or program in the virtual machine's assembly language (parser to be programmed in sometime in the future). Do not try to directly manipulate the RAM.

# Examples
## Header Files
```c
/* Documentation for file.h goes here... */
#ifndef VMOS_FILE_H
#define VMOS_FILE_H

/* Macro Section 1 */	// separate sections for organization
#define MY_MACRO1 "some string"
#define print_file() printf(__FILE__)

/* Macro Section 2 */	// you don't have to separate macros into sections except for #include
#define MY_MACRO2 20

#ifndef MACRO_DEFINITION
#define MACRO_DEFINITION
#endif

#include "our_project_file1.h" // add single-line comment: "included here because..."
#include <stddef.h>  // example: "included here for NULL"

struct	// data types/typedefs should come just after macros unless it's absolutely necessary not to
{
	arch_addr addr_of_value;
	arch_word value_of_size_word;
}  my_struct;

typedef struct	// structs/unions/enums shouldn't have identifiers if typedef'd & defined in file
{
	vmos_int my_int;
	vmos_ptr ptr_using_arch_addr;
} my_defined_typedef;

typedef struct extern_typedef extern_typedef;	// externally defined struct, hides implementation
typedef vmos_int new_type; // typedefs without bodies should be grouped without whitespace

extern vmos_int sub_from_value(vmos_int* );	// function prototypes go after data types/typedefs
extern vmos_int add_from_value(vmos_int* );	// do not include argument names in prototypes
extern inline vmos_int get_value(vmos_int* ); // put inline function prototypes last

#endif  /* file.h */
```

## Implementation File