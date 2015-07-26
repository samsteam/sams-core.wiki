# Fifo

* Adaptar json acorde a mi ??
* Inicializar variables:
	* lista de instantes
	* lista de control con la ordenación correspondiente
* Para cada requerimiento:
	* La página está en memoria?
		* no:
			* indico fallo de página
			* Hay lugar en la porción correspondiente de memoria?
				* si:
					* lo asigno al marco
				* no: 
					* elijo una página víctima.
					* realizo otras actividades, si corresponden
					(descarga asincrónica; doble referencia; etc)
	* Actualizo la lista de control
	(en caso de que la página esté en memoria, esto se actualiza en los algoritmos de segunda chance, y capaz en otros)
		* elimino aquella página que fue elegida como víctima
		* agrego la página "nueva"
	* Agrego el instante con su "imagen" de la memoria:
		* requerimiento que se atendió
		* marcos con sus páginas
		* hubo page fault