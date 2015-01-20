# EISCOR fundamentals #

EISCOR is a software package for efficiently solving structured matrix eigenvalue problems. This is achieved by using algorithms that exploit robust factorizations based on essentially 2x2 unitary matrices. These essentially 2x2 unitary matrices, also known as _core transformations_, form the heart of the EISCOR computational framework.

## Core subroutines ##
To manipulate core transformations efficiently and uniformly EISCOR has a set of _core subroutines_ on which nearly every other subroutine is based. These core subroutines come in two flavors, _construction_ and _validation_.

### Core construction routines ###
The core construction routines are designed to create core transformations from user supplied data. Here is the current list of core construction routines:
+ d_rot2_vec2gen
+ z_rot3_vec3gen
+ z_rot3_vec4gen

Each of these routines constructs a core transformation based on different types of user input. Every core construction routine must adhere to the following guidelines:
+ The first line of the source file must be __#include "eiscor.h"__
+ The allowed user input and the expected output must be declared in a comment block immediately following the first line.
+ The routine must execute successfully for __any__ input that adheres to the IEEE floating point standard.
+ Exceptional cases must be dealt with in a predictable manner that is consistent with IEEE floating point arithmetic. These cases must be thoroughly explained in the comment block.
+ If the routine depends on a particular constant and that constant is defined in __eiscor.h__, then it must use the constant defined in __eiscor.h__.
+ Each routine must have an individual testing routine that verifies all claims made in the comment block and conforms to the __test guidelines__(need link here).
+ A core computation routine and its corresponding test routine can not be modified without the written consent of at least 2 different developers.

### Core validation routines ###
Many higher-level subroutines require core transformations as input. To verify that a core transformation is valid EISCOR contains a set of core validation routines. Here is the current list of core validation routines:
+ d_rot2_check
+ z_rot3_check

Each of these routines checks that a given core transformation is valid in the context of EISCOR. Every core validation routine must adhere to the following guidelines:
+ The first line of the source file must be __#include "eiscor.h"__
+ The allowed user input and the expected output must be declared in a comment block immediately following the first line.
+ The routine must execute successfully for __any__ input that adheres to the IEEE floating point standard.
+ Every validation routine must return a __logical__ type variable called __FLAG__ as its last argument. This returns either __.TRUE.__ or __.FALSE.__ whether the input is valid or invalid respectively.
+ Exceptional cases must be dealt with in a predictable manner that is consistent with IEEE floating point arithmetic. These cases must be thoroughly explained in the comment block.
+ If the routine depends on a particular constant and that constant is defined in __eiscor.h__, then it must use the constant defined in __eiscor.h__.
+ Each routine must have an individual testing routine that verifies all claims made in the comment block and conforms to the __test guidelines__(need link here).
+ A core validation routine and its corresponding test routine can not be modified without the written consent of at least 2 different developers.