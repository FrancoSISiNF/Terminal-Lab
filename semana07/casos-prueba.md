| # | Caso                     | Entrada                  | Código esperado |
|---|--------------------------|--------------------------|-----------------|
| 1 | Sin argumentos           | (ninguno)                | 2               |
| 2 | Ruta inexistente         | ./no-existe              | 1               |
| 3 | Directorio               | ./datos/mi-dir           | 0               |
| 4 | Archivo regular          | ./datos/archivo.txt      | 0               |
| 5 | Archivo vacío            | ./datos/vacio.txt        | 0               |
| 6 | Sin permiso de lectura   | ./datos/sin-lectura.txt  | 3               |
| 7 | Tipo desconocido         | /dev/null                | 4               |

OK Ruta inexistente (código 1)
OK Directorio (código 0)
OK Archivo regular (código 0)
OK Archivo vacío (código 0)
OK Sin permiso de lectura (código 3)
OK Tipo desconocido (código 4)
OK Sin argumentos (código 2)

Uso: ./validador.sh <ruta>

No existe: ./no-existe

Es directorio: ./datos/mi-dir
drwxr-xr-x 2 estudiante estudiante 4096 nov 28 20:50 ./datos/mi-dir

Es archivo regular: ./datos/archivo.txt
-rw-r--r-- 1 estudiante estudiante 24 nov 28 20:50 ./datos/archivo.txt
2 ./datos/archivo.txt

Es archivo regular: ./datos/vacio.txt
-rw-r--r-- 1 estudiante estudiante 0 nov 28 20:50 ./datos/vacio.txt
0 ./datos/vacio.txt
(archivo vacio)

Tipo desconocido: /dev/null
