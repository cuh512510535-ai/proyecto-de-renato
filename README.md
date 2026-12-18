# RIFF CAPS — Proyecto integrador
Sistema web demostrativo de catálogo y pedidos para una tienda de gorras con diseños de portadas de álbumes y letras de canciones. Identidad visual negra y dorada con estética de disco de vinilo.

## Ejecutar
Abre `03_Software/index.html` en un navegador moderno. No requiere instalación ni dependencias. Alternativa: `cd 03_Software && python -m http.server 8000`.

## Estructura
- `01_Documentacion_Tecnica/Proyecto.md`: visión, planeación, requisitos, casos de uso, diseño y modelo.
- `02_Gestion_CI_CD/README.md`: flujo de integración y liberación.
- `03_Software/index.html`: aplicación web autocontenida.
- `04_Manual_de_Usuario/Manual.md`: guía de uso.
- `05_Pruebas_y_Calidad/Pruebas.md`: casos y criterios de aceptación.
- `06_Video_Demostrativo/Guion.md`: guion de presentación.
- `07_Colaboracion_Tecnica/CONTRIBUTING.md`: colaboración.

## Funciones
Catálogo de gorras por categoría (Álbumes, Letras y Edición limitada); búsqueda; filtro por categoría; carrito, cantidades y total MXN; confirmación demostrativa. Los datos, álbumes, letras y precios son ficticios; los versos son originales y no reproducen canciones reales.

## Limitaciones
No incluye backend, base de datos, inicio de sesión, inventario real, pasarela de pago ni envío. El carrito se reinicia al recargar. La confirmación no genera una compra real.

## Referencia y atribución
La organización de entregables toma como referencia académica ProyectoIntegradorFinal de ManuelPCMX (https://github.com/ManuelPCMX/ProyectoIntegradorFinal), que declara licencia MIT. Este repositorio desarrolla contenido nuevo para Riff Caps; no incorpora el software SIGSOP-Lab, sus credenciales ni sus datos. Véase `NOTICE`.
