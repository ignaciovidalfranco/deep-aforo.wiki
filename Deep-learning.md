Las técnica principal que emplearemos será el uso de redes neuronales del tipo Single Shot Detector, que resuelven dos problemas:

- Detección: Necesitamos saber en qué parte de la imagen se encuadra el objeto de interés
- Clasificación: Necesitamos detectar que el objeto de interés es una persona.

Existen múltiples arquitecturas en el zoo de las redes neuronales que resuelven el mismo problema. Nuestros requisitos principales son dos:

- **Sencillez**, ya que se trata de una prueba de concepto sencilla
- **Bajo coste computacional**, ya que la red neuronal será ejecutada en una plataforma embebida, con una potencia limitada.

Las arquitecturas más conocidas ya han sido entrenadas sobre el conjunto de datos COCO (Common Objects in COntext), que incluye una categoría para *personas*, por lo que **no es necesario que reentrenemos la red neuronal**.

# YOLOv3

Esta es, con diferencia, la red neuronal que mejor ha funcionado. Sin embargo, se trata de la red más compleja.