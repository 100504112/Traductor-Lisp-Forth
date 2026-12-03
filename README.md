# Traductor C → Lisp → Forth

Compilador en dos fases escrito en C con Bison: un **frontend** traduce un subconjunto del lenguaje C a Common Lisp, y un **backend** traduce ese Lisp a Forth.

Proyecto final de la asignatura *Procesadores del Lenguaje* (Grado en Ingeniería Informática, Universidad Carlos III de Madrid, 2026).

```
 programa.c  ──►  trad3 (frontend)  ──►  programa.lisp  ──►  back3 (backend)  ──►  programa.fs
     C                                    Common Lisp                                Forth
```

## Ejemplo

Entrada en C:

```c
int i ;

main ()
{
    i = 0 ;
    while (i < 5) {
        printf ("%d", i) ;
        i = i + 1 ;
    }
}
//@ (main)
```

Salida del frontend (Lisp):

```lisp
(setq i 0)
(defun main ()
(setf i 0)
(loop while (< i 5) do
(princ i)
(setf i (+ i 1)))
)
 (main)
```

Salida del backend (Forth):

```forth
variable i
: main  0  i !  begin  i @  5  <  while  i @  .  i @  1  +  i !  repeat  ;
 main
```

## Qué soporta

| Elemento de C | Frontend (C → Lisp) | Backend (Lisp → Forth) |
|---|:---:|:---:|
| Variables globales `int` (con o sin inicialización) | ✓ | ✓ |
| Función `main` | ✓ | ✓ |
| Operadores aritméticos (`+ - * / %`) | ✓ | ✓ |
| Comparaciones (`== != < <= > >=`) | ✓ | ✓ |
| Operadores lógicos (`&& \|\| !`) | ✓ | ✓ |
| `puts` y `printf` (`%d`, `%s`, varios argumentos) | ✓ | ✓ |
| `while` (también anidado) | ✓ | ✓ |
| `if` / `if-else` | ✓ | ✓ |
| Variables locales | ✓ | |
| `for` | ✓ | |
| `switch` / `case` / `default` / `break` | ✓ | |
| Funciones con parámetros y `return` (incluida la recursión) | ✓ | |
| Vectores (`int v[N]`) | ✓ | |

Detalles de la traducción:

- Las variables locales se renombran como `funcion_variable` para que no colisionen con las globales en Lisp.
- Las líneas que empiezan por `//@` se copian tal cual a la salida. Se usan para añadir la llamada `(main)` al final del programa.
- Los identificadores se pasan a minúsculas.

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `trad3.y` | Frontend: analizador léxico propio y gramática Bison que genera Lisp |
| `back3.y` | Backend: analizador léxico y gramática Bison que genera Forth |
| `pruebas_frontend/` | 22 programas en C que cubren cada construcción del frontend |
| `pruebas_backend/` | 10 programas en C para probar la cadena completa C → Lisp → Forth |
| `tests-2026/` | Programas de prueba de la asignatura (factorial, Fibonacci, primos, Collatz…) |
| `prueba.l` | Ejemplo de programa Lisp para probar el backend por separado |

## Compilación

Requisitos: `gcc` y `bison` (probado con GNU Bison 3.8).

```bash
bison trad3.y && gcc trad3.tab.c -o trad3     # frontend
bison back3.y && gcc back3.tab.c -o back3     # backend
```

## Uso

Los dos traductores leen de la entrada estándar y escriben en la salida estándar:

```bash
# C → Lisp
./trad3 < pruebas_frontend/p11_funciones.c

# C → Lisp → Forth (cadena completa)
./trad3 < pruebas_backend/b06_while.c | ./back3

# Lisp → Forth
./back3 < prueba.l
```

Para ejecutar el resultado puedes usar cualquier intérprete de Common Lisp, como [SBCL](https://www.sbcl.org/) o CLISP, y [Gforth](https://gforth.org/) para Forth:

```bash
./trad3 < pruebas_backend/b06_while.c > salida.lisp && sbcl --script salida.lisp
./trad3 < pruebas_backend/b06_while.c | ./back3 > salida.fs && gforth salida.fs -e bye
```

## Pruebas

Traducir todos los programas de prueba del frontend:

```bash
for f in pruebas_frontend/*.c tests-2026/*/*.c; do
    echo "== $f"
    ./trad3 < "$f"
done
```

Probar la cadena completa con los programas del backend:

```bash
for f in pruebas_backend/*.c; do
    echo "== $f"
    ./trad3 < "$f" | ./back3
done
```

## Autores

- **Matías Djukic**
- **Roberto Soriano Díez**
