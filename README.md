# Nafta2Go

**¿Dónde te conviene cargar nafta si ya sabés adónde vas?** Nafta2Go compara estaciones de servicio de la Ciudad de Buenos Aires según tu recorrido, tu presupuesto y el combustible que te queda. Te muestra cuánto podrías cargar, cuántos minutos sumarías al viaje y con qué autonomía llegarías a destino.

[Ver la demostración en video (7 min)](https://youtu.be/Y3cV71ZnxuY) · [Abrir la aplicación](https://estanislaomolina.github.io/nafta2go/) · [Probar un recorrido sin credenciales](#probar-un-recorrido-sin-credenciales)

La aplicación publicada requiere un código de acceso y depende de la disponibilidad del servidor. El video y el ejemplo local se pueden consultar sin código.

## Cuándo vale la pena desviarse

Imaginá que salís con 10 litros en el tanque y tenés $12.000 para cargar nafta súper. Tu auto consume 10 L cada 100 km. En un [recorrido de ejemplo](docs/evidencia/poc-05-flujo-2026-10-26/historical-result.json), estas fueron dos de las diez opciones evaluadas.

| Estación | Precio por litro | Litros comprados | Tiempo extra | Litros al llegar |
|---|---:|---:|---:|---:|
| Av. Díaz Vélez 4368 | $2.155 | 5,57 | 7,50 min | 14,22 |
| Av. Córdoba 3710 | $2.189 | 5,48 | 1,05 min | 14,42 |

En Díaz Vélez comprabas un poco más por la misma plata. Pero el viaje hasta esa estación consumía la diferencia y algo más. **La parada en Córdoba te dejaba 0,20 litros más al llegar y te ahorraba unos seis minutos y medio.**

Los importes están en pesos argentinos. El ejemplo usa precios históricos del 24 de octubre de 2026 y rutas guardadas dos días después. Los precios pueden haber cambiado.

## Cómo elegir una parada

1. Ingresá el origen y el destino en CABA. Podés buscar una dirección, usar coordenadas o compartir tu ubicación para el punto de partida.
2. Indicá el combustible, el presupuesto, el consumo del vehículo, la capacidad del tanque, los litros disponibles y la reserva que querés conservar.
3. Compará las opciones según cuánto combustible te queda, cuánto te desviás o el equilibrio entre ambos criterios. Cada resultado incluye la fecha y la fuente del precio. También podés ver por qué se descartó una estación.
4. Abrí el recorrido elegido en Google Maps. Maps vuelve a calcular la ruta, así que los tiempos pueden variar.

## Probar un recorrido sin credenciales

Con Git y Python 3.12, ejecutá estos comandos en Linux o macOS. Después de descargar el repositorio y las dependencias, la consulta funciona sin conexión.

```bash
git clone https://github.com/estanislaomolina/nafta2go.git
cd nafta2go
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt

DATABASE_URL=sqlite:///./ejemplo.db python -m nafta2go.query \
  --origin=-34.6037,-58.3816 --destination=-34.5627,-58.4565 \
  --matrix-file docs/evidencia/poc-05-flujo-2026-10-26/matrix.json --json
```

Con una base nueva, buscá `historical_scenario` en la salida. En `alternatives` aparece la estación recomendada y en `evaluations` podés consultar los cálculos para cada parada. La [guía del ejemplo](docs/POC-05.md) explica cómo repetir la consulta con datos recientes.

## Ejecutar la web y la API

Desde la raíz del repositorio, con Docker Compose v2 y Python 3 instalado, generá un código privado para tu sesión local. Usá el valor que imprime el segundo comando en el campo **Acceso a la demo**.

```bash
export NAFTA2GO_API_TOKEN="$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')"
printf '%s\n' "$NAFTA2GO_API_TOKEN"
docker compose --profile mvp up --build api
```

Abrí la [aplicación local](http://127.0.0.1:8000/) o explorá la [API interactiva](http://127.0.0.1:8000/docs). Compose prepara la base SQLite en un volumen propio. Para calcular trayectos en vivo, configurá `ORS_API_KEY` antes de iniciar el servicio y seguí las guías de [rutas](docs/RUTAS.md) e [ingesta de precios](docs/INGESTA.md).

## Cómo se obtiene una recomendación

- **Precios.** El sistema descarga las publicaciones de la [Secretaría de Energía](https://datos.energia.gob.ar/dataset/precios-en-surtidor), verifica fechas y coordenadas y filtra las estaciones por combustible, franja horaria y cercanía al recorrido.
- **Recorrido.** OpenRouteService estima las distancias y los tiempos. El [motor de cálculo](docs/MOTOR.md) comprueba si podés llegar a cada estación, cuánto entra en el tanque y cuánto queda después de completar el viaje.
- **Resultados.** La web y la línea de comandos comparten las mismas reglas. La API usa FastAPI, los datos se guardan en SQLite y las rutas se almacenan temporalmente en memoria.

### Alcance y límites

La cobertura se concentra en CABA. Cada precio corresponde a una publicación y puede diferir del que encuentres en el surtidor. Si faltan datos recientes, la aplicación identifica el escenario histórico o avisa que no hay cobertura suficiente.

Las pruebas usan rutas simuladas o guardadas. El diagnóstico estadístico compara publicaciones con referencias históricas. Los modelos de aprendizaje automático se evalúan por separado y no intervienen en la elección de estaciones. La demo usa códigos de acceso y carece de cuentas personales.

## Para explorar el proyecto

- [Aplicación web y privacidad](docs/WEB.md) · [API y autenticación](docs/API.md) · [Navegación en Google Maps](docs/MAPS.md)
- [Normalización de precios](docs/NORMALIZACION.md) · [Cobertura](docs/COBERTURA.md) · [Análisis de precios](docs/ML.md)
- [Arquitectura](docs/SRD.md) · [Decisiones técnicas](adr/README.md) · [Despliegue](docs/HOSTING.md)
- [Pruebas de integración](docs/INTEGRACION.md) · [Validación y resultados](docs/VALIDACION.md) · [Integración continua](https://github.com/estanislaomolina/nafta2go/actions)

Para ejecutar las pruebas, activá el entorno virtual del ejemplo y corré `python -m pip install -r requirements-dev.txt` seguido de `python -m pytest`.

## Equipo

Estanislao Molina Abeniacar, Felipe Sidiropulos y Santiago Bunge.
