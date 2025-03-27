El modelo utilizado para gestionar las ramas de Git es GitFlow.

- `main`: Esta rama se utiliza para publicar versiones finales y sirve como base para `develop` y cualquier rama `hotfix/*` branch. Cada versión debe estar etiquetada correctamente con su número de versión. Por cada cambio realizado en esta rama, se debe realizar un rebase en la rama `develop`.

- `develop`: Esta rama se utiliza como base para cualquier rama `fix/*`, `feat/*`, `refact/*` y `release/*`. 

- `fix/*`, `feat/*`, `refact/*`: Son ramas temporales utilizadas, respectivamente, para corregir errores, desarrollar nuevas funcionalidades y realizar refactorizaciones de código. Estas ramas deben crearse a partir de ```develop```, fusionarse nuevamente en ella y eliminarse una vez completado el trabajo.

- `release/vX.X.X`: Son ramas temporales donde se aplican los ajustes finales antes de publicar una nueva versión. Estas ramas deben crearse a partir de `develop`, fusionarse en `main` y eliminarse una vez que estén listas.

- `hotfix/*`: Son ramas temporales utilizadas para corregir errores críticos de una versión publicada anteriormente. Estas deben crearse a partir de `main`, fusionarse de vuelta y eliminarse tras completar la corrección.

A continuación, se muestra un diagrama que representa el flujo:
![236180332-9e1540c6-b95d-4d03-8d95-c387c663733c-b](https://github.com/user-attachments/assets/2b1912d0-15d8-4b32-a05c-52181639334f)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/2b1912d0-15d8-4b32-a05c-52181639334f">
  <img alt="GitFlow" src="https://github.com/user-attachments/assets/a1156547-4ac6-4bf8-a4d5-05d786e472d6">
</picture>

- [Ver más](https://roalcantara.medium.com/a-guide-to-improve-the-git-hub-flow-and-commits-messages-b495461e1115)
- [Convenciones para mensajes de commit](https://www.paulsblog.dev/write-better-git-commit-messages-to-increase-your-productivity/#a-step-furtheruse-conventional-commits)
