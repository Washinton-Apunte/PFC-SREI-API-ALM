# PFC-SREI-API-ALM

FORM-TL-03: diseño y documentación del API REST con OpenAPI.
Proyecto: Sistema de Registro de Eventos Interculturales (SREI).
Aplicaciones Distribuidas, UTEQ.

## Propósito

En este taller se diseña y documenta el contrato del API REST usando OpenAPI, es decir, el acuerdo escrito de cómo se comunicarán el cliente y el servidor antes de programar el backend. El contrato corresponde al microservicio servicio-eventos del SREI, que atiende el proceso central del negocio: el docente prepara un borrador, envía la propuesta, la coordinación la aprueba o rechaza y el evento aprobado se publica. Este diseño servirá de base para implementar el API en la práctica PE-U2 (GA-SUM-03) y para la documentación de la entrega 2 del Proyecto Fin de Curso (TA-PFC-E2).

## Equipo ALM

| Integrante | Rama | Recurso |
|---|---|---|
| Washington Germán Apunte Pazmiño | `washington/borradores` | Borradores |
| Jordan Josue Loor Suárez | `jordan/propuestas` | Propuestas |
| César Abrahan Macías Vásquez | `cesar/eventos` | Eventos |

## Base del diseño

[Repositorio de FORM-TL-02](https://github.com/jloors13/PFC-SREI-ALM)

## Estructura prevista

- `docs/api/`: contrato OpenAPI, colección y entorno de Postman.
- `docs/secciones/`: partes del documento de cada integrante.
- `docs/evidencias/`: captura de la validación.
- `docs/caratula/`: carátula del SGA.
- `docs/form-tl-03.tex` y `.pdf`: documento del taller.

## Uso (cuando los archivos estén en main)

1. Contrato: copiar `docs/api/openapi.yaml` en https://editor.swagger.io
2. Postman: importar la colección y el entorno de `docs/api/`, y seleccionar el entorno.
3. Documento: se necesita una distribución LaTeX con `pdflatex`. Desde la raíz del repositorio:

```powershell
cd docs
pdflatex form-tl-03.tex
pdflatex form-tl-03.tex
```