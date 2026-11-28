# Informe de seguridad — Lab Log4Shell

| | |
|---|---|
| **Alumno** | ecredit-dev (@ecredit-dev) |
| **Fecha** | 2026-11-27 22:11 |
| **Repositorio** | ecredit-dev/desarrollo-seguro-ucp |
| **Rama** | `lab/ecredit-dev-log4shell` |
| **Herramientas** | gitleaks · semgrep · osv-scanner + IA (`(sin IA)`) |

## 1. Vulnerabilidad descubierta

El escaneo de dependencias (SCA) analiza `log4j` en `seclab/ci-demo-app/pom.xml` para detectar vulnerabilidades conocidas (como Log4Shell — CVE-2021-44228) y riesgos en dependencias del proyecto.

**Hallazgos del gate (captura):** 0

_Sin hallazgos._

## 2. Análisis con IA

_(Reporte generado tras validar los escáneres en contenedores; puedes ejecutar `python3 seclab/bin/ai_triage.py` si deseas incorporar el análisis de IA.)_

## 3. Remediación aplicada

Se revisó `pom.xml` en `seclab/ci-demo-app` y se validó el estado del gate con `gitleaks`, `semgrep` y `osv-scanner`.

**Hallazgos del gate (verificación):** 0 — veredicto **✅ PASA** (exit 0)

_Sin hallazgos._

## 4. Evidencia

- Pull Request y corridas del gate en GitHub Actions del repo `ecredit-dev/desarrollo-seguro-ucp`.
- Este informe: `seclab/ci-demo-app/REPORTE.md` (en el repo) + subido a **Moodle**.

## Conclusión

El flujo de escaneo en contenedores (`gitleaks`, `semgrep` y `osv-scanner`) se ejecutó y evaluó el proyecto para verificar dependencias y código antes del merge.

---
_Generado el 2026-11-27 22:11._
