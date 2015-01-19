# INFO code guidelines

Every subroutine provides an INFO code as in the following example:

    !  INFO            INTEGER
    !                    INFO = 0 implies successful computation
    !                    INFO = -1 implies A is invalid
    !                    INFO = -2 implies B is invalid
    !
    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    subroutine d_rot2_vec2gen(A,B,C,S,NRM,INFO)
      implicit none
  
      ! input variables
      integer, intent(inout) :: INFO
      real(8), intent(in) :: A,B
      real(8), intent(inout) :: C,S,NRM
 
Guidelines:
+ INFO is an *integer* variable intended for (inout). 
+ INFO is the *last* parameter.
+ INFO = 0 always implies *successful* computation.
+ INFO = -J implies that the Jth input does not fulfil the requirements, e.g.,
  + contains NAN or INF for floating point numbers,
  + out of range for integer, or
  + an input array is not orthogonal.

  This is often *only checked in DEBUG mode*.
+ INFO = J implies that one of the *computations* failed. Caution: Outside DEBUG mode the failure is maybe caused by a wrong input.
+ For expert routines the input is always checked and a non-zero INFO code should cause an early termination. In DEBUG mode it should also print a meaningful error message using __u_infocode_check__.
+ For non-expert routines INFO is only checked in DEBUG mode.
+ For input validation routines, a non-zero INFO code should cause an early termination. In DEBUG mode it should also print a meaningful error message using __u_infocode_check__.
+ In DEBUG mode INFO should be checked every time a subroutine is called. In the event INFO does not equal 0 after a subroutine is called, the INFO code must be reported using the subroutine __u_infocode_check__. This subroutine prints the INFO code from the __last failed subroutine__ and overwrites it with the relevant INFO code for the current subroutine. 