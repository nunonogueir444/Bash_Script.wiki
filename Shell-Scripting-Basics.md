# Using Multiple Commands
- Use multiple command separate by `;`. Example:
 ```
 my_var="Good Cat";echo $my_var
 ```

# Command Substitution
- Extract information from the output of a command and assign it to a variable with the:

  - backtick/backquote - ` - character -> number 96 in ASCII and code U+0060 in Unicode. Example:
  ```
  date_var=`date`
  ```

  - `$()` format. Example:
  ```
  date_var=$(date)
  ```

# Redirecting Input and Output
## Output redirection
- To send the output from a command to a file we use `command > outputfile`. Examples:

  | same Shell directory | different Shell directory |
  | :---: | :---|
  | `date > test_file_date.txt` | `date > /DIRECTORY_YOU_WANT/test_file_date.txt` |
<br>

## Input Redirection 
