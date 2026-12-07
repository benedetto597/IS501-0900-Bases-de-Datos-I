# Generación de `data.sql`

`data.sql` contiene sentencias SQL de inserción masiva (`USE Example; INSERT INTO Measure(deviceId, temperature, date) VALUES ...`) con mediciones sintéticas por minuto durante 2 años (`2*365*24*60` = 1,051,200 registros): `deviceId` (1 a 3), `temperature` (36 a 39 °C) y `date` (fecha/hora incremental cada minuto).
Este archivo no se versiona en Git porque pesa ~51 MB (supera la recomendación de 50 MB de GitHub).
Dado que `dataGenerator.py` tiene un error de paréntesis en la línea 31 (`TypeError`) y su versión de inserción masiva está comentada al final del archivo, regenera `data.sql` ejecutando desde esta carpeta (`Ejemplos/II Unidad/014/`):

```bash
python -c "import random; from datetime import datetime, timedelta; n=2*365*24*60; t=datetime.now(); q=chr(39); f=open('data.sql','w'); f.write('USE Example;\nINSERT INTO Measure(deviceId, temperature, date) VALUES\n'); f.writelines(f'({random.randint(1,3)}, {random.uniform(36,39):.2f}, {q}{t+timedelta(minutes=i)}{q}),\n' for i in range(n-1)); f.write(f'({random.randint(1,3)}, {random.uniform(36,39):.2f}, {q}{t+timedelta(minutes=n-1)}{q});\n'); f.close()"
```
