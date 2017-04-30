#Design

## Psuedo Code Style Guide.
 
Please just use this link: [One Drive Link](https://1drv.ms/w/s!AmjYvbdDB65FgcZEKLHm2UpEMd_DWw)    
Download a copy if you want and add to it.

Otherwise follow this:    
![Psuedo Code Style Guide](https://github.com/bcit-datacomm/4981_Linux_Game/blob/develop/assets/PseudoCodeStyleGuide.png)

**Expectations:**    

1. Don't use common programming words like "Switch, For Each, 'While Flag is True' "
 - *Note:* Instead, use "otherwise" , "Go through each", "Read each of the"
2. When you go from one state to the next, go from specify it as State Name [STATE]
 - You must clearly define that it is a state by appending "[STATE]"" after state name    
3. How to specify values, data types, or buffers in pseudo code: 
* If you are specifying a buffer or data type, specify where you are storing it by italicizing the name  
 - **eg:** 1. Read the data from the file and store it in *fileBuff* Buffer
* Then, use that buffer name throughout the rest of the state  
 - **eg:** 2. take the items in *fileBuff* and search for first occurence of letter 'a'
* Passing a buffer or value from one state to another State to the next should look like this:
 - **eg:** 2. Proceed to state SEND MESSAGE[STATE]{ *fileBuff* }
 - Apart from the previous instance, I should *never* see curly braces

## FSM Style Guide.
![FSM Style Guide](https://github.com/bcit-datacomm/4981_Linux_Game/blob/develop/assets/FSMStyleGuide.png)