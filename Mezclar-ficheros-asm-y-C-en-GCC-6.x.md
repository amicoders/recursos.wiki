Podemos ensamblar ficheros con el vasm incluido si especificamos el formato de salida como aout:

```vasmm68k_mot.exe     -m68040 -Faout  prueba.asm   -o pruebaasm.out```

De esta manera los ficheros resultantes se pueden linkar directamente sin necesidad de conversores como el hunk2aout:

```m68k-amigaos-gcc.exe -m68040 -O3 -fbaserel32 -fomit-frame-pointer prueba.c pruebaasm.out -o prueba.exe```
