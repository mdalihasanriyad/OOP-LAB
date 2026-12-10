Take an input and if the input is Uppercase then print it; otherwise 
exit 
 
.MODEL SMALL 
.STACK 100H 
.CODE 
MAIN PROC 
    MOV AH,1 
    INT 21H  
     
    CMP AL,'A' ;Comparing the input with 'A' 
    JL EXIT    ; Jump if less than 'A' 
     
    CMP AL,'Z'; Comparing the input with 'Z' 
    JG EXIT    ;Jump if greater than 'Z'  
     
    MOV DL,AL 
    MOV AH,2 
    INT 21H 
     
    EXIT: 
    MOV AH, 4CH 
    INT 21H 
     
    MAIN ENDP 
END MAIN 
 
 
Printing 64B 10 times  
 
.MODEL SMALL 
.STACK 100H 
.DATA  
var1 DB '64B ' '𝑣𝑎𝑟2𝐷𝐵0𝐷𝐻,0𝐴𝐻,'
.CODE 
MAIN PROC 
       MOV AX,@DATA 
       MOV DS,AX  
        
       MOV CX,10 
        
        
     PRINT_LOOP:  
       LEA DX, var1 
       MOV AH,9 
INT 21H     
LEA DX, var2 
MOV AH,9 
INT 21H 
LOOP PRINT_LOOP 
MOV AH,4CH 
INT 21H 
MAIN ENDP 
END MAIN 
# Print A-Z 
.MODEL SMALL 
.STACK 100H 
.DATA 
.CODE 
MAIN PROC 
MOV AH,2    ;printing single character 
MOV CX,0    ;executing the loop 26 times 
MOV DL,65   ;ASCII value of 'A' 
PRINT_LOOP:   ;name of the scope 
INT 21H     ;printing the character 
INC DL      ;Incrementing DL 
INC CX           ;incrementing CX  
CMP CX,26 
JL PRINT_LOOP 
       ;Exit 
MOV AH,4CH 
INT 21H 
MAIN ENDP 
END MAIN 
Odd Even  
.MODEL SMALL 
.STACK 100H 
.DATA 
 
abu DB 0DH, 0AH, 'Odd ' '𝑡𝑎𝑙ℎ𝑎𝐷𝐵0𝐷𝐻,0𝐴𝐻,'𝐸𝑣𝑒𝑛
.CODE 
MAIN PROC  
    ;initialize DS 
    MOV AX, @DATA 
    MOV DS, AX     
     
    MOV AH,1   ;taking input 
    INT 21H    ; AL='1'              
     
    CMP AL,'1'   
    JE ODD     ;If AL equal to 1 then Jump to ODD 
     
    CMP AL,'3' 
    JE ODD     ;if AL equal to 3 then jump to ODD 
     
    CMP AL,'2' 
    JE EVEN    ;if AL equal to 2 then jump to EVEN 
     
    CMP AL,'4' 
    JE EVEN 
     
    ODD: 
      LEA DX, abu ;LEA=Load Effective Address 
      MOV AH,9 
      INT 21H 
      JMP EXIT 
       
    EVEN: 
    LEA DX,talha 
    MOV AH,9 
    INT 21H 
     
    EXIT: 
    MOV AH,4CH 
    INT 21H 
   MAIN ENDP 
END MAIN 
 
Take two characters as input. Print the character which came 
first in ASCII value serial 
 
.MODEL SMALL 
.STACK 100H 
.CODE 
MAIN PROC 
MOV AH,1 
INT 21H  
MOV BL,AL 
MOV AH,1 
INT 21H 
MOV BH,AL 
CMP BL,BH 
JLE BL_SMALLER  
CMP BL,BH 
JG  BH_SMALLER 
BL_SMALLER: 
MOV DL,BL 
MOV AH,2 
INT 21H 
JMP EXIT 
BH_SMALLER: 
MOV DL,BH 
MOV AH,2 
INT 21H 
JMP EXIT 
EXIT: 
MOV AH, 4CH 
INT 21H 
MAIN ENDP 
END MAIN



https://chatgpt.com/share/6b1ade58-71f8-83e8-af58-8b80df9e2167

