<p align="center">
  <img src="assets/icon.png" alt="SINDEN Nesting Optimizer" width="88" height="88" />
</p>

<h1 align="center">SINDEN Nesting Optimizer</h1>

<p align="center">
  <strong>Programa gratuito para Windows que acomoda piezas DXF de cualquier forma sobre láminas, para corte CNC láser o plasma.</strong><br />
  Funciona sin internet · Sin cuentas · Sin suscripciones · 6 idiomas (ES, EN, PT, FR, DE, IT)
</p>

<p align="center">
  <a href="https://github.com/alvaro-sandoval/sinden-nesting-optimizer/releases/latest"><strong>⬇️ Descargar para Windows</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/MANUAL.es.md"><strong>📖 Manual de usuario</strong></a>
  &nbsp;·&nbsp;
  <a href="README.md"><strong>🇺🇸 Read in English</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.sinden.com.co"><strong>🌐 www.sinden.com.co</strong></a>
</p>

---

<p align="center">
  <img src="screenshots/principal.png" alt="Anidado de 371 piezas en 4 láminas" width="900" />
</p>

| Piezas dentro de huecos | Reporte PDF para el taller | Unidades, idioma y tema |
|---|---|---|
| <img src="screenshots/huecos.png" alt="Piezas dentro de huecos" /> | <img src="screenshots/reporte-pdf.png" alt="Reporte PDF para el taller" /> | <img src="screenshots/configuracion.png" alt="Unidades, idioma y tema" /> |

---

## ¿Por qué existe este programa?

En **SINDEN** nos hemos beneficiado durante muchos años de programas gratuitos y de código abierto. **SINDEN Nesting Optimizer** es nuestra forma de retribuir: un programa de anidado listo para el taller, **gratuito para uso personal y comercial**, sin registros ni límites artificiales. Es el compañero de nuestro [Optimizador de Cortes SINDEN](https://github.com/alvaro-sandoval/sinden-cut-optimizer) (cortes rectos con guillotina).

> **Sobre este repositorio:** aquí se publican el instalador para Windows y la documentación. El código fuente se mantiene privado.

---

## ⬇️ Descarga e instalación

En [**Releases**](https://github.com/alvaro-sandoval/sinden-nesting-optimizer/releases/latest) descargue:

| Archivo | Para quién | Tamaño |
|---|---|---:|
| `SINDEN.Nesting.Optimizer_…_x64-setup.exe` | La mayoría de usuarios | ~36 MB |
| `SINDEN.Nesting.Optimizer_…_x64_en-US.msi` | Instalaciones de empresa (MSI) | ~36 MB |

**Requisitos:** Windows 10 u 11 de 64 bits. No necesita internet para trabajar.

> ⚠️ **Este programa no tiene certificado de Windows** (los certificados comerciales son de pago y el programa es gratuito). Al instalarlo puede aparecer la pantalla azul **«Windows protegió su PC»**: haga clic en **«Más información»** y luego en **«Ejecutar de todas formas»**. Descárguelo solo desde esta página; cada versión publica los códigos **SHA-256** para comprobar que el archivo es el original.

El programa calcula en su computador: no sube sus piezas ni sus proyectos a internet. Solo se conecta cuando usted pulsa «Buscar actualizaciones» o «Donar». Los cambios de cada versión están en [Releases](https://github.com/alvaro-sandoval/sinden-nesting-optimizer/releases).

---

## ✨ Funciones principales

- **Piezas DXF de cualquier forma**, con huecos; puede poner piezas pequeñas dentro de los huecos de otras. La cantidad se puede leer del nombre del archivo (por ejemplo `brida_C4.dxf`).
- **Láminas** de varias medidas, con refilado, separación y márgenes; giros por pieza (incluido giro libre) y espejo.
- **Corte compartido** (opcional) y **microuniones** para que las piezas no se caigan.
- **Candados**: conserve las láminas que ya quedaron bien y vuelva a calcular el resto.
- **Exporta** DXF para la máquina (con círculos y arcos exactos), reporte PDF, listado de piezas, imágenes PNG/SVG y etiquetas con código QR.
- **Milímetros, centímetros y pulgadas**, tema claro y oscuro, manual dentro del programa (`F1`).

> **Antes de cortar en serie:** corte primero una lámina de prueba y verifique medidas, sobre todo si usa corte compartido (el ancho de corte debe coincidir con el de su máquina) o microuniones. Revise siempre el DXF antes de enviarlo a la máquina.

---

## ♥ Apoyar el proyecto

El programa es gratuito y lo seguirá siendo. Si le ahorra material y tiempo, puede apoyar su desarrollo con una [donación voluntaria por PayPal](https://www.paypal.com/donate/?hosted_button_id=9SQFTA57UALT6). ¡Gracias!

---

## 📄 Licencia y créditos

- **SINDEN Nesting Optimizer** es **software gratuito (freeware)**: puede descargarlo, instalarlo y usarlo sin costo para fines personales o comerciales. No se permite vender el instalador ni distribuirlo como obra propia. Se entrega sin garantía: el usuario debe revisar los resultados antes de cortar.
- El motor de anidado usa [**PackingSolver**](https://github.com/fontanf/packingsolver) de Florian Fontan (licencia MIT). Todas las licencias de terceros están en [`LICENCIAS_TERCEROS.txt`](LICENCIAS_TERCEROS.txt) y dentro del instalador.
- Desarrollado por SINDEN con la ayuda de los asistentes de inteligencia artificial Claude (Anthropic) y Gemini (Google).

---

## 💬 Comentarios y errores

Abra un [Issue](https://github.com/alvaro-sandoval/sinden-nesting-optimizer/issues) en este repositorio. En **Menú → Acerca de** puede consultar la versión; el registro de diagnóstico del programa ayuda a revisar cualquier fallo.
