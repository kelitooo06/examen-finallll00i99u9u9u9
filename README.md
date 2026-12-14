from operaciones import * 

albumes = {
    'AL001':['tierra y mar','los porterños', 'rock',2018,
             'sonidosur', True],
    'AL002': ['noche eterna','dark room', 'metal',2020,
              'nightnabel',False ],
    'AL003': ['pop hits 2022','varios', 'pop',2022,
                'globalbeats',False ],
    'AL004': ['alma latina','c.reyes', 'salsa',2019,
                  'ritmovivo',True ],
    'AL005': ['jazz en casa','the blue trio', 'jazz',2021,
                  'bluenote',False ],
    'AL006': ['electonica 5.0','dj phantom', 'electonica',2023,
                  'wavesound',False ],
    
    
}

catalogo = {
    'AL001':[9990, 8],
    'AL002':[11990, 0],
    'AL003':[7990, 15],
    'AL004':[9990, 4],
    'AL005':[13990, 2],
    'AL006':[8990, 7],

}


salir = False
while salir == False:
   mostrar_menu()

   opcion = int(input("ingrese una opcion: "))
   leer_opcion()

   if opcion == 1:
      nombre_grupo= input("ingrese el numero de grupo del genero: ")
      copias_genero()
      
    
    elif opcion == 2:
      print("busquedad de albumnes")
      busqueda_album_rango_precio()

    elif opcion == 3:
      print("ha ingresado al eliminar album.")
      actualizar_precio()

    elif opcion == 4:
      print(" ha ingresado a agregar nuevo album")
      codigo = input("ingrese el codigo del album que desea agregar")
      titulo = input("ingrese el titulo del album que desea agregar")
      artista = input("ingrese el artista del album que desea agregar")
      genero= input("ingrese el genero del album que desea agregar")
      año_lazamiento = input("ingrese el año del album que desea agregar")
      sello_discografico = input("ingrese el sello discografico del album que desea agregar")
      es_nacional = input("es nacional? (si o no)")
      precio = input("ingrese el precio del album que desea agregar")
      copias = input("ingrese las copias totales  del album que desea agregar")
      agregar_album()

    elif opcion == 5:
      print("ha ingresado a eliminar album.")
      eliminar_album()

    elif opcion == 6:
      print("programa finalizado")
      print("gracias por usar el programa")
      print("="*60)
      
