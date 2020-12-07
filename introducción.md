•	Introducción
El procesador es la parte primordial en toda computadora, ya que se encarga de  la ejecución de programas
MIPS (del inglés Microprocessor without Interlocked Pipeline Stages) representa a la familia de procesadores de arquitectura RISC desarrollados por la empresa MIPS Technologies
Las primeras arquitecturas MIPS fueron fsfs en 32 bits (generalmente rutas de datos y registros de 32 bits de ancho)

Las características principales son que las instrucciones son de tamaño fijo presentados en un número reducido de formatos y las únicas instrucciones que tienen acceso a la memoria de datos son las instrucciones de carga y almacenamiento.
• Las instrucciones se componen de dos operandos: fuente y resultado.
• Arquitectura tipo RISC
• Cuenta con registros de propósito general de clasificación registro-registro
• Arquitectura de 32 y 64 bits
• Tamaños de los datos en las instrucciones de 8 a 64 bits


la ejecución de una instrucción se divide en las siguientes etapas (Figura): 
• IF (del inglés Instruction Fetch), búsqueda de instrucción. 
• ID (del inglés Instruction Decode), decodificación de instrucción y lectura de registros. En esta etapa se extrae el código de operación y los operandos de la etapa anterior (IF). También se leen los valores de los registros si es necesario. 
• EX (del inglés Execute), ejecución. En esta etapa se ejecutan las operaciones aritmético lógicas. 
• MEM (del inglés Memory), operaciones con memoria de datos. Se obtienen los datos de la memoria controlada por las etapas ID y EX.
• WB (del inglés Write Back), escritura en el banco de registros.
	
			
	










Esta división en etapas permite reducir considerablemente el periodo de reloj haciendo que, aunque una sola instrucción se ejecute más despacio, el procesador es capaz de ejecutar un mayor número de instrucciones por segundo que un monociclo.


