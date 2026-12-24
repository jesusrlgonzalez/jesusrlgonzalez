# Jesús R. L. González

**Ciencia de datos para calidad y manufactura.** Ingeniero industrial (Licenciatura en Ingeniería Industrial y Administración, UTEL), con formación dual alemana (IHK Duisburg, en planta con ISO 9001) y curso y examen de Auditor Líder ISO 9001:2015 aprobados (curso certificado por CQI-IRCA, LRQA México 2026). Traduzco scrap, alertas de falla y defectos a decisiones con costo, y digo cuándo los datos **no** alcanzan para desplegar un modelo.

📍 Tlaxcala–Puebla, México · 🗣️ Español nativo · Alemán profesional · Inglés A2 en formación
🔗 [LinkedIn](https://www.linkedin.com/in/jesus-r-l-gonzalez) · [Portafolio con demos](https://huggingface.co/spaces/JesusRLGonzalez/jesus-rl-gonzalez)

## Casos públicos

Cada caso declara si sus datos son reales, simulados o sintéticos. Los resultados con datos simulados o sintéticos demuestran el método, no impacto en un cliente.

| Decisión | Datos | Resultado | Validación | Demo | Código |
|---|---|---|---|---|---|
| **Triage.** ¿Qué alertas de la flota merecen ir a taller? | Reales · Scania APS (reto IDA 2016) | De 187,500 a 11,540 **unidades de costo del reto** (−94 %), 359 de 375 fallas detectadas. No es un ahorro medido en una empresa | Conjunto de prueba oficial, evaluado una sola vez | [Demo](https://jesusrlgonzalez.github.io/triage-fleet-failures/) | [Repo](https://github.com/jesusrlgonzalez/triage-fleet-failures) |
| **Veto.** ¿Vale la pena desplegar un modelo de calidad? | Reales · UCI SECOM, 1,567 lotes | Ahorro no distinguible de cero (IC 95 % incluye el cero) → **todavía no**: no desplegar hoy y juntar más datos | Temporal: últimos 313 lotes, evaluados una vez | [Demo](https://jesusrlgonzalez.github.io/veto-quality-model/) | [Repo](https://github.com/jesusrlgonzalez/veto-quality-model) |
| **Pareto.** ¿Adónde se va el costo de la no calidad? | Sintéticos · planta de autopartes | Palancas **estimadas** en 1.23 M MXN al año (14.5 % del COPQ) | Temporal: entrena ene–sep, evalúa oct–dic | [Demo](https://jesusrlgonzalez.github.io/pareto-scrap-cost/) | [Repo](https://github.com/jesusrlgonzalez/pareto-scrap-cost) |
| **Tempo.** ¿Qué equipos intervengo esta semana? | Simulados · NASA C-MAPSS FD001 | −40 % de costo frente al reemplazo por edad, en backtest y con inspección gratuita. La ventaja termina si cada inspección cuesta más de 1.9 % de un preventivo | Validación cruzada agrupada por motor y conjunto de prueba oficial | [Demo](https://jesusrlgonzalez.github.io/tempo-maintenance/) | [Repo](https://github.com/jesusrlgonzalez/tempo-maintenance) |
| **Focus.** ¿Qué defectos de placa debe revisar una persona? | Reales · 1,941 placas de acero (UCI) | Revisar primero el 53 % más dudoso encuentra 9 de cada 10 errores del sistema. Macro-F1 0.815 en holdout | Estratificada: holdout de 389 placas, evaluado una vez (los datos no tienen fechas) | [Demo](https://jesusrlgonzalez.github.io/focus-steel-inspection/) | [Repo](https://github.com/jesusrlgonzalez/focus-steel-inspection) |
| **Balance.** ¿Cuánto dejar en cada tienda de la ruta? | Sintéticos · tiendas de abarrotes | −46 % de costo de reponer mal frente a la regla actual, en simulación (IC 95 % de 32 % a 58 %) | Temporal: entrena ene 2024–jun 2025, evalúa jul–dic 2025 | [Demo](https://jesusrlgonzalez.github.io/balance-route-orders/) | [Repo](https://github.com/jesusrlgonzalez/balance-route-orders) |

**Límites de despliegue.** Ningún modelo opera hoy en una planta. Las demos corren con datos públicos o de ejemplo, y las que aceptan tu archivo lo procesan en tu navegador. Los costos son supuestos declarados en cada repositorio. Pasar a producción requeriría datos propios del proceso, un piloto en paralelo y monitoreo.

## Cómo trabajo

Línea base primero · validación sin fuga de información (temporal cuando los datos tienen fechas; estratificada o agrupada cuando no las tienen) · umbral elegido por costo del error · intervalos de confianza en cada cifra que importa · límites declarados en cada README.

**Herramientas:** Python (pandas, scikit-learn, statsmodels) · SQL (PostgreSQL, DuckDB) · Power BI (DAX) · Streamlit · FastAPI · Docker · GitHub Actions · control estadístico de procesos · análisis de supervivencia.

## Conectemos

Me interesa conversar con ingenieros de procesos, calidad, mantenimiento y operaciones, y con equipos de datos en manufactura. Escríbeme por [LinkedIn](https://www.linkedin.com/in/jesus-r-l-gonzalez).
