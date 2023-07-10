Welcome to the KevinSepulveda_PGY1121_007_D wiki!

from os import system 
system("cls")



asistentes = []
asientos = [100]
total = 0
platinum = 0
gold = 0
silver =  0

def comprarEntradas():
    print("-------- Comprar Entradas --------")
    while True:
        cantidadA = int(input("Ingrese cantidad de entradas a comprar: "))
        if (cantidadA >= 0) and (cantidadA <= 3):
            print("cantidad de asientos ingresados correctamente.")
            break
        else:
            print("La cantiad de asientos no puede ir vacia y/o debe ser menor a 4. ")
    print("""---- Listado de Asientos ----
    1  2  3  4  5  6  7  8  9  10
    11 12 13 14 15 16 17 18 19 20
    21 22 23 24 25 26 27 28 29 30
    31 32 33 34 35 36 37 38 39 40
    41 42 43 44 45 46 47 48 49 50
    51 52 53 54 55 56 57 58 59 60
    61 62 63 64 65 66 67 68 69 70
    71 72 73 74 75 76 77 78 79 80
    81 82 83 84 85 86 87 88 89 90
    91 92 93 94 95 96 97 98 99 100
    """)
    print("""-- Precio de las entradas son --
          Platinum, $120.000 (Asientos del 1 al 20)
          Gold, $80.000 (Asientos del 21 al 50)
          Silver, $50.00 (Asientos del 51 al 100).""")
    
        
    for i in range (cantidadA):  
        if (i >= 0) and (i <= 3):
            while True:
                numeroAsiento = int(input("Ingrese Numero de Asiento: "))
                if (numeroAsiento >= 0) and (numeroAsiento <= 100) or (numeroAsiento != asientoOcupado):
                    print("Asiento ingresado correctamente")
                    break
                else:
                    print("Ingrese un asiento valido ")
            if (numeroAsiento >= 0 and numeroAsiento <= 20):
                platinum + 120000
            elif (numeroAsiento >= 21 and numeroAsiento <= 50):
                gold + 80000
            
            else:
                (numeroAsiento >= 51  and numeroAsiento <= 100)
                silver + 50000


            while True:
                rut = int(input("Ingrese su rut (sin punto ni guion y sin digito verificador): "))
                if (rut >= 0) and (rut <= 99999999):
                    print("rut ingresado correctamente.")
                    break
                else:
                
                    print("Rut no debe ir vacio, (debe ir sin punto ni guion y sin digito verificador)")
            while True:
                nombre = input("ingrese su nombre: ")
                if len(nombre >= 0):
                    print("nombre ingresado correctamente ")
                    break
                else:
                    print("nombre no debe ir vacio.")
            while True:
                apellido = input("ingrese su apellido: ")
                if len(apellido >= 0):
                    print("apellido ingresado correctamente ")
                    break
                else:
                    print("apellido no debe ir vacio.")
            
            asientoOcupado = (numeroAsiento)
            asistente = (rut,nombre,apellido,asientoOcupado)
            asistentes.append(asistente)
            

def mostrarD():
     print("""---- Listado de Asientos ----
    1  2  3  4  5  6  7  8  9  10
    11 12 13 14 15 16 17 18 19 20
    21 22 23 24 25 26 27 28 29 30
    31 32 33 34 35 36 37 38 39 40
    41 42 43 44 45 46 47 48 49 50
    51 52 53 54 55 56 57 58 59 60
    61 62 63 64 65 66 67 68 69 70
    71 72 73 74 75 76 77 78 79 80
    81 82 83 84 85 86 87 88 89 90
    91 92 93 94 95 96 97 98 99 100
    """)

def listadoAsis():
    print(asistentes, end="\n")

def gananciaTotal():
    print(f""" ---- Ganancia total ----
    Tipo Entrada      / cantidad        / total 
    Platinum $120.000 / {len(platinum)} / {platinum}
    Gold $80.000      / {len(gold)}     / {gold}
    Silver $50.000    / {len(silver)}   / {silver}
    """)
     
             
def menu():
    print(""" ******** Venta Concierto "Michael Jam"  ********
    1. Comprar Entradas 
    2. Mostrar Ubicaciones disponibles  
    3. Ver Listado de asistentes 
    4. Mostrar granancias Totales
    5. Salir 
    """)
    return input ("Ingrese opcion: ")

while True:
    op = menu()
    match op:
        case "1":
            comprarEntradas()
        case "2":
            mostrarD()
        case "3":
            listadoAsis()
        case "4":
            gananciaTotal()
        case "5":
            print("Saliendo del menu...")
            break
        case other:
            ("Ingrese una opcion valida ")
    input("Ingrese una tecla para continuar")





