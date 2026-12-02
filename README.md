### fase4
fase 4 programacion trabajo en grupo
1. clase "sofware FJ"
  **atributos**
    "servicio" : nombre del servicio
    "articulos" : funciones a prestar 
  **métodos**
    __init__ : costructor de clase
    añadir_Articulo
    liminar_articulo
    buscar_ articulo
    mostrar_info 

### 2. clase "articulo"
   **atributos**
   "nombre" : nombre del articulo
   "tipo" : tipos de servicios interesado simple o personalizado
   "precio" : precio por hora
   "disponible" : estado de disponibilidad del servicio 
   **métodos**
   __init__ : constructor de clase
   actualizar_disponibilidad
   mostrar_info

### 3. clase "reserva"
   **atributos**
   "id_reserva" : identificador unico de reserva
   "articulo"  :  servicio adquirido
   "cliente"  :  cliente que realiza la reserva
   "hora_inicio"
   "hora_terminacion"
   "estado"
   **métodos**
   "__init__" : costructor de la clase
   "modificar_reserva"
   "cancelar_reserva"

   
### 4. clase "cliente" 
     **atributos**
   "id_cliente"
   "nombre"
   "email"
   "reservas"
    **métodos**
   "__init__" : costructor de la clase
   "realizar_reserva"
   "cancelar_reserva"

### 5 clase "sistema de reserva" 
    **atributos**
    "servivios" : lista de servicios en el sistema
    "clientes"  : lista de clientes registrados 
    **métodos**
    "__init__" : costructor de la clase
    "registrar_servicio" : añade un nuevo servicio al sistema
    "eliminar_servicio" 
    "registrar_cliente"
    "eliminar_cliente"
    "buscar_servicio"
    "listar_reservas" : muestra todas las reservas realizadas 

class servicio:
    def __init__(self, servicio):
    self.servicio = servicio
    self.articulos = º
