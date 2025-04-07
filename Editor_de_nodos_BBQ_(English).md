Welcome to the Edicion_modo_historia_dbz_ttt wiki!

# **About nodos**
Help section with semi-detailed information about the nodes  
![image](https://github.com/user-attachments/assets/164cb843-9836-4681-8f1a-22ce9bed56c3)  
you can use keywords to find the node you want to use (only available for a limited number of nodes)  
![image](https://github.com/user-attachments/assets/714ad85f-d58c-487a-ade5-207647c0f4ff)  
![image](https://github.com/user-attachments/assets/66c545b7-6d1f-4595-a4f6-f7333aa61ff3)

## Usable keywords:

- dialogopj-Dialoguepj  
- fade  
- delay  
- loadCombat  
- musica-Music  
- eliminardialogos-Deletedialogues  
- storyframe-Load  
- deletestoryframe  
- dialogonarrador-Dialoguenarrator  
- eliminardialogonarradorDeleteDialoguenarrator  
- pjPersonajeCharacterLoad  
- eliminarpj-Deletepj  
- Moverpj-Movepj  
- pospj-Horizontal-pj-Positionpj  
- pospj-Vertical-pj-Positionpj  
- rotatepj-Rotatepj  
- movepj-Movepj  
- ocultar-Hide  
- pj-Characterlink-Userpj  
- changepj-ChangeCharacter  
- anim  
- equipo-Team  
- animpj  
- anglerotate  
- burbuja  
- camera-Camera  
- guide  
- valor-Value  

A preview visualizer was implemented to show the execution order of the nodes before converting them to bbq json  
![image](https://github.com/user-attachments/assets/407c4929-d371-406b-a1e1-65d05c70a6c3)

## **jsong Extension**
This extension is used by the program to save **Graph** files that contain all node information.

They are JSON-formatted files with a "g" at the end to differentiate them from other files.

# **How to open a bbq.json file**

First step is to go to file > open, change the file type from Graph to JSON, and finally click open.

![image](https://github.com/user-attachments/assets/11526278-9167-4a65-ab5f-9ccabbc2b2e7)

If everything is fine, the following window will appear—don’t close it until you're done.

![image](https://github.com/user-attachments/assets/5504e711-fc94-450f-978c-a2ce0310872b)

Column 1 will contain the functions and column 4 shows the parameters of each one; the other columns aren't very important in this tutorial, but they're there if you'd like to analyze them.

1. You have the **Update EditFunctions** button, which updates a file containing the number of parameters for local functions. I recommend doing this the first time you open a bbq.json file; if not, you might have issues with the bbq code. You can edit that file if you want.  
2. **Open function** opens the selected function and will convert bbq code into a Graph.  
3. **Change editfunction.json** allows you to swap the file that contains info about local functions with another one if desired.  

When you open a bbq.json file, a folder is created with the same name. I recommend saving your changes or your Graph files in that same folder. The "Edit_functions.json" file is also saved there.

![image](https://github.com/user-attachments/assets/63918da4-99bb-4802-a6af-1115ba8c3f4a)

When closing the program and reopening a Graph file, you must reopen the corresponding bbq.json file—starting again from the first step. This is necessary because the file **"Edit_functions.json"** is needed. Using the wrong file will cause errors, mainly in local function parameters.

For any questions, you can contact me via Discord. Be patient—I may take a while to respond.

# **Using arithmetic operation nodes**

We'll use the addition example, where we simply add two input nodes to load values 0x1 and 0x3, and pass the node's result as a parameter to be used in another node.

![image](https://github.com/user-attachments/assets/8268f2b6-0895-4254-94c8-70a142095916)

For the rest of arithmetic, logic, etc. nodes, the process is the same.  
Below is some info from [Zero_devs](https://www.youtube.com/@Zero-Devs) on how these operations work internally:

`$add  :[03]             ;a+b`  
`$sub  :[03]             ;b-a`  
`$mul  :[03]             ;b*a`  
`$div  :[03]             ;b/a`  
`$mod  :[03]             ;b%a`  
`$add1 :[03]             ;a++`  
`$sub1 :[03]             ;a--`

More info [here](https://mega.nz/folder/CBo2DbjC#buQ42EHFXBVg5qMRiRaezg/file/HZJEnZwL)

# **FuncionEV Node**

This allows you to use other nodes that are not compatible with its color.

✅ This refers to the input and output colors. It must be **_blue input_** with **_blue output_**.

![image](https://github.com/user-attachments/assets/d29ac6b6-153f-4e71-8800-be1f404bf687)

❌ If you connect it like this, **it’s incorrect**, since you're trying to use the node as a parameter in another node. ❌

![image](https://github.com/user-attachments/assets/ffcc59ca-d3d3-42eb-853e-d9ca12a087d2)

Remember this only applies to **sys** or **local_f** nodes. It doesn't apply to save_load nodes.

# **Save_Load Nodes**

These nodes can be interpreted as variables. The node lets you save a value and reference it to use it as a parameter.

**Example of saving a value in a variable**

![image](https://github.com/user-attachments/assets/6e4c588c-1625-46ba-9526-82cc3c9080c9)

🔴 The value we want to save  
🟢 This is the reference to use the saved value (i.e., the variable's name)

**How to use that variable as a parameter in a node or function**

In this case, you don’t need to use the funcionEv node—you can connect it **directly**. The Var name must match the reference where the value is saved. In my case, I saved the value 0x1 at reference 0x0.

![image](https://github.com/user-attachments/assets/e8dff7e8-4f0a-4408-a2a4-50977fd881fd)

❌Using funcionEv with save_load nodes can cause errors when converting to bbq.json code.

# **Label and jump**
1. The **label** node is used for jump instructions  
2. The **jump** node performs the jump to the label

In this case, the jump instruction will skip node 45 and instead execute node 81 and the subsequent nodes.

![image](https://github.com/user-attachments/assets/4fc0565d-9444-4d53-8351-4585d8761b7c)

# **If not - beqz**

This node/instruction replicates the condition `if a == 0`, or in Python, `if not a` or `if a == False`, and has two parameters:  
1. **LabelRef:** the label reference to jump to if the condition is met.  
2. **params 1:** the parameter to evaluate if it’s equal to 0.

By combining this with the **label** node, we can create loops like this:

![image](https://github.com/user-attachments/assets/38d51e85-e317-49ed-b313-8d2c80681419)

[Graph_loop_BBQ_file](https://www.mediafire.com/file/ojir6n9kh65eea4/bucle.jsong/file)

Here’s what’s happening:
1. A variable `var_0` is created with a value of 5  
2. A label with ref 15 is created  
3. Node 7A moves the character using `var_0 * 0x3`  
4. The result of `var_0 - 1` is stored in another variable `var_1`  
5. `var_0` is updated with `var_1`  
6. The if node checks if `var_0 == 0x0` and jumps to label 16 if true  
7. If the condition is not met, it jumps back to label 15  
8. Finally, label 16 and node 45 are executed, which changes the music if `var_0 == 0x0`

The loop runs until `var_0` becomes 0. Since it decreases by 1 each time, the loop runs 5 times, so the character’s position changes 5 times.

# **Logical and Bitwise Operators**
Bitwise operators are mainly used for working with binary data (bits), while logical ones evaluate boolean conditions.

You can use various logic nodes, such as:

1. **$eq**: Checks if `a` equals `b` (`a == b`)  
2. **$neq**: Checks if `a` is not equal to `b` (`a != b`)  
3. **$eqz**: Checks if `a` equals 0 (`a == 0`)  
4. **$nzand**: Checks if both `a` and `b` are not 0 (`a != 0 && b != 0`)  
5. **$nzor**: Checks if either `a` or `b` is not 0 (`a != 0 || b != 0`)

---

### Renamed Comparison Operators
These opcodes are similar but used for specific integer cases:  
- **$alt**: Checks if `int(a)` is less than `b`  
- **$age**: Checks if `int(a)` is greater than or equal to `b`  
- **$blt**: Checks if `b` is less than `int(a)`  
- **$bge**: Checks if `b` is greater than or equal to `int(a)`

---

### Bitwise Operators
1. **$neg** (`~a`): Bitwise NOT operation, inverts all bits of `a`.

2. **$and** (`a & b`): Bitwise AND operation between `a` and `b`.

3. **$or** (`a | b`): Bitwise OR operation between `a` and `b`.

4. **$xor** (`a ^ b`): Bitwise XOR operation between `a` and `b`.

5. **$sl** (`b << (a & 0x1f)`): Shifts bits of `b` to the left. Shift amount is determined by the 5 least significant bits of `a`.

6. **$sr** (`b >> (a & 0x1f)`): Shifts bits of `b` to the right. Similar logic as `$sl`.

All these nodes or opcodes return a value. Logical nodes return 0 or 1 (true or false), and bitwise nodes return numerical values for specific use cases.

More info [here](https://mega.nz/folder/CBo2DbjC#buQ42EHFXBVg5qMRiRaezg/file/HZJEnZwL)

# **BBQ sys and BBQ local nodes**

BBQ sys nodes are built-in game functions, each with different actions.

BBQ local nodes are custom functions defined in the BBQ file and can only be used within that file. They are composed using opcodes. Some local functions like `local function 11` or `12` often have the same code in all BBQ files, but that’s just for convenience—to avoid rewriting and to reduce file size or instruction count.
