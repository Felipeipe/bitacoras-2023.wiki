###### hola
Lo que se comenzó realizando en la capacitación fue la programación de un sistema de freno de emergencia que detecta un pato, mide la distancia que hay entre la camara y el pato y, cuando entre el pato y el duckiebot hay una distancia fija "d", el duckiebot frena y solamente permite girar y retroceder. Este desafio fue enfrentado programando el freno de emergencia en el mismo documento del joy challenge, pero eso trae complicaciones con el tema del callback, ya que se deben suscribir a 2 topicos al mismo tiempo dentro del mismo callback (el control remoto y la distancia del pato). Por esta razón nos quedamos atascados, pero es algo que se podrá solucionar directamente.

El aprendizaje es que pude entender mucho más el tema de los nodos, topicos, publishers y subs, cosa que todavía tenía muy fresca


