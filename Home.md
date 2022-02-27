**Autor**: Juan Pablo Madrazo Vazquez



CryptoSimulator es un simulador basado en agentes inspirado en el trading de criptomonedas, pero puede ser extendido al trading en general. Su objetivo es simular estrategias automatizadas de inversión sobre el mercado en aras de evaluarlas y encontrar la más factible para su implementación en algún robot u agente autónomo.

Para lograr esto se diseñó un lenguaje especifico de dominio (DSL) llamado CryptoLang con el cual se pueden definir los agentes principales de un mercado,  traders y valores (criptomonedas) así como sus estrategias.

### Requisitos

- Python 3.10+ 
  * Paquete de python Seaborn => Matplotlib->Numpy  (Para visualización del precio de las monedas entre otros)
  

- **Opcionales:**
  * Graphviz (binarios) y Paquete de python. https://graphviz.org/download/ (Para visualización de autómatas y arboles de parsing)




Para instalar las dependencias opcionales de python las cuales (sin las cuales no se impide que el programa se ejecute) puede ejecutar el comando

```
python -m pip install -r requeriments.txt
```


### Como Ejecutar Programa

Agragar a PYTHONPATH de la consola actual, la carpeta que contiene todos los modulos implementados con el comando:


En Linux

```
export PYTHONPATH="${PYTHONPATH}:${pwd}"
```

En Windows

```
$env:PYTHONPATH="${PYTHONPATH};${pwd}"
```

Correr la simulación con el archivo de Simulación especificado, ejemplo:

```
python ./CryptoSimulator/Simulation.py ./CryptoSimulator/SimulationCode.sim
```

