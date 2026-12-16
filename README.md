# VOXFIRE Arena

Shooter de vóxeles en primera persona que se juega en el navegador. Personaliza tu robot, elige uno de 8 mapas y aguanta oleadas de robots en un mundo de bloques que se puede romper y construir.

## Cómo jugar

Abre `index.html` en el navegador (Chrome, Edge o Firefox). Tampoco hace falta instalar nada. Si el navegador no deja usar el ratón al abrir el archivo directamente, sírvelo en local:

```
python -m http.server 8765
```

y entra en `http://127.0.0.1:8765`.

## Controles

| Tecla | Acción |
|---|---|
| WASD | Moverse |
| Ratón | Apuntar |
| Clic izquierdo | Disparar |
| Clic derecho | Mirilla |
| Espacio | Saltar |
| Shift | Correr |
| Q | Dash |
| E | Poner bloque |
| 1, 2, 3 o rueda | Cambiar arma |
| R | Recargar |
| Esc | Pausa |

## Contenido

- **Avatar**: nombre, color del traje, color del visor y accesorio (antena, cuernos, cresta o gorra).
- **8 mapas**: Atardecer, Tundra, Volcán (la lava quema), Ciudad neón, Selva, Desierto, Laberinto e Islas del cielo.
- **3 armas**: rifle, escopeta y francotirador.
- **Trampolines** cian que te lanzan a los tejados y las islas.
- **Bloques destructibles**: los disparos rompen muros y los robots abren paso si se atascan.
- **Oleadas** de robots cada vez más numerosos y precisos, con récord guardado en el navegador.

## Tecnología

Un solo `index.html` con JavaScript y [three.js](https://threejs.org/) r128 (licencia MIT, incluido como `three.min.js`).
