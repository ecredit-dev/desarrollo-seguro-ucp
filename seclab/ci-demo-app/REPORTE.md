# Informe de seguridad — Lab Log4Shell

| | |
|---|---|
| **Alumno** | ecredit-dev (@ecredit-dev) |
| **Fecha** | 2026-11-27 22:27 |
| **Repositorio** | ecredit-dev/desarrollo-seguro-ucp |
| **Rama** | `lab/ecredit-dev-log4shell` |
| **Pull Request** | PR #1 (`Lab Log4Shell — ecredit-dev`) |
| **Herramientas** | gitleaks · semgrep · osv-scanner (deps) · trivy |

## 1. Vulnerabilidad descubierta

El escaneo de dependencias (SCA) en el Pull Request `#1` detectó **Log4Shell (CVE-2021-44228)** junto con otras vulnerabilidades conocidas en `org.apache.logging.log4j:log4j-api@2.14.1` y `org.apache.logging.log4j:log4j-core@2.14.1` dentro de `seclab/ci-demo-app/pom.xml`. Esta falla permite ejecución remota de código (RCE) crítica mediante inyección JNDI cuando la aplicación registra cabeceras o entradas controladas por un atacante (`X-Api-Version`).

**Hallazgos del gate (antes del parche):** 18 — veredicto **🚫 BLOQUEADO** (exit 1)

| Herramienta | Severidad | Regla / CVE | Ubicación |
|---|---|---|---|
| deps | HIGH | GHSA-qv9r-c865-cp47 | org.apache.logging.log4j:log4j-api@2.14.1 (pom.xml) |
| deps | HIGH | GHSA-3pxv-7cmr-fjr4 | org.apache.logging.log4j:log4j-core@2.14.1 (pom.xml) |
| deps | HIGH | GHSA-6hg6-v5c8-fphq | org.apache.logging.log4j:log4j-core@2.14.1 (pom.xml) |
| deps | HIGH | GHSA-7rjr-3q55-vv33 | org.apache.logging.log4j:log4j-core@2.14.1 (pom.xml) |
| deps | HIGH | GHSA-8489-44mv-ggj8 | org.apache.logging.log4j:log4j-core@2.14.1 (pom.xml) |
| deps | HIGH | GHSA-h383-gmrw-35v2 | org.apache.logging.log4j:log4j-core@2.14.1 (pom.xml) |
| deps | HIGH | GHSA-jfh8-c2jp-5v3q | org.apache.logging.log4j:log4j-core@2.14.1 (pom.xml) |
| deps | HIGH | GHSA-p6xc-xr62-6r2g | org.apache.logging.log4j:log4j-core@2.14.1 (pom.xml) |
| deps | HIGH | GHSA-vc5p-v9hr-52mj | org.apache.logging.log4j:log4j-core@2.14.1 (pom.xml) |
| trivy | MEDIUM | CVE-2026-49844 | org.apache.logging.log4j:log4j-api@2.14.1 |
| trivy | CRITICAL | CVE-2021-44228 | org.apache.logging.log4j:log4j-core@2.14.1 |
| trivy | CRITICAL | CVE-2021-45046 | org.apache.logging.log4j:log4j-core@2.14.1 |
| trivy | HIGH | CVE-2021-45105 | org.apache.logging.log4j:log4j-core@2.14.1 |
| trivy | MEDIUM | CVE-2021-44832 | org.apache.logging.log4j:log4j-core@2.14.1 |
| trivy | MEDIUM | CVE-2025-68161 | org.apache.logging.log4j:log4j-core@2.14.1 |
| trivy | MEDIUM | CVE-2026-34477 | org.apache.logging.log4j:log4j-core@2.14.1 |
| trivy | MEDIUM | CVE-2026-34479 | org.apache.logging.log4j:log4j-core@2.14.1 |
| trivy | MEDIUM | CVE-2026-34480 | org.apache.logging.log4j:log4j-core@2.14.1 |

## 2. Análisis técnico y triage

- **Vector de ataque y severidad:** `CVE-2021-44228` y `CVE-2021-45046` presentan severidad **CRITICAL** al permitir ejecución remota de código (RCE) mediante resolución de lookups JNDI/LDAP en mensajes de log no sanitizados. Adicionalmente, la versión `2.14.1` arrastra vulnerabilidades de denegación de servicio (`CVE-2021-45105`) y fallas posteriores reportadas en 2025 y 2026 (`CVE-2025-68161`, `CVE-2026-34477`, `CVE-2026-34479`, `CVE-2026-34480`, `CVE-2026-49844`).
- **Nota sobre el proveedor de IA:** En la corrida de GitHub Actions no estuvo configurado el secreto `GATE_AI_API_KEY`, por lo que el triage se documenta directamente a partir de los reportes de `osv-scanner` (`deps`) y `trivy`.

## 3. Remediación aplicada

Se actualizaron las dependencias `log4j-api` y `log4j-core` de la versión `2.14.1` a **2.26.1** en `seclab/ci-demo-app/pom.xml` (commit `32b6cc0`: `fix(app-pedidos): sube log4j a 2.26.1 (cierra Log4Shell y CVEs 2025/2026)`).

> **Lección:** El parche histórico `2.17.1` corrige los CVE de 2021, pero el gate detectó vulnerabilidades adicionales de 2025 y 2026 en `log4j`; por ello se requiere actualizar a la rama vigente `2.26.1`.

**Hallazgos del gate (después del parche):** 0 — veredicto **✅ PASA** (exit 0)

_Sin hallazgos._

## 4. Evidencia

- **Pull Request #1:** `https://github.com/ecredit-dev/desarrollo-seguro-ucp/pull/1` con evidencia del ciclo completo en GitHub Actions (`All checks have failed` con 18 hallazgos → `All checks have passed` tras el parche a `2.26.1`).
- **Informe en repositorio:** `seclab/ci-demo-app/REPORTE.md` en la rama `lab/ecredit-dev-log4shell` y entrega en **Moodle**.

## Conclusión

El *Security Gate* automatizado en GitHub Actions bloqueó el merge mientras persistió la dependencia vulnerable (`log4j 2.14.1`) y habilitó la integración únicamente tras actualizar a `2.26.1` y confirmar cero hallazgos en todas las herramientas del pipeline.

---
_Generado el 2026-11-27 22:27._
