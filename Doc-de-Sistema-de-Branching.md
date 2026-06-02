# Sistema de Branching - BrigadaHostel

Para garantizar un flujo de trabajo organizado y colaborativo, el proyecto utiliza el siguiente modelo de ramas y convenciones de commits.

## Modelo de Ramas

El repositorio se organiza siguiendo una adaptación de GitFlow:

1.  **`main`**: Rama productiva. Contiene el código estable y versiones finales de entrega.
2.  **`develop`**: Rama de integración. Aquí se consolidan todas las funcionalidades antes de pasar a `main`.
3.  **Ramas de Tareas (`feature/`, `fix/`, `docs/`)**:
    *   `feature/<nombre-tarea>`: Para nuevas funcionalidades.
    *   `fix/<nombre-error>`: Para corrección de errores.
    *   `docs/<tema>`: Para cambios en documentación.
4.  **Ramas de Evaluación Personal**:
    *   `DashBoard---Ev.2---<Nombre>`: Ramas específicas para entregas individuales.

### Flujo de Trabajo
- Todo cambio debe iniciar en una rama de tarea o personal.
- Una vez finalizada la tarea, se realiza un Pull Request (PR) hacia `develop`.
- Tras la validación en `develop`, se integran los cambios a `main`.

## Convenciones de Commits

Los mensajes de commit deben ser claros y descriptivos, utilizando los siguientes prefijos:

| Prefijo | Descripción | Ejemplo |
|:--- |:--- |:--- |
| `feat:` | Nueva funcionalidad | `feat: agregar formulario de reserva` |
| `fix:` | Corrección de error | `fix: corregir link roto en dashboard` |
| `refactor:` | Mejora de código sin cambiar funcionalidad | `refactor: limpiar estilos redundantes` |
| `docs:` | Cambios en documentación | `docs: actualizar guía de branching` |
| `style:` | Cambios de formato (espacios, comas, etc.) | `style: indentar archivos HTML` |

## Reglas de Oro
- **Commits Atómicos**: Cada commit debe representar un único cambio lógico.
- **Sin JavaScript**: Las funcionalidades deben resolverse mediante CSS puro siempre que sea posible.
- **Validación W3C**: Todo código HTML/CSS debe pasar los validadores oficiales.
