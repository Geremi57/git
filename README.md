## **Step1 - creating file and pushing changes**

encountered **error** during pushing 

**error: src refspec main does not match any** \
**error: failed to push some refs to**  'https://learn.zone01kisumu.ke/git/gwanga/git.git'

**fixed error by creating main branch** \
*git branch main* \
*git checkout main* 

## **Step2 - create variable to store name for easy referencing**

**Write a comment showing the default value of the variable**\
`# Default is "world`\
**Create a variable name and initialized it to the default value in the comment**\
`name=${1: = "world}`\
**In the main output file place the value as a template literal to reference the variable value**\
`echo "Hello, $name"`\
`output: "Hello, world`


