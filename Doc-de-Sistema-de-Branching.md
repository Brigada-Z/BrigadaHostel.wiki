# Sistema Branching BrigadaHostel

## Flujo de branching aplicado en el proyecto

El proyecto BrigadaHostel utiliza un flujo de trabajo basado en Git Flow con las ramas principales `main` y `develop` en el repositorio.

### Ramas principales

- `main`: rama estable y lista para producción.
- `develop`: rama de integración donde se centralizan los cambios antes de pasar a producción.

### Ramas de trabajo utilizadas

- `Dashboard--EV3--Agustin_Gallardo: Correccion y reestructuracion del Dashboard.
- `Modelado_EV2_Mauricio_Ferreyra`: rama personal utilizada para la actualización del README y su posterior merge a `develop`.
- `feature/Modelado_EV2_Mauricio_Ferreyra_metricas`: rama de funcionalidad relacionada con métricas.
- `feature/dashboard-ev3`: rama de actualizacion de seccion del Dashboard.
- `feature/index.html`: rama de desarrollo de la página inicial.
- `feature/modelado-ev3`: rama de modelado funcional.
- `feature/quienes-somos`: rama de contenido para la sección "Quiénes Somos".
- `correcciones/Alejo_Camolotto`: actualizacion de readme y correccion del dashboard.

### Ramas remotas relevantes

El repositorio remoto incluye:

- `origin/main`
- `origin/develop`
- `origin/Modelado_EV2_Mauricio_Ferreyra`
- `origin/feature/Modelado_EV2_Mauricio_Ferreyra_metricas`
- `origin/feature/dashboard-ev3`
- `origin/feature/index.html`
- `origin/feature/modelado-ev3`
- `origin/feature/quienes-somos`
- Otras ramas de colaboradores asociadas a trabajos paralelos en el proyecto.

## Práctica aplicada en el repositorio

- La rama `develop` está presente y se usa como rama de integración.
- Las ramas de trabajo se crean desde `develop` y se integran nuevamente en `develop`.
- Los cambios documentados en el README se hicieron en la rama `Modelado_EV2_Mauricio_Ferreyra` y se integraron a `develop`.
- El merge de la rama personal en `develop` se realizó con mensajes de commit de documentación.

## Convenciones de commit aplicadas

En los cambios realizados en el proyecto se emplean prefijos claros en los mensajes de commit:

- `docs:` para cambios en documentación.
- `feat:` para nuevas funcionalidades.
- `fix:` para correcciones.
- `refactor:` para mejoras internas.

### Ejemplo aplicado

```bash
git commit -m "docs: actualización y reorganización de secciones en README"
```

## Integración de los cambios

- La rama `Modelado_EV2_Mauricio_Ferreyra` se comprometió localmente con los cambios del README.
- Los cambios se fusionaron en la rama `develop` mediante un merge controlado.
- `develop` mantiene la integración de las mejoras documentadas y actúa como la rama principal de integración.