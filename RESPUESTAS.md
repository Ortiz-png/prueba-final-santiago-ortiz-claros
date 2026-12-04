# Respuestas de la prueba

## a. Diferencia entre fork, clone y rama

Un **fork** es una copia de un repositorio que se crea dentro de otra cuenta de GitHub. Un **clone** descarga una copia de un repositorio a mi computador para trabajar localmente. Una **rama** es una línea independiente de desarrollo dentro de un mismo repositorio, que permite hacer cambios sin afectar directamente `main`.

## b. Cuando se usa git revert y git reset --soft

Se usa `git revert` para deshacer un commit ya publicado creando un nuevo commit que aplica los cambios inversos. Es una forma segura porque no borra el historial compartido. Se usa `git reset --soft` para mover `HEAD` a otro commit conservando los cambios de los commits posteriores en el área de preparación; normalmente es útil para rehacer el último commit antes de subirlo.

## c. Versionado semantico

Si el proyecto está en la versión `1.2.0` y se agrega una funcionalidad compatible, la siguiente versión sería `1.3.0`. Si se corrige un error compatible sin agregar funcionalidades, la siguiente versión sería `1.2.1`.

## d. Para que sirve un pull request

Un pull request permite solicitar que los cambios de una rama se revisen y luego se incorporen a otra rama, normalmente `main`. Debe revisarlo otra persona porque puede detectar errores, mejorar el código y verificar que los cambios cumplen con las reglas del proyecto antes de fusionarlos.

## e. Archivos que no se deben subir

No se deben subir archivos con contraseñas, claves, tokens, datos personales, configuraciones privadas ni archivos generados o temporales. Esto se evita creando un archivo `.gitignore` con patrones como `*.env`, `.env`, `node_modules/` o directorios de compilación.
