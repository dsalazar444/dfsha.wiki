<html>
<head></head>
<body>
<h1>Convenciones de código en Go</h1><h2>Nombres</h2>

Elemento | Convención | Ejemplo
-- | -- | --
Variables | camelCase | userName, filePath
Funciones públicas | PascalCase | GetUser()
Funciones privadas | camelCase | getUser()
Structs | PascalCase | User, FileConfig
Métodos públicos | PascalCase | GetName()
Métodos privados | camelCase | getName()
Interfaces | PascalCase | Reader, UserService
Constantes públicas | PascalCase | MaxRetries
Constantes privadas | camelCase | defaultTimeout
Paquetes | minúsculas | config, storage, http
Archivos | minúsculas | user.go, http_server.go

<h2>Visibilidad</h2><p>Go no utiliza <code inline="">public</code> o <code inline="">private</code>. La visibilidad depende de la primera letra:</p><pre><code class="language-go">func GetUser() {}    // Público / exportado
func getUser() {}    // Privado / no exportado

type User struct {}  // Público
type user struct {}  // Privado
</code></pre><p>Lo mismo aplica a los campos de un <code inline="">struct</code>:</p><pre><code class="language-go">type User struct {
    Name  string  // Público
    email string  // Privado
}
</code></pre><h2>Acrónimos</h2><p>Los acrónimos mantienen sus mayúsculas:</p><pre><code class="language-go">userID
httpServer
apiURL
jsonData
</code></pre><p>En lugar de:</p><pre><code class="language-go">userId
httpserver
apiUrl
</code></pre><p>Algunos acrónimos comunes:</p><ul><li><p><code inline="">ID</code></p></li><li><p><code inline="">URL</code></p></li><li><p><code inline="">HTTP</code></p></li><li><p><code inline="">JSON</code></p></li><li><p><code inline="">API</code></p></li><li><p><code inline="">TCP</code></p></li><li><p><code inline="">IP</code></p></li></ul><h2>Archivos</h2><p>Los nombres de archivo normalmente utilizan minúsculas y pueden usar <code inline="">_</code> para separar palabras:</p><pre><code class="language-text">user.go
user_service.go
http_server.go
json_parser.go
</code></pre><p>Sin embargo, se recomienda mantener los nombres simples cuando sea posible.</p><h2>Ejemplo</h2><pre><code class="language-go">package users

const MaxRetries = 3

type UserService struct {
    repository UserRepository
}

func (s *UserService) GetUser(userID int) *User {
    return s.repository.Find(userID)
}

func (s *UserService) validateUser(user *User) bool {
    return user != nil
}
</code></pre><h3>Regla rápida</h3><blockquote><p><strong><code inline="">camelCase</code> para elementos internos, <code inline="">PascalCase</code> para elementos exportados y minúsculas para paquetes y archivos.</strong></p></blockquote><p>En Go, <strong>la primera letra también determina la visibilidad</strong>.</p></body></html>