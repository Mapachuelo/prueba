# Documentación vigente

Documentación de requisitos y diagramas de casos de uso del SGP. Es la fuente actual; la documentación reemplazada se conserva congelada en [`../old/`](../old/).

| Archivo | Contenido | Formato |
|---------|-----------|---------|
| [`formato_ieee830.md`](formato_ieee830.md) | ERS v4.0 conforme a IEEE 830: alcance, funciones, RF0–RF18, RNF, interfaces, restricciones y apéndices A–E (casos de uso, ER, mockups, glosario y matriz de trazabilidad). | Markdown |
| [`casos-uso.drawio`](casos-uso.drawio) | Diagrama UML de casos de uso: frontera del sistema, 3 actores primarios, 3 secundarios, 32 casos de uso y relaciones `include`/`extend`. | draw.io (1 página) |

## Generación

```bash
node scripts/generar-drawio.js
```

El script escribe este diagrama y regenera `../modelos-uml.drawio` con las 6 páginas restantes (clases, secuencias, estados, despliegue y ER). No editar los `.drawio` a mano: se sobrescriben.

## Enlaces externos

- Requisitos anteriores: [`../old/formato_ieee830-v3.0.md`](../old/formato_ieee830-v3.0.md)
- Arquitectura: [`../diseno-tecnico.md`](../diseno-tecnico.md)
- Modelo de datos: [`../modelo-datos.md`](../modelo-datos.md)
- Plan de pruebas: [`../plan-pruebas.md`](../plan-pruebas.md)
- Mockups: [`../mockups.md`](../mockups.md)
