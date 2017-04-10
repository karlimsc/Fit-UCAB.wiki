==Módulo 6==
=== Módulo de gestión de retos, Los retos pueden ser compartidos con amigos===

{|
!Caso de Uso
|FU_CU_08_1 (Creación de reto)
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Conexión de Red.
# Instalar la aplicación.
# Iniciar Sesión 
|-
!Condición Final del Éxito
|Usuario se registra un reto personalizado exitosa mente.
|-
!Condición Final de Fallo
|El usuario no logra realizar el registro de un reto personalizado.
|-
!Actor Primario
|*Usuario.
|-
!Disparador
|El usuario selecciona la opción “Agregar”.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El Usuario ingresa a la aplicación”.
#El sistema despliega la página principal.
#El Usuario inicia sesión.
#El sistema despliega el perfil del usuario.
#El usuario selecciona la opción de “Mis retos”.
#El sistema despliega la ventana de "Mis retos".
#El usuario selecciona el botón "Agregar".
#El usuario elije la actividad involucrada y reglas del reto personalizado.
#El usuario elije si quiere un reto individual o compartido por un grupo de amigos.
#El sistema muestra un mensaje de registro de reto personalizado completado.
#El usuario finaliza el registro de reto personalizado.
#Fin del caso de uso.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
# El usuario selecciona la opción regresar.
|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Alta
#Fecha: 

|}

{|
!Caso de Uso
|FU_CU_08_2 (Eliminar Reto)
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
|Usuario elimina un reto en curso exitosamente.
|-
!Condición Final de Fallo
|El usuario no logra realizar la eliminación del reto.
|-
!Actor Primario
|*Usuario.
|-
!Disparador
|El usuario selecciona la opción “Eliminar”.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El Usuario ingresa a la aplicación”.
#El sistema despliega la página principal.
#El Usuario inicia sesión.
#El sistema despliega el perfil del usuario.
#El usuario selecciona la opción de “Mis retos”.
#El sistema despliega la ventana de "Mis retos".
#El usuario selecciona un reto en curso.
#El sistema despliega la información del reto seleccionado.
#El usuario selecciona la opción de "Eliminar".
#El sistema muestra un mensaje de eliminación de reto realizado exitosa mente.
#El usuario finaliza la eliminación de un reto.
#Fin del caso de uso.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
# El usuario selecciona la opción regresar.
|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Media
#Fecha: 

|}

{|
!Caso de Uso
|FU_CU_08_3 (Opción de filtrar retos)
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Conexión de Red.
# Instalar la aplicación.
# Iniciar Sesión
|-
!Condición Final del Éxito
|El sistema muestra los resultados esperados por el usuario.
|-
!Condición Final de Fallo
|El sistema no logra mostrar los resultados esperados por el usuario.
|-
!Actor Primario
|*Usuario.
|-
!Disparador
|El usuario selecciona una opción de la lista "Filtrar".
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El Usuario ingresa a la aplicación”.
#El sistema despliega la página principal.
#El Usuario inicia sesión.
#El sistema despliega el perfil del usuario.
#El usuario selecciona la opción de “Mis retos”.
#El sistema despliega la ventana de "Mis retos".
#El usuario selecciona la lista "Filtrar Retos por:".
#El sistema despliega la lista "Filtrar Retos por:".
#El usuario selecciona la opción de filtro que desee.
#El sistema muestra la lista de retos actualizada según la elección del usuario .
#Fin del caso de uso.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
# El usuario selecciona la opción regresar.
|-
!colspan="2"|Planificación
|-
|colspan="2"|
#Prioridad: Bajo
#Fecha: 

|}