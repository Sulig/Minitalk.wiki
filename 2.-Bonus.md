***
## Soportar Unicode
Por defecto, si desglosas **cada caracter en `bits`** con los `operadores de bits`, puede soportar `Unicode`. <br /> <br />
**Recordatorio**: <br />
* Operadores de bits: `&`, `|`, `^`, `~`, `<<` y `>>` <br />

Para recoger un `bit` de `X pos` de un `caracter`, se usa:
``` c
(c >> bit) & 1 // `bit` es una variable que deberias inicializar como 8
```

Para cambiar un `bit` de `X pos` en un `caracter`, se usa:
``` c
ch |= (1 << bit); // `bit` es una variable que deberias inicializar como 7
```
***
## Confirmar cada señal recibida

***