**Paso 1.** Crea tu proyecto en xcode<br>
**Paso 2.** Crea un nuevo archivo que se llame `starwars.swift` y copia el siguiente código<br>
<pre>
struct StarWarsPeople: Codable{
  var name: String
}

struct Results: Codable{
    var results: [StarWarsPeople]
    var count: Int
}
</pre>
**Paso 3.** En `ViewController.swift` declaramos la siguiente variable
<pre>
let url = URL(string: "https://swapi.dev/api/people/")!
</pre>
**Paso 4.** Crea una nueva función llamada `getData()` y llamala en la función `viewDidLoad`
<pre>
    override func viewDidLoad() {
        super.viewDidLoad()
        getData()
    }
    
    func getData(){
        URLSession.shared.dataTask(with: url) { (data, response, error) in
            if let error = error{
                print("Error",error)
            }else{
               if let data = data{
                    do{
                        let jsonDecoder = JSONDecoder()
                        let parsedJSON = try jsonDecoder.decode(Results.self, from: data)
                        print(parsedJSON.count)
                        for person in parsedJSON.results{
                            print(person.name)
                        }
                    }catch{
                        print("error")
                    }
                }
            }
        }.resume()
    }
</pre>
**COMPROBAMOS** Ejecutamos el programa debes visualizar los `prints` en consola<br>
![https://github.com/mglacayo07/images/blob/main/StarWars/prints.png](https://github.com/mglacayo07/images/blob/main/StarWars/prints.png)<br>
**Paso 5.** Crear nuestra tabla en `Main.storyboard`<br>
![](https://github.com/mglacayo07/images/blob/main/StarWars/1%20Buscar%20Tabla.png)<br>
**Paso 6.** Agregar celda prototipo<br>
![](https://github.com/mglacayo07/images/blob/main/StarWars/3%20Agregar%20identificador.png)<br>
**Paso 7.** Agregar a la celda un identificados<br>
![](https://github.com/mglacayo07/images/blob/main/StarWars/2%20Agregar%20Una%20Celda%20Prototipo.png)<br>
**Paso 8.** Agregar el dataSource y delegate. posicionarnos en Table View + `ctrl` + arrastramos el mouse a ViewController<br>
![](https://github.com/mglacayo07/images/blob/main/StarWars/4%20Enlazar%20dataSource%20y%20delegate.png)<br>
**Paso 9.** Ir al archivo de `ViewController.swift` y agregar nuestros protocolos para la Tabla
<pre>
class ViewController: UIViewController, UITableViewController
</pre>
Después de nuestra función `viewDidLoad()` agregamos las funciones que nuestro protocolo necesita y corremos la app
<pre>
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return 3
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let celda = tableView.dequeueReusableCell(withIdentifier: "celda")
        
        celda?.textLabel?.text = "Hola"
        return celda!
    }
</pre>
![](https://github.com/mglacayo07/images/blob/main/StarWars/5%20iphone.png)<br>
**Paso 10.** Cambiar los "Hola" por los nombres de la api de Star Wars para ello:<br>

1. Declaramos nuestra variable `IBOutlet` que apunte a la tabla
2. Cambiamos el `return 3` por `return people.count`
3. Cambiar el `"Hola"` por `people[indexPath.row]`
4. Agregar dentro de nuestra función `getData()` despues de nuestro for el siguiente código
<pre>
     DispatchQueue.main.async {
        self.tabla.reloadData()
     }
</pre>
<br>![](https://github.com/mglacayo07/images/blob/main/StarWars/6%20iphone.png)<br>