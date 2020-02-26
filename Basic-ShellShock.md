Shell Shock: commands are concatenated to the end of function definitions stored in the values of environment variables.  
**Syntax is important**

- - - - - - - -
$testvar="test"  
$echo  
$testvar

$bash *opens a childshell*
echo $SHLVL (Global variables)

env |more  
export testvar  
export -f variable (-f is the function flag)
- - - - - - - - -
*Bash is sensitive to spaces*  
function_name() { <commands>
<commands>;}
OR
function function_name{
<commands>
}
- - - - - - - -
$var_function='() {echo "shellshock-example";}' *this is a variable*
export $var_function
- - - - - -
shelltest='() { echo test2;}; echo "UH-OH!"'
export shelltest