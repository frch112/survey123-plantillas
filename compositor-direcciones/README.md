# Compositor de direcciones colombianas para Survey123

“Cra 27 No. 45-10”, “KR 27 45 10”, “Carrera 27 #45-10”: la misma dirección, tres registros distintos.

Esta plantilla arma la dirección por partes (tipo de vía, número, letra, Bis, cuadrante, número generador y distancia) y guarda una sola dirección, siempre con la misma estructura.

![Compositor de direcciones en Survey123](img/vista-formulario.png)

## ⬇️ Descarga

**[Descargar compositor-direcciones-v1.0.zip](https://github.com/frch112/survey123-plantillas/releases/download/compositor-direcciones-v1.0/compositor-direcciones-v1.0.zip)**

El .zip trae el XLSForm y la carpeta `media` con la imagen de ayuda del formulario.

## Qué hace

- **Tipo de vía** desde una lista con códigos estándar: `CL`, `KR`, `AC`, `AK`, `DG`, `TV`…
- **Letra, Bis y cuadrante** opcionales, para la vía y para el número generador.
- **Números validados**: mayores que 0; la distancia es 0 si el predio está en la esquina.
- **Complemento opcional**: apartamento, torre, local, bodega…
- **Un cálculo** arma la dirección final, por ejemplo: `KR 56 No 167 A - 25`
- **Solo se guarda el campo `direccion`.** Las partes usan `bind::esri:fieldType = null`, así que no agregan campos a tu capa.

## Cómo usarla

**Como formulario independiente**

1. Descarga y descomprime el .zip.
2. Abre la carpeta en Survey123 Connect o Survey123 Studio.
3. Publica la encuesta.

**Dentro de tu propio formulario**

1. Copia a tu hoja `survey` el grupo `grp_comp_direccion` completo y la pregunta `direccion`.
2. Copia a tu hoja `choices` las listas `tipo_via`, `letras`, `si_no`, `cuadrante` y `tipo_complemento`.
3. Copia `media/composicion-direcciones.png` a la carpeta `media` de tu encuesta.

## Estructura de la dirección

| Campo | Pregunta | Obligatorio |
|---|---|---|
| `tipo_via` | Tipo de vía | Sí |
| `numero_via` | Número de vía | Sí |
| `letra_via` | Letra de la vía | No |
| `bis` | ¿Es Bis? | No |
| `cuadrante_via` | Cuadrante de la vía | No |
| `numero_placa` | Número generador | Sí |
| `letra_placa` | Letra del número generador | No |
| `cuadrante_placa` | Cuadrante del número generador | No |
| `distancia` | Distancia en metros | Sí |
| `tipo_complemento` / `valor_complemento` | Complemento | No |
| **`direccion`** | **Dirección compuesta (el único campo que se guarda)** | Sí |

## Limitaciones

- Pensada para direcciones **urbanas con nomenclatura numérica**.
- No cubre direcciones rurales (veredas, kilómetros sobre una vía) ni avenidas con nombre propio sin número.
- Los códigos de tipo de vía siguen la nomenclatura de Bogotá. Revisa la norma de tu municipio antes de usarla en otro.

## Versiones

- **v1.0** (diciembre de 2026): primera versión pública.

## Licencia

CC BY 4.0: úsala y adáptala libremente, citando la fuente.

## Autor

**Edgar Zafra** · [LinkedIn](https://www.linkedin.com/in/edgarzafra)

¿Le agregarías algo? Abre un *issue* o escríbeme por LinkedIn.
