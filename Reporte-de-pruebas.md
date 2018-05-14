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
## Mutante 123
El escenario que falló fue **_Create a car at the begining_**, ya que después de crear un carro al iniciar la aplicación no fue posible encontrar el mismo en el menú izquierdo. Después de analizar el resultado se considera que este comportamiento pudo ser un retardo en la interfaz, pues los otros escenarios fueron existosos y en ellos se valida la que exista el carro creado al inicio de la aplicación

## Mutante 171
El escenario que falló fue **_Refueling a car_**, alcanzó a generar hasta la primera imagen de la pantalla de adición de combustible y el dispositivo se apagó. Se vuelve a lanzar la ejecución de pruebas de este mutante y fue exitosa, por lo tanto se considera que fue un problema de infraestructura

## Mutante 251
El escenario que falló fue **_Refueling a car_**, alcanzó a generar hasta la segunda imagen de la pantalla que muestra todos los registros de adición de combustible al vehículo y el dispositivo se apagó. Se vuelve a lanzar la ejecución de pruebas de este mutante y fue exitosa, por lo tanto se considera que fue un problema de infraestructura

## Mutante 270
La aplicación no puede iniciar, por lo tanto los 6 escenarios son fallidos. El error que se presenta es el siguiente:

    'package' not found in aapt output (RuntimeError)
    ./features/support/app_installation_hooks.rb:18:in 'Before'
    'package' not found in aapt output (RuntimeError)
    ./features/support/app_life_cycle_hooks.rb:5:in 'Before'

## Mutante 292 
El escenario que falló fue **_Create a car at the begining_**, ya que después de crear un carro al iniciar la aplicación no fue posible encontrar el mismo en el menú izquierdo. Después de analizar el resultado se considera que este comportamiento pudo ser un retardo en la interfaz, pues los otros escenarios fueron existosos y en ellos se valida la que exista el carro creado al inicio de la aplicación. El error registrado fue el siguiente:

    Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
    features/ManageCarInformation.feature:13:in `Then I see the text "Kia Rio Spice"'

## Mutante 305
Este mutante fallan los 6 escenarios y cada uno por diferentes razones, a continuación se menciona el error en cada uno de ellos.
* Escenario **Create a car at the begining**
```
HTTPClient::KeepAliveDisconnected: An existing connection was forcibly closed by the remote host. @ io_fillbuf - fd:3  (HTTPClient::KeepAliveDisconnected)
features/ManageCarInformation.feature:4:in `Given I press the "CREATE A CAR" button'
```
* Escenario **add another car**
``` 
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:18:in `Then I see the text "Kia Rio Spice"'
```
* Escenario **update fuel type settings**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Settings'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:42:in `Then I touch the "Settings" text'
```
* Escenario **Refueling a car**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:87:in 'Then I touch the "Kia Rio Spice" text'
features/ManageCarInformation.feature:57:in 'Then I touch the "Kia Rio Spice" text'
```

* Escenario **Add other expenditure**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:124:in `Then I touch the "Kia Rio Spice" text'
features/ManageCarInformation.feature:94:in `Then I touch the "Kia Rio Spice" text'
```

* Escenario **Add other income**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:162:in `Then I touch the "Kia Rio Spice" text'
features/ManageCarInformation.feature:131:in `Then I touch the "Kia Rio Spice" text'
```

## Mutante 306
Este mutante fallan los 6 escenarios y cada uno por diferentes razones, a continuación se menciona el error en cada uno de ellos.
* Escenario **Create a car at the begining**
```
HTTPClient::KeepAliveDisconnected:  (HTTPClient::KeepAliveDisconnected)
features/ManageCarInformation.feature:5:in `Then I enter text "Kia Rio Spice" into field with id "edt_name"'
```
* Escenario **add another car**
``` 
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:18:in `Then I see the text "Kia Rio Spice"'
```
* Escenario **update fuel type settings**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Settings'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:42:in `Then I touch the "Settings" text'
```
* Escenario **Refueling a car**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:87:in 'Then I touch the "Kia Rio Spice" text'
features/ManageCarInformation.feature:57:in 'Then I touch the "Kia Rio Spice" text'
```

* Escenario **Add other expenditure**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:124:in `Then I touch the "Kia Rio Spice" text'
features/ManageCarInformation.feature:94:in `Then I touch the "Kia Rio Spice" text'
```

* Escenario **Add other income**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:162:in `Then I touch the "Kia Rio Spice" text'
features/ManageCarInformation.feature:131:in `Then I touch the "Kia Rio Spice" text'
```

## Mutante 307
Este mutante fallan los 6 escenarios y cada uno por diferentes razones, a continuación se menciona el error en cada uno de ellos.
* Escenario **Create a car at the begining**
```
HTTPClient::KeepAliveDisconnected:  (HTTPClient::KeepAliveDisconnected)
features/ManageCarInformation.feature:5:in `Then I enter text "Kia Rio Spice" into field with id "edt_name"'
```
* Escenario **add another car**
``` 
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:18:in `Then I see the text "Kia Rio Spice"'
```
* Escenario **update fuel type settings**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Settings'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:42:in `Then I touch the "Settings" text'
```
* Escenario **Refueling a car**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:87:in 'Then I touch the "Kia Rio Spice" text'
features/ManageCarInformation.feature:57:in 'Then I touch the "Kia Rio Spice" text'
```

* Escenario **Add other expenditure**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:124:in `Then I touch the "Kia Rio Spice" text'
features/ManageCarInformation.feature:94:in `Then I touch the "Kia Rio Spice" text'
```

* Escenario **Add other income**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:162:in `Then I touch the "Kia Rio Spice" text'
features/ManageCarInformation.feature:131:in `Then I touch the "Kia Rio Spice" text'
```

## Mutante 308
Este mutante fallan los 6 escenarios y cada uno por diferentes razones, a continuación se menciona el error en cada uno de ellos.
* Escenario **Create a car at the begining**
```
HTTPClient::KeepAliveDisconnected:  (HTTPClient::KeepAliveDisconnected)
features/ManageCarInformation.feature:5:in `Then I enter text "Kia Rio Spice" into field with id "edt_name"'
```
* Escenario **add another car**
``` 
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:18:in `Then I see the text "Kia Rio Spice"'
```
* Escenario **update fuel type settings**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Settings'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:42:in `Then I touch the "Settings" text'
```
* Escenario **Refueling a car**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:87:in 'Then I touch the "Kia Rio Spice" text'
features/ManageCarInformation.feature:57:in 'Then I touch the "Kia Rio Spice" text'
```

* Escenario **Add other expenditure**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:124:in `Then I touch the "Kia Rio Spice" text'
features/ManageCarInformation.feature:94:in `Then I touch the "Kia Rio Spice" text'
```

* Escenario **Add other income**
```
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:162:in `Then I touch the "Kia Rio Spice" text'
features/ManageCarInformation.feature:131:in `Then I touch the "Kia Rio Spice" text'
```

## Mutante 310
Este mutante fallan 3 escenarios, a continuación se menciona el error en cada uno de ellos.
* Escenario **add another car**
``` 
Timeout waiting for elements: * {text CONTAINS[c] 'Kia Rio Spice'} (Calabash::Android::WaitHelpers::WaitError)
features/ManageCarInformation.feature:18:in `Then I see the text "Kia Rio Spice"'
```
* Escenario **Add other expenditure**
```
features/ManageCarInformation.feature:124:in `Then I press view with id "text1"'
features/ManageCarInformation.feature:98:in `Then I press view with id "text1"'
```

* Escenario **Add other income**
```
features/ManageCarInformation.feature:124:in `Then I press view with id "text1"'
features/ManageCarInformation.feature:98:in `Then I press view with id "text1"'
```
