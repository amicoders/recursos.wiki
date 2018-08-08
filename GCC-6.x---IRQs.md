Para que funcionen las IRQs:

Usar las opciones de compilación: ```-fbaserel32 -fomit-frame-pointer```

Después en el código definir la función SIN el atributo ```__interrupt```, pero CON el atributo ```__saveds``` para que no se corrompa A4.