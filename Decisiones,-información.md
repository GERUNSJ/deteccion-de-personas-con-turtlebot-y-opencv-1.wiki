## Alcance ##
~~* Personas completas (de pies a cabeza), y sin obstrucciones.~~

Siguiendo la recomendación del profesor, marcamos todas las personas que fueran al menos 50% visibles. Por tanto, incluímos muchas personas incompletas para las cuales los detectores no están entrenados.

## Formatos ##
### Información y resultados ###
Las características de cada imagen, con las coordenadas de cada persona contenida total o parcialmente, se almacenarán en archivos CSV, uno por cada set de imagenes. Completa se refiere a si la persona marcada está contenida en su totalidad, de pies a cabeza, o no. 
>`Set;Imagen;Profundidad;Completa;Tiempo;Arriba_izq_X;Arriba_izq_Y;Arriba_der_X;Arriba_der_Y;Abajo_izq_X;Abajo_izq_Y;Abajo_der_X;Abajo_der_Y;`
>1;02;8;Sí;280;10;10;10;30;100;10;100;30


## Comparación ##
Para que el cuadro *real* que contiene a una persona y el cuadro *estimado* sean considerados iguales:

1. La distancia euclídea entre centros debe ser menor a una proporción P_RADIO del ancho del cuadro. Consideramos que el ancho es por sí mismo una medida representativa suficiente de la medición, sin necesidad de incluir la altura. La altura es tenida en cuenta en el punto 3. 
2. La diferencia de anchos **relativa** al ancho real debe ser menor a P_ANCHO.
3. La diferencia de alturas **relativa** a la altura real debe ser menor a P_ALTO.

Son redudantes en el caso de los detectores que comparan con siluetas modelo o entrenados con imagenes de tamaño fijo, ya que siempre el aspect ratio será igual. Sin embargo, nuestro detector puede ser diferente.

```cpp
// Importante el orden de los operadores..
bool operator==(const struct_resultados& real, const struct_resultados& est)
{
	float distancia = sqrt( powf((real.centro_x-est.centro_x),2) + powf((real.centro_y-est.centro_y),2) );
	if( distancia < P_RADIO*real.ancho )
		if( abs(est.ancho - real.ancho)/real.ancho  <  P_ANCHO )	// est.ancho < P_ANCHO*real.ancho
			if( abs(est.alto - real.alto)/real.alto  <  P_ALTO )
				return true;
	return false;
}
```

## Evaluación ##
Usamos el [valor F](https://es.wikipedia.org/wiki/Valor-F), con F = 0.5 para priorizar la precisión sobre la recuperación.

$$F\_{0.5}=(1+0.5^{2})\*\\frac{precisi\\acute{o}n\*recuperaci\\acute{o}n}{0.5^{2}\*precisi\\acute{o}n+recuperaci\\acute{o}n}$$

 

