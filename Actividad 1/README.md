# imt2200_actividad1
Edite este archivo agregando información útil para quien lo revise

- Taché el texto en los puntos que no quiero ejecutar.

Ahora enumeraré los lo que hace diferente este jupyter notebook respecto al anterior:
- Cambie el color de cmap de **Reds** a **Blues**.
- Le agregué a **manz** información sobre *el area* de cada manzana, en **km^2*.
- Le agregué a **manz** información sobre la **densidad d epoblacion**, dividiendo la poblacion de cada manzana entre su area.
- Hice que el valor minimo fuera el mínimo valor de densidad poblacional, con **min()**.
- Hice que el maximo valor fuera el ****percentil 99.7**, de tal forma que los valores superiores no desfiguraran el mapa, pues al haber pocos valores muy por encima del resto de valores, de no aplicar esta corrección se generaría un mapa blanco con unos pocos puntos azul oscuro.
- Agregué al mapa **2 archivos shp** de elaboración propia que representan las lineas de metro y tren de santiago, presentes y proyectadas. (realmente solo aguregué las proyectadas para que se vea el tren a Melipila)
- La generación del mapa la hice en un ciclo for, de tal forma que se hagan 2 mapas:
  - Uno con menos zoom que muestre los centros urbanos aledaños y conectados a Santiago.
  - Otro con mas zoom que muestre casi en exclusiva la ciudad de Santiago.


