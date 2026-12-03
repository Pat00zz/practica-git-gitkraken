# Equivalencias entre comandos Git y GitKraken

| Comando | Acción equivalente en GitKraken |
|---------|---------------------------------|
| `git init` | **File > Init Repo** (o pestaña *Init* en el Launchpad / nueva pestaña): se selecciona la carpeta del proyecto y GitKraken crea el repositorio, generando la carpeta oculta `.git`. |
| `git status` | Seleccionar el nodo **// WIP** en el grafo: el panel derecho muestra los archivos modificados o nuevos en **Unstaged Files** y los preparados en **Staged Files**. |
| `git add` | Botón **Stage File** junto a un archivo (o **Stage all changes** para todos). El archivo pasa de *Unstaged Files* a *Staged Files*. |
| `git commit` | Escribir el mensaje en el campo *Summary* del panel de cambios y pulsar **Commit changes**. Aparece un nuevo nodo en el grafo. |
| `git log` | El **grafo de commits** de la vista principal, que muestra el historial con autor, mensaje, fecha y ramas. Al hacer clic en un commit se ven sus detalles y archivos cambiados. |
| `git push` | Botón **Push** de la barra superior: envía los commits de la rama actual al repositorio remoto (por ejemplo, GitHub). |
