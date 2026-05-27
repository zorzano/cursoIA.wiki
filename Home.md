En esta wiki nos comunicaremos dentro del curso.

[Capitulo 3, Generación de código](https://github.com/zorzano/cursoIA/wiki/Generacion-de-C%C3%B3digo)
conjunto_x=data[:, [1, 2, 3, 4, 5, 6, 8, 9, 10, 11, 12, 14]]

https://transformer-circuits.pub/2025/attribution-graphs/biology.html?slug=michael-jordan-ha#dives-tracing

https://api.dictionaryapi.dev/api/v2/entries/en/

Me han hecho la siguiente pregunta:
 {{ $('On form submission').item.json['Hazme una pregunta'] }}
---------
Tu me pediste que buscaramos en un diccionario esta palabra:
{{ $('Message a model').item.json.output[0].content[0].text }}
-------------
La definicion de esa palabra en ingles es:{{ $json.meanings[0].definitions[0].definition }}
------------
Generame una respuesta a la pregunta inicial

Ejercicio de clasificacion:

######### Prompt #############

Tengo la siguiente peticion de un usuario. Necesito extraer de ella nombre de persona que lo pide, DNI, telefono, y la propia peticion. Por favor, damelo en este formato:
- NOMBRE: xxxxx yyyyy
- TELEFONO: nnnnnnnnn
- DNI: mmmmmmmmmm
- PETICION: fhdhsfhighfegfh
cada item en una sola linea. No me des mas texto. Si alguno de los valores es erroneo o ausente dale el valor NULO. Esta es la peticion:

```python
########## Codigo python ###################
# Loop over input items and add a new field called 'my_new_field' to the JSON of each one
llmtext=_items[0]["json"]["output"][0]["content"][0]["text"]

campos = {}

for linea in llmtext.split("\n"):
    if ":" in linea:
        clave, valor = linea.split(":", 1)
        clave = clave.replace("-", "").strip()
        valor = valor.strip()
        campos[clave] = valor

nombre=campos["NOMBRE"]
telefono=campos["TELEFONO"]
dni=campos["DNI"]
peticion=campos["PETICION"]

for item in _items:
  item["json"]["nombre"] = nombre
  item["json"]["telefono"] = telefono
  item["json"]["dni"] = dni
  item["json"]["peticion"] = peticion
  
return _items
```