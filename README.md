	0.	PRE-REQUISITOS

	•	Acceso activo a Splunk Observability Cloud (Trial o productivo).
	•	Ingest Token válido.
	•	Conocer el Realm de la organización (ejemplo: us1, eu0, etc.).
	•	Conectividad a internet desde el equipo origen.
	•	Tener curl disponible (en Windows puede usarse PowerShell o Git Bash).

Formato del endpoint:
https://ingest..signalfx.com

Ejemplo:
https://ingest.us1.signalfx.com

En este caso el realm es: us1

⸻

	1.	PROBAR CONECTIVIDAD ENVIANDO UNA METRICA (CURL)

Abrir terminal o PowerShell en el equipo origen.

MACOS / LINUX:

curl -X POST https://ingest.us1.signalfx.com/v2/datapoint 
-H “Content-Type: application/json” 
-H “X-SF-TOKEN: TU_INGEST_TOKEN” 
-d ‘{
“gauge”: [
{
“metric”: “demo.connectivity.heartbeat”,
“value”: 1,
“dimensions”: {
“host”: “test-host”
}
}
]
}’

WINDOWS (POWERSHELL):

curl -Method Post “https://ingest.us1.signalfx.com/v2/datapoint” -Headers @{ "Content-Type" = "application/json" "X-SF-TOKEN" = "TU_INGEST_TOKEN" }
-Body ‘{“gauge”:[{“metric”:“demo.connectivity.heartbeat”,“value”:1,“dimensions”:{“host”:“test-host”}}]}’

Reemplazar:
	•	us1 por tu realm
	•	TU_INGEST_TOKEN por tu token real
	•	test-host por el nombre que quieras identificar

Resultado esperado:
La respuesta debe ser: OK

Si recibes OK, validaste:
	•	Token correcto
	•	Realm correcto
	•	Endpoint funcional
	•	Conectividad saliente hacia Observability Cloud

⸻

	2.	VALIDAR LA METRICA EN SPLUNK OBSERVABILITY CLOUD

	1.	Ingresar a Splunk Observability Cloud.
	2.	Ir a Metrics.
	3.	Abrir Metric Finder.
	4.	Buscar:
demo.connectivity.heartbeat

Seleccionar la métrica y hacer clic en View in chart.

Resultado esperado:
Se visualiza un datapoint en la gráfica.

⸻

	3.	SIMULAR HEARTBEAT (ENVIO CADA 30 SEGUNDOS)

MACOS / LINUX:

while true; do
curl -X POST https://ingest.us1.signalfx.com/v2/datapoint 
-H “Content-Type: application/json” 
-H “X-SF-TOKEN: TU_INGEST_TOKEN” 
-d ‘{
“gauge”: [
{
“metric”: “demo.connectivity.heartbeat”,
“value”: 1,
“dimensions”: {
“host”: “test-host”
}
}
]
}’
sleep 30
done

WINDOWS (POWERSHELL):

while ($true) {
curl -Method Post “https://ingest.us1.signalfx.com/v2/datapoint” -Headers @{ "Content-Type" = "application/json" "X-SF-TOKEN" = "TU_INGEST_TOKEN" }
-Body ‘{“gauge”:[{“metric”:“demo.connectivity.heartbeat”,“value”:1,“dimensions”:{“host”:“test-host”}}]}’
Start-Sleep -Seconds 30
}

Para detener el envio:
Ctrl + C

Resultado esperado:
La grafica empieza a mostrar puntos cada 30 segundos.

⸻

	4.	CREAR DETECTOR TIPO HEARTBEAT

	1.	Con la grafica abierta, hacer clic en Link detector.
	2.	Asignar nombre, por ejemplo:
Connectivity Heartbeat Detector

Alert Signal:
Seleccionar demo.connectivity.heartbeat

Alert Condition:
Elegir Heartbeat Check

Configurar:
Hasn’t reported for: 1m (para pruebas rapidas)

En produccion puede usarse 5m o 15m.

Alert Settings:
	•	Severity: Critical
	•	Group By: None
	•	Auto-clear: Activado (recomendado)

⸻

	5.	CONFIGURAR MENSAJE DE ALERTA

Subject ejemplo:
Heartbeat Lost - Connectivity Issue

Body ejemplo:
The monitored host has stopped reporting the demo.connectivity.heartbeat metric.
Verify connectivity and metric ingestion status.

⸻

	6.	CONFIGURAR RECIPIENTS

Agregar correo electronico como receptor.
Guardar detector.

⸻

	7.	VALIDACION FINAL

	1.	Dejar el loop activo -> no debe alertar.
	2.	Detener el loop (Ctrl + C).
	3.	Esperar el tiempo configurado (ej. 1 minuto).
	4.	Debe generarse alerta critica.
	5.	Reanudar el loop.
	6.	La alerta debe limpiarse automaticamente.

⸻

CHECKLIST FINAL
	•	Respuesta OK al enviar metrica
	•	Metrica visible en Metric Finder
	•	Grafica muestra datapoints periodicos
	•	Detector creado y activo
	•	Al detener envio -> alerta critica
	•	Al reanudar -> auto-clear
	•	Email recibido
