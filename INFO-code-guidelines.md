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
+ INFO is the *last* parameter of the subroutine.
+ INFO = 0 implies always *successful* computation
+ INFO = -I implies that the Ith input does not fulfill the requirements, e.g.,
  + contains NAN or INF for floating point numbers
  + out of range for integer
  + input array is not orthogonal

  This is *only checked in DEBUG mode*.
+ INFO = I implies that one of the *computations* failed. Caution: Outside DEBUG mode the failure is maybe caused by a wrong input.