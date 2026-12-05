### fase 4 programacion trabajo en grupo

###1. clase "sofware FJ"
    #**atributos**
    #"servicio" : nombre del servicio
    #"articulos" : funciones a prestar 
    #**métodos**
    #__init__ : costructor de clase
    #añadir_Articulo
    #eliminar_articulo
    #buscar_ articulo
    #mostrar_info

### 2. clase "articulo"
   #**atributos**
   #"nombre" : nombre del articulo
   #"tipo" : tipos de servicios interesado simple o personalizado
   #"precio" : precio por hora
   #"disponible" : estado de disponibilidad del servicio 
   #**métodos**
   #__init__ : constructor de clase
   #actualizar_disponibilidad
   #mostrar_info

### 3. clase "reserva"
   #**atributos**
   #"id_reserva" : identificador unico de reserva
   #"articulo"  :  servicio adquirido
   #"cliente"  :  cliente que realiza la reserva
   #"hora_inicio"
   #"hora_terminacion"
   #"estado"
   #**métodos**
   #"__init__" : costructor de la clase
   #"modificar_reserva"
   #"cancelar_reserva"

   
### 4. clase "cliente" 
    # **atributos**
    #"id_cliente"
    #"nombre"
    #"email"
    #"reservas"
    #**métodos**
    #"__init__" : costructor de la clase
    #"realizar_reserva"
    #"cancelar_reserva"

### (5 clase "sistema de reserva" 
        #**atributos**
        #"servivios" : lista de servicios en el sistema
        #"clientes"  : lista de clientes registrados 
        # **métodos**
        # "__init__" : costructor de la clase
        # "registrar_servicio" : añade un nuevo servicio al sistema
        # "eliminar_servicio" 
        # "registrar_cliente"
        # "eliminar_cliente"
        # "buscar_servicio"
        # "listar_reservas" : muestra todas las reservas realizadas)

class servicio:
    def __init__(self, nombre):
       self.nombre = nombre
       self.articulos = []

    def añadir_articulo(self, articulo):
        self.articulos.append(articulo)
        print(f"articulo {articulo.nombre} añadido al sofware FJ en {self.nombre}.") 
        
    def eliminar_articulo(self, articulo):
        self.articulos.remove(articulo)
        print(f"articulo {articulo.nombre} eliminado del sofware FJ en {self.nombre}.") 

    def buscar_articulo(self, tipo=None, precio_max=None):
        resultados = []
        for articulo in self.articulos: 
            if (tipo is None or articulo.tipo == tipo) and (precio_max is None or articulo.precio <= precio_max): 
               resultados.append(articulo)
        return resultados 

    def mostrar_info(self):
        return f"servicio {self.nombre}"

class articulo: 
    def __init__(self, nombre, tipo, precio):
       self.nombre = nombre
       self.tipo = tipo 
       self.precio = precio 
       self.disponible = True    

    def actualizar_disponibilidad(self, disponible):
       self.disponible = disponible 
       estado = "disponible" if disponible else "no disponible"
       print(f"articulo {self.nombre} ahora esta {estado}")

    def mostrar_info(self):
       return f"ariculo {self.nombre}, tipo: {self.tipo}, precio: {self.precio} por hora" 

class Reserva:
   def __init__(self, id_reserva, articulo, cliente, hora_inicio, hora_terminacion):
      self.id_reserva = id_reserva
      self.articulo = articulo
      self.cliente = cliente
      self.hora_inicio = hora_inicio
      self.hora_terminacion = hora_terminacion 
      self.estado = "pendiente"  
   def modificar_reserva(self, nueva_hora_inicio, nueva_hora_terminacion):
      self.hora_inicio = nueva_hora_inicio
      self.hora_terminacion = nueva_hora_terminacion
      print(f"""reserva {self.id_reserva} modificada para el periodo {self.hora_inicio} a {self.hora_terminacion}.""") 

   def cancelar_reserva(self):
      self.estado = "cancelada"
      print(f"reserva {self.id_reserva} cancelada. ")

class Cliente: 
    def __init__(self, id_cliente, nombre_apellido, email):

        self.id_cliente = id_cliente
        self.nombre_apellido = nombre_apellido
        self.email = email 
        self.reservas = [] 

    def realizar_reserva(self, reserva): 
        if not reserva.articulo.disponible:
            print(f"articulo {reserva.articulo.nombre} no disponible para reserva.")
            return 
        self.reservas.append(reserva)
        reserva.estado = "confirmada" 
        reserva.articulo.actualizar_disponibilidad(False)
        print(f"""reserva {reserva.id_reserva} realizada por {self.nombre_apellido} para el articulo {reserva.articulo.nombre}.""")

        return True 
    
    def cancelar_reserva(self, reserva): 
        if reserva in self.reservas: 
            reserva.cancelar_reserva()
            self.reservas.remove(reserva) 

class sistemareservas:
    def __init__(self):
        self.servicio = []
        self.clientes = []

    def registrar_servicio(self, servicio): 
        self.servicio.append(servicio)
        print(f"servicio {servicio.nombre} registrado en el sistema.")
   
    def eliminar_servicio(self, servicio): 
        if servicio in self.servicio:
            self.servicio.remove(servicio)
            print(f"servicio {servicio.nombre} eliminado en el sistema.")
        else:
            print(f"servicio {servicio.nombre} no encontrado en el sistema.")
    def registrar_cliente(self, cliente): 
        self.clientes.append(cliente)
        print(f"cliente {cliente.nombre_apellido} registrado en el sistema.")

    def eliminar_cliente(self, cliente): 
        if cliente in self.clientes:
            self.clientes.remove(cliente)
            print(f"cliente {cliente.nombre_apellido} eliminado en el sistema.")
        else:
            print(f"cliente {cliente.nombre_apellido} no encontrado en el sistema.")
    def buscar_servicio(self, nombre=None):
        resultados =[]
        for servicio in self.servicio:
            if(nombre is None or servicio.nombre == nombre): 
                resultados.append(servicio)
        return resultados 

    def listar_reservas(self):
        for cliente in self.clientes: 
            for reserva in cliente.reservas:
                print(f"""reserva {reserva.id_reserva} para el cliente {cliente.nombre_apellido},
                    para las horas: {reserva.hora_inicio}, hasta: {reserva.hora_terminacion}
                    estado: {reserva.estado}. """)

sistema = sistemareservas() 

servicio1 = servicio("reservas de salas")
servicio2 = servicio("alquiler de equipos")
servicio3 = servicio("asesorias especializadas")

sistema.registrar_servicio(servicio1)
sistema.registrar_servicio(servicio2)
sistema.registrar_servicio(servicio3)

servicio1.articulos 
articulo1 = articulo("sala de presidencial", "premium", 100000)
articulo2 = articulo("sala de eventos", "medio", 80000)
articulo3 = articulo("sala de eventos", "basico", 60000)
articulo4 = articulo("sala de descanso", "premium", 90000)
articulo5 = articulo("sala de descanso", "medio", 60000)

for art in [articulo1, articulo2, articulo3, articulo4, articulo5]:
    servicio1.añadir_articulo(art)

servicio2.articulos 
    
equipo1 = articulo("Proyector 4K", "personalizado", 45000)
equipo2 = articulo("Portátil corporativo", "simple", 60000)
equipo3 = articulo("portatil Mac", "personalizado", 75000)
equipo4 = articulo("impresora cartucho", "simple", 30000)
equipo5 = articulo("impresora laser", "medio", 40000)

for equipo in [equipo1, equipo2, equipo3, equipo4, equipo5]:
    servicio2.añadir_articulo(equipo)   

servicio1.articulos 
asesoria1 = articulo("asesoria empresarial", "premium", 100000)
asesoria2 = articulo("asesoria laboral", "medio", 80000)
asesoria3 = articulo("asesoria educativa", "basico", 60000)
asesoria4 = articulo("asesoria judicial", "premium", 90000)
    

for asesoria in [asesoria1, asesoria2, asesoria3, asesoria4]:
    servicio3.añadir_articulo(asesoria)


def mostrar_menu():
    print("\n=== SISTEMA DE RESERVAS - SOFTWARE FJ ===")
    print("1. Listar servicios y artículos")
    print("2. Buscar artículos por tipo y/o precio máximo")
    print("3. Registrar nuevo cliente")
    print("4. Realizar una reserva")
    print("5. Modificar horario de una reserva")
    print("6. Cancelar una reserva")
    print("7. Listar todas las reservas")
    print("0. Salir")


def seleccionar_articulo(sistema):
    articulos_disponibles = []
    indice = 1
    for serv in sistema.servicio:
        for art in serv.articulos:
            articulos_disponibles.append((serv, art))
            estado = "Disponible" if art.disponible else "No disponible"
            print(
                f"  {indice}. [{serv.nombre}] {art.nombre} "
                f"({art.tipo}) - ${art.precio}/h [{estado}]"
            )
            indice += 1

    if not articulos_disponibles:
        print("No hay artículos registrados.")
        return None

    try:
        opcion = int(input("Selecciona el número del artículo: "))
        if 1 <= opcion <= len(articulos_disponibles):
            return articulos_disponibles[opcion - 1][1]
    except ValueError:
        pass
    print("Selección inválida.")
    return None


def buscar_cliente_por_id(sistema, id_cliente):
    for cli in sistema.clientes:
        if cli.id_cliente == id_cliente:
            return cli
    return None


def ejecutar_menu(sistema):
    contador_reservas = 2

    while True:
        mostrar_menu()
        opcion = input("Elige una opción: ").strip()

        if opcion == "1":
            for serv in sistema.servicio:
                print(f"\n--- {serv.mostrar_info()} ---")
                for art in serv.articulos:
                    print("  *", art.mostrar_info())

        elif opcion == "2":
            tipo = input("Tipo (deja vacío para cualquiera): ").strip() or None
            precio_str = input("Precio máximo por hora (deja vacío para cualquiera): ").strip()
            precio_max = None
            if precio_str:
                try:
                    precio_max = float(precio_str)
                except ValueError:
                    print("Precio inválido; se ignorará el filtro de precio.")

            encontrados = []
            for serv in sistema.servicios:
                for art in serv.buscar_articulo(tipo=tipo, precio_max=precio_max):
                    encontrados.append((serv.nombre, art))

            if not encontrados:
                print("No se encontraron artículos con esos filtros.")
            else:
                print("\nResultados de búsqueda:")
                for nombre_serv, art in encontrados:
                    print(f"  - [{nombre_serv}] {art.mostrar_info()}")

        elif opcion == "3":
            id_cli = input("ID del cliente (ej. C02): ").strip()
            if buscar_cliente_por_id(sistema, id_cli):
                print("Ya existe un cliente con ese ID.")
                continue
            nombre = input("Nombre y apellido: ").strip()
            email = input("Correo electrónico: ").strip()
            nuevo_cliente = Cliente(id_cli, nombre, email)
            sistema.registrar_cliente(nuevo_cliente)

        elif opcion == "4":
            if not sistema.clientes:
                print("Primero registra al menos un cliente.")
                continue
            id_cli = input("ID del cliente: ").strip()
            cliente = buscar_cliente_por_id(sistema, id_cli)
            if not cliente:
                print("Cliente no encontrado.")
                continue

            articulo = seleccionar_articulo(sistema)
            if not articulo:
                continue

            hora_inicio = input("Hora de inicio (ej. 14:00): ").strip()
            hora_fin = input("Hora de terminación (ej. 16:00): ").strip()
            id_res = f"R{contador_reservas:02d}"
            contador_reservas += 1

            nueva_reserva = Reserva(id_res, articulo, cliente, hora_inicio, hora_fin)
            cliente.realizar_reserva(nueva_reserva)

        elif opcion == "5":
            id_cli = input("ID del cliente: ").strip()
            cliente = buscar_cliente_por_id(sistema, id_cli)
            if not cliente or not cliente.reservas:
                print("Cliente no encontrado o sin reservas.")
                continue

            for res in cliente.reservas:
                print(f"  - ID: {res.id_reserva} | {res.articulo.nombre} ({res.hora_inicio} - {res.hora_terminacion})")

            id_res = input("ID de la reserva a modificar: ").strip()
            reserva_obj = next((r for r in cliente.reservas if r.id_reserva == id_res), None)
            if not reserva_obj:
                print("Reserva no encontrada.")
                continue

            nueva_ini = input("Nueva hora de inicio: ").strip()
            nueva_fin = input("Nueva hora de terminación: ").strip()
            reserva_obj.modificar_reserva(nueva_ini, nueva_fin)

        elif opcion == "6":
            id_cli = input("ID del cliente: ").strip()
            cliente = buscar_cliente_por_id(sistema, id_cli)
            if not cliente or not cliente.reservas:
                print("Cliente no encontrado o sin reservas.")
                continue

            for res in cliente.reservas:
                print(f"  - ID: {res.id_reserva} | {res.articulo.nombre} | Estado: {res.estado}")

            id_res = input("ID de la reserva a cancelar: ").strip()
            reserva_obj = next((r for r in cliente.reservas if r.id_reserva == id_res), None)
            if not reserva_obj:
                print("Reserva no encontrada.")
                continue

            cliente.cancelar_reserva(reserva_obj)

        elif opcion == "7":
            print("\n=== LISTADO DE RESERVAS ===")
            sistema.listar_reservas()

        elif opcion == "0":
            print("Saliendo del sistema...")
            break

        else:
            print("Opción no válida. Intenta de nuevo.")
if __name__ == "__main__":
    ejecutar_menu(sistema) 



