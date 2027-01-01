# Actual con saldo proyectado en las cuentas

Fork de [actualbudget/actual](https://github.com/actualbudget/actual) que publica `ghcr.io/zeedif/actual-server`: la última release oficial más la gráfica de saldo proyectado de las cuentas (PR 9050, cerrada).

- `self-host` (esta rama): solo el workflow `Sync and Publish` y `published.txt`, que guarda la release y el commit ya publicados.
- `self-host-account-forecast`: los commits de la función, encima de una release oficial.
- `feat/account-balance-forecast`: la rama original del PR.

Cada día el workflow busca la última release. Si es nueva, pone encima los commits de la función, los prueba y publica la imagen con las etiquetas `latest` y la versión. Si los commits no aplican, el workflow falla y se queda publicada la imagen anterior.

Para arreglar un conflicto:

    git fetch https://github.com/actualbudget/actual.git --tags
    git switch self-host-account-forecast
    git rebase --onto vNUEVA vANTERIOR

Después se sube la rama y se lanza el workflow a mano desde Actions.

La función se activa en los ajustes, en funciones experimentales: «Balance forecast in account graph».
