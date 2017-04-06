==Módulo 9==
=== Modulo para la gestión de gamification, . Este módulo se relaciona con el entrenamiento y los retos y se configura a través del módulo de configuración ===

{|
!Caso de Uso
|FU_CU_08_1 (Mostrar Perfil)
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Conexión de Red.
# Instalar la aplicación.
# Iniciar Sesión 
|-
!Condición Final del Éxito
|El sistema desplegara una pantalla con la información básica del usuario, además de mostrar información sobre el nivel, |puntaje del usuario y estadísticas referentes a la gamificación de la aplicación.  
|-
!Condición Final de Fallo
|No se pudo cargar la información del perfil del usuario.
|-
!Actor Primario
|*Usuario.
|-
!Disparador
|El usuario selecciona la opción “Perfil” en el menú lateral.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
|#1.	El usuario selecciona la opción “Perfil” en el menú lateral.
|#2.	El sistema despliega la pantalla de “Perfil” del cliente.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
#2-A El usuario selecciona la opción “Ver Logros”.
#A1. El sistema despliega la pantalla “Ver Logros”
|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Alta
#Fecha: 

|}

{|
!Caso de Uso
|FU_CU_08_2 (Listar Logros)
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Conexión de Red.
# Instalar la aplicación.
# Iniciar Sesión
# Reto en curso 
|-
!Condición Final del Éxito
|El sistema despliega una lista con todos los logros que ha obtenido y los que están actualmente en proceso, con |información sobre el puntaje individual del logro y nivel asociado a cada uno. 
|-
!Condición Final de Fallo
|No se pudo realizar la carga de la información relacionada a los logros.
|-
!Actor Primario
|*Usuario.
|-
!Disparador
|Seleccionar la opción “Ver logros” en la página de “Perfil” del usuario
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#1.	El cliente selecciona la opción “Ver logros” en el página de “Perfil” del usuario.
#2.	El sistema despliega la lista de los logros asociada al usuario.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
#2-A El cliente no ha completado ningún logro y/o no posee ninguno en proceso.
#A1. El sistema despliega un mensaje indicando que el usuario no posee logros.
#2-B El cliente ordena los logros.
#B1. El sistema ordena los logros por fecha, nivel o puntaje.
#2-C El cliente selecciona un logro.
#C1. El sistema abre la pantalla “Detallar Logro”.
|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Media
#Fecha: 

|}

{|
!Caso de Uso
|FU_CU_08_3 (Detallar Logro)
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
#1.	El usuario tiene que haber iniciado sesión.
#2.	El usuario tiene que haber seleccionado un logro.  
|-
!Condición Final del Éxito
|El sistema despliega una pantalla con información detallada del logro, donde se encontrará información como fecha de |inicio y fin de logro, puntaje asociado al logro y nivel del mismo. También se mostrara una lista con los amigos que |también completaron el mismo logro y, si aplica, se mostrara los usuarios que compitieron en el logro.
|-
!Condición Final de Fallo
|No se pudo cargar la información del logro.
|-
!Actor Primario
|*Usuario.
|-
!Disparador
|El usuario selecciona un logro en la página de lista de logros.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#1.	El usuario selecciona un logro en la paina de lista de logros.
#2.	El sistema despliega información detallada del logro seleccionado.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
#2-A El usuario selecciona el perfil de otro usuario.
#A1. El sistema despliega la pantalla “Perfil” del usuario seleccionado.
|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Bajo
#Fecha: 

|}