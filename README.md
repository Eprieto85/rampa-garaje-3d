# 🚗 Rampa de garaje 3D – simulador interactivo

Simulador web en 3D para diseñar la rampa de acceso a un garaje residencial que tiene una diferencia de nivel de **32 cm** entre el andén y el piso interior, en un fondo máximo de **3,70 m** y sin hacer escalones.

Lo hice para resolver un problema real de mi casa: quería ver, antes de romper el piso, cómo entraría el carro (Chevrolet Tracker Turbo) y si iba a rozar el piso en algún punto.

🔗 **Demo en vivo:** https://eprieto85.github.io/rampa-garaje-3d/

![Corte lateral con flexómetro](docs/corte-lateral-v1.png)

## ¿Qué hace?

- **Modelo 3D a escala real** de la entrada: andén, puerta enrollable, rejilla de desagüe, muros, columna, vano interior y piso existente.
- **Dos diseños de rampa** para comparar:
  - **V1 – rampa continua:** tres tramos al 6 %, 12 % y 8 %.
  - **V2 – rampas cortas + descansos:** el largo de cada rampa se ajusta de 40 a 80 cm y los descansos planos se recalculan solos para cerrar en 3,70 m y +32 cm.
- **Conducción manual del carro:** con una barra deslizante, botones o las flechas del teclado. El carro sigue el perfil del piso y se inclina según el tramo en el que está; también puede entrar en reversa.
- **Cálculo de despeje en tiempo real:** usa la distancia entre ejes, los voladizos y la altura libre del vehículo para mostrar cuánto espacio queda entre el chasis y la rampa, y avisa si roza.
- **Flexómetro virtual** desde el borde de la reja, con marcas cada centímetro, para comparar el largo del carro y de la moto.
- **Ubicación de la moto** al fondo o atravesada en el antejardín.
- **Vistas rápidas:** desde la calle, corte lateral, desde adentro y planta. También se puede exagerar la altura ×4 para ver mejor las pendientes.

| Vista desde la calle | Corte lateral V2 | Planta |
|---|---|---|
| ![](docs/vista-calle.png) | ![](docs/corte-lateral-v2.png) | ![](docs/planta.png) |

## Medidas del diseño (V1)

![Tabla de medidas](docs/tabla-medidas.png)

| Distancia desde la reja | Altura terminada | Cuánto rebajar |
|---|---|---|
| 0–20 cm (puerta + rejilla) | 0 | 32 cm |
| 120 cm | +6 cm | 26 cm |
| 270 cm | +24 cm | 8 cm |
| 370 cm | +32 cm | 0 |

## Tecnologías

- **Three.js** (r160) cargado desde CDN como módulo ES, con OrbitControls.
- Geometría por extrusión del perfil de la rampa (`ExtrudeGeometry`).
- Texturas generadas con **Canvas 2D** (baldosas, enchape, asfalto y cinta métrica), sin imágenes externas.
- HTML, CSS y JavaScript sin frameworks ni paso de compilación: es un solo archivo `index.html`.

## Ejecutarlo localmente

```bash
git clone https://github.com/Eprieto85/rampa-garaje-3d.git
cd rampa-garaje-3d
python3 -m http.server 8000   # o cualquier servidor estático
# abrir http://localhost:8000
```

## Notas

- Las alturas y distancias de la rampa son las del diseño. Los anchos y el fondo del interior son aproximados.
- El cálculo de despeje es una estimación geométrica y no reemplaza el criterio de un ingeniero o maestro de obra.
- Antes de modificar el andén o la fachada, consulta la norma de espacio público de tu municipio.

## Autor

**Edisson Prieto** – [LinkedIn](https://www.linkedin.com/in/eprietog/) · [GitHub](https://github.com/Eprieto85)

Desarrollado con asistencia de IA (Claude) para el modelado y el código.

Licencia MIT.
