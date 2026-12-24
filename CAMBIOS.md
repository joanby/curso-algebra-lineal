# Cambios (actualización 2026)

Código ejecutado el 24-12-2026 con R 4.6.2 (matlib 1.0.1), Python (NumPy, SciPy, SymPy y Matplotlib actuales) y Octave 11.3.0. Solo se cambia lo que fallaba.

| Fichero | Fallo | Reemplazo |
|---|---|---|
| `codigo/Python/Tema 2.ipynb`, `teoria/Tema2-RPythonOctave.Rmd` | `figure().gca(projection='3d')` → `TypeError` | `figure().add_subplot(projection='3d')` |
| `teoria/Tema3-RPythonOctave.Rmd` (Python) | `scipy.array` ya no existe | `np.array` |
| `teoria/Tema3-RPythonOctave.Rmd` (R) | `LU(A,b)` falla si hay que permutar filas (`the condition has length > 1`) | `LU(A)` y resolver `L d = P b`, `U x = d` |
| `teoria/Tema2-RPythonOctave.Rmd` (R) | `plotEqn(..., xlim, ylim)` → `object 'intersections' not found` | sin `ylim` |

No tocado: el bloque `setup` de los Rmd apunta a rutas locales de Octave y de Anaconda; hay que ajustarlas (o borrarlas) para tejer en otro ordenador. `matlib` avisa de que `showEqn` usará otras funciones en el futuro (aviso, no error). En un equipo sin pantalla, `matlib` necesita `RGL_USE_NULL=TRUE`.
