# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 

# WINDOWS COMMANDS:

## Exercise 1: Basic Directory and File Operations
```
Create a directory named "my-folder"
```
<img width="592" height="116" alt="image" src="https://github.com/user-attachments/assets/b2e24c35-72c0-44f0-b213-0bf5b66e5743" />

## COMMAND AND OUTPUT
```
Remove the directory "my-folder"
```

<img width="587" height="80" alt="image" src="https://github.com/user-attachments/assets/2d286925-a3f8-4099-b177-5567b6b0487f" />

## COMMAND AND OUTPUT
```
Create the file Rose.txt
```

<img width="658" height="172" alt="image" src="https://github.com/user-attachments/assets/b72c4be1-b4e9-4ce3-a7f4-8827cc583b57" />

## COMMAND AND OUTPUT
```
Create the file hello.txt using echo and redirection
```

<img width="675" height="137" alt="image" src="https://github.com/user-attachments/assets/0c39a250-f3cf-417f-a059-b5ad251e1dbf" />

## COMMAND AND OUTPUT
```
Copy the file hello.txt into the file hello1.txt
```

<img width="542" height="66" alt="image" src="https://github.com/user-attachments/assets/ceaf66bd-13a9-41c3-94b9-418d377edb17" />

## COMMAND AND OUTPUT
```
Remove the file hello1.txt
```

<img width="463" height="75" alt="image" src="https://github.com/user-attachments/assets/688cdced-2bff-40db-a6a9-52ef4262a8c0" />

## COMMAND AND OUTPUT
```
List out the file hello1.txt in the current directory
```

<img width="570" height="145" alt="image" src="https://github.com/user-attachments/assets/e824d832-d31f-4b04-98ce-2c2c4855bee0" />

## COMMAND AND OUTPUT
```
List out all the associated file extensions 
```

<img width="807" height="905" alt="image" src="https://github.com/user-attachments/assets/5ad52129-6951-4862-96e7-cd43faff5782" />

## COMMAND AND OUTPUT
```
Compare the file hello.txt and rose.txt
```

<img width="617" height="247" alt="image" src="https://github.com/user-attachments/assets/4fd6868e-1a54-4b07-8046-3861d9ec2cba" />


## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".

```
@echo off
set name=John
echo Hello, %name%!
pause
```

## OUTPUT

<img width="467" height="156" alt="image" src="https://github.com/user-attachments/assets/4146735d-6da2-4b59-8743-5ebfcd4d0220" />


Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.

```
@echo off
:main
set /p number=Enter a number: 
rem Calculate remainder when divided by 2
set /a remainder=%number% %% 2
if %remainder%==1 (
    echo %number% is an odd number.
) else (
    echo %number% is not an odd number.
)

:choice
set /p continue=Do you want to check another number? (Y/N): 
if /i "%continue%"=="Y" goto main
if /i "%continue%"=="N" goto end
echo Invalid choice, please enter Y or N.
goto choice
:end
echo Thank you for using the odd number checker!
pause
```

## OUTPUT

<img width="737" height="281" alt="image" src="https://github.com/user-attachments/assets/2d7fa331-e6d9-4751-9978-78ca93563a71" />

Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.

```
@echo off
for %%i in (1 2 3 4 5) do (
    echo Number: %%i
)
pause
```

## OUTPUT

<img width="495" height="240" alt="image" src="https://github.com/user-attachments/assets/837e4bc7-5004-4350-9340-6b8337826ba6" />

Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

```
@echo off
if exist sample.txt (
    echo sample.txt exists.
) else (
    echo sample.txt does not exist.
)
pause
```
## OUTPUT

<img width="672" height="290" alt="image" src="https://github.com/user-attachments/assets/af8c935f-eaa7-44e1-b417-a0b15e4d4dea" />

Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.

```
@echo off
:menu
echo 1. Say Hello
echo 2. Create a File
echo 3. Exit
set /p choice=Choose an option: 
if "%choice%"=="1" goto hello
if "%choice%"=="2" goto createfile
if "%choice%"=="3" goto end

:hello
echo Hello, World!
goto menu

:createfile
echo Creating a file...
echo This is a new file > newfile.txt
goto menu
:end
echo Goodbye!
pause
```

## OUTPUT

<img width="695" height="478" alt="image" src="https://github.com/user-attachments/assets/9a9ed9ec-6083-4a92-9c0f-1908fc64dff7" />

# RESULT:
The commands/batch files are executed successfully.

