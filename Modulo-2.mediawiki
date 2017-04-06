==Módulo 2==
=== Módulo para la gestión de perfil del usuario y página inicial (home)===

{|
!Caso de Uso
|FU_CU_02_1 Modificar perfil de usuario.
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Conexion de red.
# Instalar la aplicación.
# Iniciar sesion
# Consultar perfil de usuario
|-
!Condición Final del Éxito
|El usuario modifica su perfil con exito.
|-
!Condición Final de Fallo
|El usuario no logro modificar su perfil de usuario.
|-
!Actor Primario
|*Usuario.
|-
!Disparador
|El usuario selecciona la opción “Editar” del perfil de usuario.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El usuario ingresa a la aplicación.
#El sistema despliega el home.
#El usuario selecciona el logo para la consulta del perfil de usuario.
#El sistema despliega el perfil de usuario.
#El usuario selecciona el logo para editar el perfil.
#El sistema despliega las ventana para editar el perfil.
#El usuario modifica su perfil.
#El usuario marca guardar cuando termine de modificar su perfil.
#El sistema muestra un mensaje de que se edito su perfil correctamente.
#El sistema regreso a la consulta del usuario.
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
|FU_CU_02_2 Consultar perfil de usuario.
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Conexion de red.
# Instalar la aplicación.
# Iniciar sesion
|-
!Condición Final del Éxito
|El usuario consulta su perfil con exito.
|-
!Condición Final de Fallo
|El usuario no logro consultar su perfil de usuario.
|-
!Actor Primario
|*Usuario.
|-
!Disparador
|El usuario selecciona el logo del perfil de usuario.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El usuario ingresa a la aplicación.
#El sistema despliega el home.
#El usuario selecciona el logo para la consulta del perfil de usuario.
#El sistema despliega el perfil de usuario.
#El usuario consulto su perfil correctamente.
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
|FU_CU_02_3 Inhabilitar perfil de usuario.
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Conexion de red.
# Instalar la aplicación.
# Iniciar sesion
# Consultar perfil de usuario
|-
!Condición Final del Éxito
|El usuario inhabilita su perfil con exito.
|-
!Condición Final de Fallo
|El usuario no logro inhabilitar su perfil de usuario.
|-
!Actor Primario
|*Usuario.
|-
!Disparador
|El usuario selecciona la opción “Inhabilitar” del perfil de usuario.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El usuario ingresa a la aplicación.
#El sistema despliega el home.
#El usuario selecciona el logo para la consulta del perfil de usuario.
#El sistema despliega el perfil de usuario.
#El usuario selecciona el boton para inhabilitar el perfil.
#El sistema inhabilita el perfil del usuario.
#El sistema regreso al home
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
|FU_CU_02_4 Habilitar perfil de usuario.
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Conexion de red.
# Instalar la aplicación.
# Iniciar sesion
# Inhabilitar perfil de usuario
|-
!Condición Final del Éxito
|El usuario habilita su perfil con exito.
|-
!Condición Final de Fallo
|El usuario no logro habilitar su perfil de usuario.
|-
!Actor Primario
|*Usuario.
|-
!Disparador
|El usuario selecciona la opción “Habilitar” del perfil de usuario.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El usuario ingresa a la aplicación.
#El sistema despliega el home.
#El usuario selecciona el logo para la consulta del perfil de usuario.
#El sistema despliega el perfil de usuario con la opcion de habilitarlo.
#El usuario selecciona el boton para habilitar el perfil.
#El sistema habilita el perfil del usuario.
#El sistema regreso a la consulta del perfil de usuario.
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
|FU_CU_02_5 Desplegar pagina de inicio (home).
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Conexion de red.
# Instalar la aplicación.
# Iniciar sesion
|-
!Condición Final del Éxito
|El usuario ingresa al home.
|-
!Condición Final de Fallo
|El usuario no logro ingresar al home.
|-
!Actor Primario
|*Usuario.
|-
!Disparador
|El usuario inicio sesion exitosamente.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El usuario ingresa a la aplicación.
#El sistema despliega el home.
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