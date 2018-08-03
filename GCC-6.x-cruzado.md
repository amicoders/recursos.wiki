Cómo instalar el GCC 6.x para desarrollar cruzado desde Windows:

- Ir a https://github.com/SteveMoody73/amiga-gcc/releases y bajar la última versión
- Instalar en C:\amiga-gcc (Importante para no tener problemas)
- Si no hay espacio en C:\ o no se quiere ocupar espacio de esa partición hacer un link así:

`
C:\>mklink /J amiga-gcc W:\Amiga\amiga-gcc

Junction created for amiga-gcc <<===>> W:\Amiga\amiga-gcc
`
- Comprobar que está instalado y ver qué versión tenemos: Desde la línea de comandos ejecutar
`
m68k-amigaos-gcc -v
`
- Compilar un fichero de manera sencilla:
`
m68k-amigaos-gcc testgcc.c
`
Esto generará un fichero a.out que podemos ejecutar desde AmigaOS.

