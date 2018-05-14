# Resultados 
* Para la ejecución de pruebas se requirió:
   * Crear escenarios de pruebas auto-documentados usando Gherkin y Calabash 
   * Herramienta encargada de ejecutar los escenarios previamente mencionados. Esta herramienta es un script python el cual hace invocación por consola de los scenarios para cada uno de los APK entregados. 

* Se invirtió 8 horas creando pruebas E2E sobre el APK original, en las cuales se logró generar 6 escenarios para la ejecución, dichos escenarios son: 
   * Adición de un carro al inicio de la aplicación
   * Adición de un carro adicional
   * Configuración de un tipo de combustible
   * Adición de consumo de gasolina de uno de los vehículos configurados
   * Adición de gastos adicionales sobre uno de los vehículos configurados
   * Adición de ingresos sobre uno de los vehículos configurados

* Inicialmente se crearon 14 escenarios de pruebas (los 6 escenarios anteriores con diferentes datos) pero la ejecución de todos requería 9 minutos por ese motivo se eliminaron 8 escenarios. La ejecución actual de los escenarios de prueba toma de 3 a 4 minutos

# Mutantes eliminados ejecutando los escenarios 
### Mutante 123

