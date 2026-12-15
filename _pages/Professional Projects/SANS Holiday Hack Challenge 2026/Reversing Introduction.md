---
title: Reversing Introduction | Ghidra
date: 2026-12-14
tags:
    - Ghidra
    - reverse engineering

thumbnail: "/assets/img/SANS Holiday Hack Challenge 2026/ghidra.webp"
---

# Introduction
***
**Challenge: A guided walk through a compiled Linux binary. Answer each question about how it works, including a hidden mode and an unsafe piece of code.**

# Learning Platform
***
Unlike the other challenges we have seen so far, we are presented with an interactive platform that teaches us **Ghidra**. **Ghidra** is an open-source software reverse engineering suite that will assist us in decompiling Linux binary.

![learningplatformscreen](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/ghidraplatformmainscreen.png "Learning Platform Main Screen")

The learning platform gives us the following tools to use to complete the challenge:
![tools](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/toolsghidra.png "Description of Tools")

# Solutions
***
### Step 1: Understand the Program Purpose
*First, let's understand for what system the program was compiled for. Use the 'Strings' tab to examine the embedded strings in the binary. What system was the program compiled for? Copy the whole string that indicates the system or compiler version.*

Opening up the "Strings" tab we are presesnted with all the readable strings that were extracted from the binary. The string we are looking for is "GCC: (Ubuntu 9.4.0-1ubuntu1~20.04.2) 9.4.0" as it indicates that the binary was compiled using GCC version 9.4.0 from the Ubuntu Package.
![strings](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/stringsghidra.png)

### Step 2: Find the Entry Point
*In the 'Decompilation' tab, select and load the 'main' function. This is the program's entry point. Look at the decompiled code and identify which function handles the user's menu choice. What is the name of the function called from main that processes the user input? (Enter just the function name without parentheses)*

Heading over to the "Decompilation" tab and using the dropdown menu to load the 'main' function we are able to view the decompiled C code. The function fgets will read user input from stdin, assign it to the variable **local_24**. That input is then converted from a string to an int using the atoi() function and assigned to the variable **local_14**. Then the local_14 variable is passed into the **func_choice** function. Therefore we can assume that the **func_choice** function is responsible for processing user input.
![decompiledmain](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/decompiledcodeghidra.png "Main function decompiled")


### Step 3: Trace the Control Flow
*Now decompile the 'func_choice' function. Notice it performs a mathematical operation on the input. What mathematical operation is used? Look for the helper function it calls and examine what operation is performed.*

Taking a look at the 'func_choice' using the dropdown under the "Decompilation" tab we are able to see the **func_math_operation** being performed on the user input, represented by the variable **param_1**. This only occurs if the original user input is any number other than 0.
![mathoperation](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/funcmathoperation.png "Math operation function")

And, we can see in the 'func_math_operation' decompilation that a **modulo** operation is being performed on the user input, as indicated by the **%** math operand. The '0x2a' is hexidecimal for 42. **Modulo** is a math operand that finds the remainder of a division of one number by another. For example if we were to input the number 42 as our user input, this operation would result in the number 0 being returned.
![modulo](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/modulo.png "Modulo math operation")

### Step 4: Secret Number
*What is the secret number that the program checks against to determine if the user gets access to the debug menu? Enter just the number in decimal format.*

Returning to the 'func_choice' decompilation, we can see that in order to access the debug menu launched by 'func_debug' our **iVar1 must equal 0**. So in order to get a remainder of zero from the modulo operation inside of 'func_math_operation' we would need to enter the number **42**.
![return](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/choicmenudebug.png "Func choice debug menu requirement")

### Step 5: Discover the Debug Path
*In func_choice, when the mathematical operation returns 0, a special function is called that provides additional options including block verification. What is the name of this function? (Enter just the function name without parentheses)*

Same as the prior question, the function that is called when 'func_math_operation' returns zero is **'func_debug'**. For extra confirmation, we can take a look at the decompilation of 'func_debug' and see that it contains 'func_block_verification'.
![debug](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/debug.png "Debug decompiled function")

### Step 6: Find the Vulnerable Function
*Decompile the func_debug function and examine the menu options. One of the options leads to a 'Block Verification' feature. What function is called when option 2 is selected? (Enter just the function name without parentheses)*

Since we already decompiled 'func_debug' in the last step, we already know that option **2** leads to the **'func_block_verification'**.

### Step 7: Identify Buffer Sizes
*Now decompile func_block_verification. This function declares two character buffers. What is the size of the BIGGEST buffer? Enter just the number.*

Decompiling 'func_block_verification', we can see that two character buffers are declared at the beginning of the function. A character buffer is a block of memory that temporarily stores data until a program can process it. The larger of the two can contain **512** characters.
![characterbuffer](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/charbuffer.png "Decompiled func_block_verifictation")

### Step 8: Find the Unsafe Function
*In func_block_verification, there are two string-handling functions used. One reads input safely with bounds checking, the other copies data WITHOUT bounds checking. What is the name of the UNSAFE function that causes the buffer overflow?*

So before we dive into the function, we need to understand what buffer overflow is. [Cloudflare](https://www.cloudflare.com/learning/security/threats/buffer-overflow/) provides a detailed explanation that I will reiterate here:

*Buffer overflow is an anomaly that occurs when software writing data to a buffer overflows the buffer’s capacity, resulting in adjacent memory locations being overwritten. In other words, too much information is being passed into a container that does not have enough space, and that information ends up replacing data in adjacent containers.*

So, we are looking for a function that will overflow either of the character buffers' capacities. The two functions that handle the character buffers are **'fgets' and 'strcpy'**. **'fgets'** reads characters from stdin (the terminal) and will store up to 0x200 (512 in decimal) characters into local_28c. **'strcpy'** then copies the larger character buffer, local_28c, into the smaller character buffer, local_8c, without bounds checking. So, the unsafe function is **'strcpy'**.
![bufferoverflow](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/fgetsstrcpy.png "Zoom in on the two functions")

### Step 9: Understand the Vulnerability
*The vulnerability occurs because strcpy copies from a LARGER buffer to a SMALLER one. What is the size of the destination buffer that is being copied TO? Enter just the number.*

Using the information we learned from prior steps and the decompilation of 'func_block_verification', we are able to find that the size of the destination buffer **local_8c** is **132**.

**Thanks for reading!**
{: style="text-align: center;"}
