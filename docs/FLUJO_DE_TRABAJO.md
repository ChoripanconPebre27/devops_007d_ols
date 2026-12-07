# Flujo de trabajo, ramas y convenciones del repositorio

Este documento define **cómo se organiza el código** en este repositorio: qué modelo de ramificación se usa, para qué sirve cada rama, cómo se nombran las ramas y los commits, cómo se integran los cambios con Pull Requests y cómo se puede rastrear una imagen en ejecución hasta su código fuente.

## 1. Modelos de ramificación (comparación)

| | **Git Flow** | **GitHub Flow** | **Trunk-based** |
|---|---|---|---|
| Ramas permanentes | `main` y `develop` | Solo `main` | Solo el tronco (`main`) |
| Ramas temporales | `feature/*`, `release/*`, `hotfix/*` | Una rama corta por cambio | Ramas de vida muy corta (horas o 1-2 días) o commits directos |
| Cómo se integra | Pull Request hacia `develop`; `release` y `hotfix` hacia `main` | Pull Request hacia `main` | Integración muy frecuente al tronco |
| Versionado | Etiquetas (*tags*) en `main` por versión | `main` siempre es desplegable | Versiones desde el tronco, con *feature flags* |
| Cuándo conviene | Entregas planificadas y versionadas; varios cambios en paralelo; se necesita corregir producción sin frenar lo nuevo | Despliegue continuo, equipos pequeños, una sola versión en producción | Equipos con pruebas automáticas muy sólidas y despliegue continuo |
| Ventajas | Orden y trazabilidad; `main` siempre estable; soporte natural de *hotfix* y *releases* | Simple; pocas reglas; integración rápida | Menos conflictos de *merge*; ciclo muy rápido |
| Desventajas | Más ramas y *merges*; más lento para entrega continua | No contempla varias versiones a la vez; depende de buenas pruebas | Exige disciplina, *feature flags* y una batería de pruebas confiable |

## 2. Modelo elegido: Git Flow

*(Texto de la Evaluación Parcial 1, conservado del README original.)*

Para este proyecto se ha seleccionado e implementado el modelo de ramificación **Git Flow**, justificado por las siguientes razones clave:

* **Control estricto y trazabilidad:** permite separar claramente el código en desarrollo activo (`develop`), las correcciones urgentes en producción (`hotfix/*`), las nuevas características (`feature/*`) y el entorno estable listo para entrega (`main`).
* **Entornos aislados:** facilita simular un entorno de trabajo donde múltiples funcionalidades o correcciones se desarrollan en paralelo sin interferir con la estabilidad del sistema base.
* **Alineación con estándares empresariales:** Git Flow es idóneo para proyectos que requieren un versionado formal mediante etiquetas (*tags*) y entregas estructuradas.

<!-- COMPLETAR POR EL EQUIPO (redacción propia, sin IA): 2 o 3 líneas explicando por qué Git Flow
     y no GitHub Flow ni trunk-based para ESTE proyecto (por ejemplo: relación con el pipeline,
     el despliegue a Kubernetes, el trabajo en pareja). La rúbrica (IE2) pide justificar "frente a otros enfoques". -->

## 3. Ramas del repositorio y su propósito

| Rama | Tipo | Propósito | Se crea desde | Se integra en |
|---|---|---|---|---|
| `main` | Permanente | Código estable, listo para entrega. Cada versión lleva una etiqueta (`v1.0.0`) | — | — |
| `develop` | Permanente | Integración de todo lo que está en desarrollo | — | `main` (vía `release`) |
| `feature/<nombre>` | Temporal | Una funcionalidad o mejora nueva | `develop` | `develop` (Pull Request) |
| `hotfix/<nombre>` | Temporal | Corrección urgente sobre lo que está en `main` | `main` | `main` y luego `develop` (Pull Request) |
| `release/v<versión>` | Temporal | Preparar una versión: solo ajustes finales y documentación | `develop` | `main` y luego `develop` |
| `dependabot/*` | Automática | Actualizaciones de dependencias que abre Dependabot (semanal) | `develop` | `develop` (Pull Request) |
| `demo/falla-*` | Temporal | Demostración de que el pipeline se detiene (`scripts/demo-falla-pipeline.sh`). **Nunca se integra** | `main` | No se integra; se cierra el PR y se borra |

### Convención de nombres de ramas

* Funcionalidades: `feature/<descripcion-breve>` → ej. `feature/snyk-sonarcloud`
* Correcciones urgentes: `hotfix/<descripcion-del-error>` → ej. `hotfix/correccion-urgente`
* Versiones: `release/v<mayor>.<menor>.<parche>` → ej. `release/v1.1.0`
* Solo minúsculas, palabras separadas por guion, sin espacios ni tildes.
* Las ramas temporales **se borran** después de integrarse.

### Estado real del repositorio

| Elemento | Detalle |
|---|---|
| Etiqueta `v1.0.0` | Primera versión estable, con el pipeline de CI |
| `hotfix/correccion-urgente` | Integrada mediante el Pull Request #1 |
| Pull Request #2 | Sincronizó `main` con `develop` después del hotfix |
| `feature/snyk-sonarcloud` | Integrada mediante el Pull Request #6 (análisis con Snyk y SonarCloud) |
| Dependabot | Abre Pull Requests semanales hacia `develop` |

## 4. Flujo de trabajo

```
feature/x ──PR──► develop ──release/vX.Y.Z──PR──► main ──► tag vX.Y.Z
                     ▲                              │
                     └──── merge de vuelta ◄────────┤
hotfix/y ──────────────────────PR──────────────────►┘ (y luego a develop)
```

### 4.1 Agregar una funcionalidad (`feature`)

```bash
git checkout develop && git pull origin develop      # partir de lo último
git checkout -b feature/<nombre>                     # rama nueva desde develop
# ...editar archivos...
git add <archivos>
git commit -m "feat(<alcance>): <qué se agrega>"     # ver convención de commits
git push -u origin feature/<nombre>                  # subir la rama
# En GitHub: Pull Request  feature/<nombre> → develop
# Con los checks en verde: Merge pull request, luego "Delete branch"
git checkout develop && git pull origin develop      # traer el resultado
git branch -d feature/<nombre>                       # borrar la rama local
```

### 4.2 Corregir algo urgente (`hotfix`)

```bash
git checkout main && git pull origin main            # partir de producción
git checkout -b hotfix/<nombre>
git add <archivos>
git commit -m "fix(<alcance>): <qué se corrige>"
git push -u origin hotfix/<nombre>
# En GitHub: Pull Request  hotfix/<nombre> → main  (merge con checks en verde)
git checkout main && git pull origin main
git tag -a v1.0.1 -m "Hotfix: <qué se corrige>" && git push origin v1.0.1
# Llevar el arreglo de vuelta a develop (para no perderlo):
git checkout develop && git pull origin develop
git merge main && git push origin develop
```

### 4.3 Publicar una versión (`release`)

```bash
git checkout develop && git pull origin develop
git checkout -b release/v1.1.0                       # solo ajustes finales
git push -u origin release/v1.1.0
# Pull Request release/v1.1.0 → main; luego:
git tag -a v1.1.0 -m "Versión 1.1.0" && git push origin v1.1.0
git checkout develop && git merge main && git push origin develop
```

## 5. Convención de commits (Conventional Commits)

Formato: `<tipo>(<alcance opcional>): <descripción en minúscula y en presente>`

| Tipo | Se usa para | Ejemplo de este proyecto |
|---|---|---|
| `feat` | Una funcionalidad nueva | `feat(k8s): agregar manifiestos de Istio y mTLS estricto` |
| `fix` | Corregir un error | `fix(ci): corregir captura de salida en la verificación de mTLS` |
| `docs` | Solo documentación | `docs: documentar el flujo de ramas` |
| `ci` | Pipeline y automatización | `ci: escanear la imagen con Trivy antes de publicarla` |
| `build` | Compilación y dependencias | `build: actualizar Spring Boot a 4.0.10` |
| `chore` | Mantenimiento sin cambio funcional | `chore: quitar las bases de datos del control de versiones` |
| `test` | Agregar o ajustar pruebas | `test(usuarios): cubrir el endpoint de lookup` |
| `refactor` | Reordenar código sin cambiar su comportamiento | `refactor(artelab): extraer el cliente de usuarios` |

Reglas:

* La primera línea tiene **máximo 72 caracteres** y no termina en punto.
* Si el cambio necesita contexto, se agrega una línea en blanco y un cuerpo que explique **qué se hizo y por qué** (decisión y configuración).
* Un commit = un cambio con sentido. No mezclar un arreglo con una funcionalidad.
* Los mensajes anteriores al acuerdo de esta convención no se reescriben: el historial no se modifica.

## 6. Pull Requests

* **Todo cambio a `main` entra por Pull Request.** No se hace *push* directo a `main`.
* Las funcionalidades van hacia `develop`; los *hotfix* y las *releases* hacia `main`.
* Cada PR usa la plantilla de `.github/pull_request_template.md`: qué cambia, por qué, y cómo se comprobó.
* El PR solo se integra con los checks en verde: `compliance`, `test-usuarios`, `test-artelab` y, hacia `main`, el análisis de SonarCloud.
* Se recomienda que **otra persona del equipo revise** el PR antes de integrarlo.
* Método de integración: *Merge commit*, para conservar el historial de la rama.
* La rama del PR se borra al integrarse.

Las reglas de protección de `main` (PR obligatorio, 1 aprobación y checks requeridos) se configuran con `scripts/configure-branch-protection.sh`.

## 7. Trazabilidad: del contenedor al código

Todo cambio queda enlazado de punta a punta:

```
commit (SHA) ─► Pull Request ─► checks del pipeline ─► imagen  ghcr.io/<dueño>/devops_007d_ols/<servicio>:<SHA>
                                                              └─► despliegue en Kubernetes (el mismo SHA)
```

| Si necesito saber… | Dónde mirar |
|---|---|
| De qué commit salió una imagen | La etiqueta de la imagen (el SHA) en *Packages* del repositorio |
| Qué cambió ese commit y quién lo aprobó | `git show <SHA>` y el Pull Request asociado |
| Qué imagen corre en el clúster | `kubectl -n artelab get deploy -o wide` (columna *IMAGES*) |
| Qué comprobó el pipeline | La pestaña *Actions*, en la ejecución de ese commit |

## 8. Flujo de integración continua

El pipeline (`.github/workflows/ci.yml`) se ejecuta en cada `push` a `develop` o `main` y en cada Pull Request hacia esas ramas. El detalle de cada job y de los controles que detienen el flujo está en el [README](../README.md), secciones 6 a 8.
