### fase4
fase 4 programacion trabajo en grupo
1. clase "sofware FJ"
  **atributos**
    "servicio" : nombre del servicio
    "articulos" : funciones a prestar 
  **métodos**
    __init__ : costructor de clase
    añadir_Articulo
    eliminar_articulo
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
       self.articulos = []

    def añadir_articulo(self, articulo):
        self.articulos.append(articulo)
        print(f"articulo {articulo.nombre} añadido al sofware FJ en {self.servicio}.") 
        
    def eliminar_articulo(self, articulo)
        self.articulos.remove(articulo)
        print(f"articulo {articulo.nombre} eliminado del sofware FJ en {self.servicio}.") 

    def buscar_articulo(self, tipo=none, precio_max=none):
        resultados = []
        for articulo in self.articulos: 
            if (tipo is none or articulo.tipo == tipo) and (precio_max is none or articulo.precio <= precio_max): 
               resultados.append(articulo)
        return resultados 

    def mostrar_info(self):
        return f"servicio {self.servicio}"

class articulo: 
    def __init__(self, nombre, tipo, precio):
       self.nombre = nombre
       self.tipo = tipo 
       self.precio = precio 
       self.disponible = true 

    def actualizar_disponibilidad(self, disponible):
       self.disponible = disponible 
       estado = "disponible" if disponible else "no disponible"
       print(f"articulo {self.nombre} ahora esta {estado}")

    def mostrar_info(self):
       return f"ariculo {self.nombre}, tipo: {self.tipo}, precio: {self.precio} por hora" 

class reserva:
   def __init__(self, id_reserva, articulo, cliente, hora_inicio, hora_terminacion):
      self.id_reserva = id_reserva
      self.articulo = articulo
      self.cliente = cliente
      self.hora_inicio = hora_inicio
      self.hora_terminacion = hora_terminacion 

   def modificar_reserva(self, nueva_hora_inicio, nueva_hora_terminacion):
      self.hora_inicio = nueva_hora_inicio
      self.hora_terminacion = nueva_hora_terminacion
      print(f"""reserva {self.id_reserva} modificada para el periodo {self.hora_inicio} a {self.hora_terminacion}.""") 

   def cancelar_reserva(self):
      self.estado = "cancelada"
      print(f"reserva {self.id_reserva} cancelada. ")

class cliente: 
   def __init__(self, id_cliente, nombre_apellido, email):
       self.id_cliente = id_cliente
       self.nombre_apellido = nombre_apellido
       self.email = email 
       self.reservas = [] 

    def realizar_reserva(self, reserva): 
       self.reservas.append(reserva)
       reserva.estado = "confirmada" 
       print(f"""reserva {reserva.id_reserva} realizada por {self.nombre_apellido} para el articulo {reserva.articulo.nombre}.""")

    def cancelar_reserva(self, reserva): 
       if reserva in self.reservas: 
          reserva.cancelar_reserva()
          self.reservas.remove(reserva) 
class sistemareservas:
   def __init__(self):
      self.servicio = []
      self.clientes = []

   def registrar_servicio(self, servicio): 
      self.servicios.append(servicio)
      print(f"servicio {servicio.nombre} registrado en el sistema.")
   
   def eliminar_servicio(self, servicio): 
      self.servicios.remove(servicio)
      print(f"servicio {servicio.nombre} eliminado en el sistema.")

   def registrar_cliente(self, cliente): 
      self.clientes.append(cliente)
      print(f"cliente {cliente.nombre_apellido} registrado en el sistema.")

   def eliminar_cliente(self, cliente): 
      self.clientes.remove(cliente)
      print(f"cliente {cliente.nombre_apellido} eliminado en el sistema.")

   def buscar_servicio(self, nombre=none):
      resultados =[]
      for servicio in self.servicios:
         if(nombre is none or servicio.nombre == nombre): 
            resultados.append(servicio)
      return resultados 

   def listar_reservas(self):
      for cliente in self.clientes: 
         for reserva in cliente.reservas:
            print(f"""reserva {reserva.id_reserva] para el cliente {cliente.nombre_apellido},
                 para las horas: {reserva.hora_inicio}, hasta: {reserva.hora_terminacion}
                 estado: {reserva.estado}. """)

    sistema = sistemareservas() 

    servivio1 = servicio("reservas de salas")
    servicio2 = servicio("alquiler de equipos")
    servicio3 = servicio("asesorias especializadas")

    sistema.resgistrar_servicio(servicio1)
    sistema.resgistrar_servicio(servicio2)
    sistema.resgistrar_servicio(servicio3)

    servicio1.articulos 
    articulo1 = articulo("sala de presidencial", "premium", 100000)
    articulo2 = articulo("sala de eventos", "medio", 80000)
    articulo3 = articulo("sala de eventos", "basico", 60000)
    articulo4 = articulo("sala de descanso", "premium", 90000)
    articulo5 = articulo("sala de descanso", "medio", 60000)

    servicio1.añadir_articulo(articulo1)
    servicio1.añadir_articulo(articulo2)
    servicio1.añadir_articulo(articulo3)
    servicio1.añadir_articulo(articulo4)
    servicio1.añadir_articulo(articulo5)

    servicio2.articulos 
    articulo1 = articulo("", "premium", 100000)
    articulo2 = articulo("sala de eventos", "medio", 80000)
    articulo3 = articulo("sala de eventos", "basico", 60000)
    articulo4 = articulo("sala de descanso", "premium", 90000)
    articulo5 = articulo("sala de descanso", "medio", 60000)
  
    
     
     
