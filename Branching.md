<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sistema de Branching</h1>
<p>BrigadaHostel utiliza <strong>GitFlow</strong> para organizar el trabajo colaborativo: dos ramas permanentes (<code>main</code> y <code>develop</code>) y ramas de soporte temporales, integradas siempre mediante Pull Requests.</p>
<blockquote>
<p>Las secciones marcadas con <strong>(a confirmar)</strong> son acuerdos propuestos que el equipo todavía debe validar.</p>
</blockquote>
<hr>
<h2>1. Ramas permanentes</h2>

Rama | Contenido
-- | --
main | Versión entregada. Solo cambia al cerrar cada evidencia.
develop | Integración de funcionalidades terminadas durante la evidencia.


<p>Estas opciones se configuran desde <strong>Settings</strong> del repositorio y requieren permisos de administrador.</p>
<h2>10. Historial del flujo en el proyecto</h2>
<p>El uso de GitFlow fue evolucionando a lo largo de las evidencias:</p>
<ul>
<li><strong>Evidencia 2:</strong> ramas nombradas libremente por módulo, evidencia e integrante. Sin convención de commits.</li>
<li><strong>Evidencia 3:</strong> primer uso del prefijo <code>feature/</code> (<code>feature/dashboard-ev3</code>, <code>feature/modelado-ev3</code>, <code>feature/quienes-somos</code>, <code>feature/index.html</code>) e integración por Pull Request hacia <code>develop</code>. Convivió con merges locales hacia <code>develop</code> sin PR.</li>
<li><strong>Evidencia 4:</strong> vuelta a nombres sin prefijo (<code>Area-EvN-Integrante</code>), aunque la integración se hizo mayormente por Pull Request (#32 a #42). Se empezaron a usar mensajes con Conventional Commits. El cierre se integró en <code>main</code> como <code>Merge Ev.4</code>.</li>
<li><strong>Evidencia 5:</strong> adopción de prefijos (<code>feature/</code>, <code>fix/</code>) con tema, evidencia e integrante, Pull Requests hacia <code>develop</code> (#43 a #48) y Conventional Commits con ámbito.</li>
</ul>
<p><strong>Pendientes identificados</strong> a partir del historial:</p>
<ul>
<li>Todavía hay merges y commits directos sobre <code>develop</code> sin Pull Request.</li>
<li>Algunos mensajes de commit no siguen la convención.</li>
<li><code>main</code> se actualiza por merge directo, sin rama <code>release/</code> ni tags.</li>
</ul>
<p>Las ramas de evidencias anteriores <strong>no se renombran ni se eliminan</strong>: quedan como registro del trabajo de cada entrega. La convención de este documento se aplica a partir de su publicación.</p></body></html><!--EndFragment-->
</body>
</html># 🌳 Sistema de Branching

BrigadaHostel utiliza **GitFlow** para organizar el trabajo colaborativo: dos ramas permanentes (`main` y `develop`) y ramas de soporte temporales, integradas siempre mediante Pull Requests.

> Las secciones marcadas con **(a confirmar)** son acuerdos propuestos que el equipo todavía debe validar.

---

## 1. Ramas permanentes

| Rama      | Contenido                                                        |
| --------- | ---------------------------------------------------------------- |
| `main`    | Versión entregada. Solo cambia al cerrar cada evidencia.         |
| `develop` | Integración de funcionalidades terminadas durante la evidencia.  |

Ninguna de las dos recibe commits directos: todo cambio entra por Pull Request.

## 2. Ramas de soporte

| Prefijo      | Sale de   | Se integra en           | Uso                                          |
| ------------ | --------- | ----------------------- | -------------------------------------------- |
| `feature/`   | `develop` | `develop`               | Funcionalidad nueva.                         |
| `fix/`       | `develop` | `develop`               | Corrección no urgente.                       |
| `docs/`      | `develop` | `develop`               | Cambios solo de documentación.               |
| `release/`   | `develop` | `main` **y** `develop`  | Preparar el cierre de una evidencia.         |
| `hotfix/`    | `main`    | `main` **y** `develop`  | Corrección urgente sobre lo ya entregado.    |

> `fix/` y `docs/` no forman parte del GitFlow clásico; se agregan para distinguir correcciones y documentación de las funcionalidades nuevas.

## 3. Convención de nombres

```
<tipo>/<tema>-ev<N>-<nombre-apellido>
```

- Todo en minúsculas, palabras separadas por guiones.
- Sin tildes ni `ñ` (generan problemas de codificación en Windows y en algunas terminales).
- El nombre del integrante es obligatorio en `feature/` y `docs/`, opcional en `fix/` y `hotfix/`.
- `release/` usa solo la versión: `release/0.5.0`.

| ✅ Correcto                                          | ❌ Evitar                                                  |
| ---------------------------------------------------- | ---------------------------------------------------------- |
| `feature/http-servicios-jsonserver-ev5-oscar-quevedo` | `feature/http-servicios-jsonserver-ev5-OscarQuevedo`       |
| `docs/modulo-huespedes-ev5-alejo-camolotto`          | `feature/documentacion_modulo_huespedes_EV5_AlejoCamolotto` |
| `fix/bpmn-header-colores`                            | `Corrección/Documentación----Evidencia3----Alejo-Camolotto` |

## 4. Flujo de trabajo para una tarea

```bash
# 1. Partir de develop actualizado
git switch develop
git pull origin develop

# 2. Crear la rama
git switch -c feature/reservas-ev6-nombre-apellido

# 3. Commits siguiendo la convención (ver sección 7)
git commit -m "feat(reservas): agregar filtro por fecha de ingreso"

# 4. Subir la rama
git push -u origin feature/reservas-ev6-nombre-apellido
```

5. Abrir un Pull Request hacia `develop`.
6. Otro integrante revisa y aprueba.
7. Se mergea y se borra la rama.

**Si `develop` avanzó mientras trabajabas:**

```bash
git switch develop && git pull origin develop
git switch feature/reservas-ev6-nombre-apellido
git merge develop
git push
```

## 5. Cierre de una evidencia (release)

Cada evidencia entregada se publica en `main` y se identifica con un tag.

```bash
git switch develop && git pull origin develop
git switch -c release/0.5.0
git push -u origin release/0.5.0
```

1. En `release/0.5.0` solo se hacen ajustes finales (README, textos, bugs menores).
2. Pull Request `release/0.5.0` → `main`, mergeado con **Create a merge commit**.
3. Tag sobre `main`:

   ```bash
   git switch main && git pull origin main
   git tag -a v0.5.0 -m "Evidencia 5"
   git push origin v0.5.0
   ```

4. Pull Request `main` → `develop`, para que los ajustes finales no se pierdan.

**Versionado:** `v0.N.0` corresponde a la Evidencia N. Los hotfixes incrementan el último número (`v0.5.1`).

```mermaid
gitGraph
  commit id: "Merge Ev.4"
  branch develop
  checkout develop
  commit id: "inicio EV5"
  branch feature/huespedes-ev5
  checkout feature/huespedes-ev5
  commit id: "feat"
  commit id: "docs"
  checkout develop
  merge feature/huespedes-ev5 id: "PR"
  branch release/0.5.0
  checkout release/0.5.0
  commit id: "ajustes finales"
  checkout main
  merge release/0.5.0 tag: "v0.5.0"
  checkout develop
  merge main id: "sync"
```

## 6. Hotfix

```bash
git switch main && git pull origin main
git switch -c hotfix/reservas-no-cargan
```

Pull Request hacia `main` (merge commit), tag `v0.5.1` y luego Pull Request `main` → `develop`.

## 7. Convención de commits

Se sigue [[Conventional Commits](https://www.conventionalcommits.org/es/)](https://www.conventionalcommits.org/es/):

```
<tipo>(<ámbito>): <descripción en imperativo y en minúscula>
```

| Tipo       | Uso                                              |
| ---------- | ------------------------------------------------ |
| `feat`     | Funcionalidad nueva.                             |
| `fix`      | Corrección de un error.                          |
| `docs`     | Documentación (README, wiki, diagramas).         |
| `style`    | Formato sin cambios de lógica.                   |
| `refactor` | Cambio interno sin cambiar el comportamiento.    |
| `test`     | Pruebas.                                         |
| `chore`    | Configuración, dependencias, CI.                 |

Ámbitos habituales: `huespedes`, `reservas`, `metricas`, `operaciones`, `dashboard`, `auth`, `home`, `bpmn`, `readme`.

| ✅ Correcto                                                     | ❌ Evitar                                   |
| -------------------------------------------------------------- | ------------------------------------------- |
| `refactor(huespedes): reemplazar tabla estática por datos dinámicos` | `Solucionar Bug Home`                  |
| `docs(bpmn): agregar diagrama de reserva en pdf`               | `feature/operaciones-modulo-dashboard`      |
| `fix(home): corregir navegación del header`                    | `Correccion 3 ReadME`                       |

El mensaje describe **qué cambia**, no el nombre de la rama ni el número de intento.

## 8. Pull Requests

- Todo cambio entra por Pull Request, incluidos los merges de cierre de evidencia.
- La descripción incluye: objetivo del cambio, cambios realizados, cómo probarlo y pruebas realizadas.
- Se requiere **al menos 1 aprobación** de otro integrante **(a confirmar)**.
- Método de merge **(a confirmar)**:
  - Hacia `develop`: **Squash and merge** (un commit por tarea).
  - Hacia `main`: **Create a merge commit** (nunca squash, para no desincronizar `main` y `develop`).
- La rama se borra después del merge.
- Para cerrar un issue automáticamente, incluir `Closes #N` en la descripción.

## 9. Configuración del repositorio

| Configuración                                              | Estado        |
| ---------------------------------------------------------- | ------------- |
| Rama por defecto                                           | `main` → cambiar a `develop` **(a confirmar)** |
| Protección de `main` y `develop` (PR obligatorio, 1 aprobación, sin push directo) | Pendiente |
| Borrado automático de ramas mergeadas                      | Pendiente     |
| Tags de versión                                            | Pendiente (sin tags hasta EV5) |

Estas opciones se configuran desde **Settings** del repositorio y requieren permisos de administrador.

## 10. Historial del flujo en el proyecto

El uso de GitFlow fue evolucionando a lo largo de las evidencias:

- **Evidencia 2:** ramas nombradas libremente por módulo, evidencia e integrante. Sin convención de commits.
- **Evidencia 3:** primer uso del prefijo `feature/` (`feature/dashboard-ev3`, `feature/modelado-ev3`, `feature/quienes-somos`, `feature/index.html`) e integración por Pull Request hacia `develop`. Convivió con merges locales hacia `develop` sin PR.
- **Evidencia 4:** vuelta a nombres sin prefijo (`Area-EvN-Integrante`), aunque la integración se hizo mayormente por Pull Request (#32 a #42). Se empezaron a usar mensajes con Conventional Commits. El cierre se integró en `main` como `Merge Ev.4`.
- **Evidencia 5:** adopción de prefijos (`feature/`, `fix/`) con tema, evidencia e integrante, Pull Requests hacia `develop` (#43 a #48) y Conventional Commits con ámbito.

**Pendientes identificados** a partir del historial:

- Todavía hay merges y commits directos sobre `develop` sin Pull Request.
- Algunos mensajes de commit no siguen la convención.
- `main` se actualiza por merge directo, sin rama `release/` ni tags.

Las ramas de evidencias anteriores **no se renombran ni se eliminan**: quedan como registro del trabajo de cada entrega. La convención de este documento se aplica a partir de su publicación.