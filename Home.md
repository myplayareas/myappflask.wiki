# Treinamento Flask Básico

## Visão geral de desenvolvimento de aplicações web

- Servidor de aplicação

- requisições http 

cliente web                 -> http request [(content),(Get|Post)]      -> Web Application (Server)

Web Application (Server)    -> http response [(content),(http status)]  -> cliente web

## 1. O que é um microframework?

É um arcabouço composto por módulos e um conjunto de bibliotecas para ajudar na construção aplicações web. 

Diferente de outros frameworks web baseados em Python mais completos como o Django o flask não inclui 
camadas de abstração prontas para banco de dados, não disponibiliza componentes para validação de formulários 
e outras features mais comuns. Entretanto, é possível encontrar várias extensões do flask que permitem implementar 
essas features como por exemplo o flask_sqlalchemy (componente ORM para acesso a banco de dados) e flask_wtf 
(componentes de validação de formulário)
Usa [WerkZeug](https://werkzeug.palletsprojects.com/en/2.0.x/) um WSGI (Web Server Gateway Interface) que interage com as requisições dos clientes.
Também usa o [Jinja](https://jinja.palletsprojects.com/en/3.0.x/) um web template engine que permite o uso de expressões Python e chamadas a alguns módulos e 
componentes do flask de dentro de arquivos .html

## 2. Configuration and Conventions

Definições padrões para uso de templates e arquivos estáticos como organização de aplicações flask:

FlaskApplication
```bash
.
├── __init__.py
├── main.py
├── dao.py
├── ...
    └── static
        ├── style.css
        ├── plugins.js
        └── images
            ├── repository.png
        ├── ...            

    ├── uploads
        ├── user1.png    
        ├── ...
    └── ...
└── templates
    ├── index.html
    ├── register.html    
    ├── login.html
    ├── home.html
    └── ...
```

## 3. A comunidade flask também disponiliza muitas extensões que ajudam na produtividade do desenvolvimento de aplicações Web.

É possível encontrar várias extensões do flask que permitem implementar 
essas features como por exemplo o flask_sqlalchemy (componente ORM para acesso a banco de dados) e 
flask_wtf (componentes de validação de formulário)

## 4. Instalação

Recomendado usar com pelo menos o python 3.6 em diante

```bash
$ pip install Flask
```

## 5. Dependências

- Werkzeug implements WSGI, the standard Python interface between applications and servers.

- Jinja is a template language that renders the pages your application serves.
Uma vez instalado o flask, estas dependências já ficam disponíveis para as aplicações

## 6. Variáveis de ambiente

```bash
export FLASK_APP=mayapp
export FLASK_ENV=development
```

## 7. Install Flask

```bash
$ pip install Flask
```

## 8. A aplicação mais básica

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return "<p>Hello, World!</p>"
```

salve como teste.py

```bash
$ export FLASK_APP=teste
$ flask run
* Running on http://127.0.0.1:5000/
``` 

## 9. Adicionando novas rotas

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def index():
    return 'Index Page'

@app.route('/hello')
def hello():
    return 'Hello, World'
```

## 10. Variable Rules

```python
from flask import Flask
from markupsafe import escape # Para evitar code injection vindo do cliente 

app = Flask(__name__)

@app.route('/user/<username>')
def show_user_profile(username):
    # show the user profile for that user
    return f'User {escape(username)}'

@app.route('/post/<int:post_id>')
def show_post(post_id):
    # show the post with the given id, the id is an integer
    return f'Post {post_id}'

@app.route('/path/<path:subpath>')
def show_subpath(subpath):
    # show the subpath after /path/
    return f'Subpath {escape(subpath)}'
```

## 11. URL Building

To build a URL to a specific function, use the url_for() function
Busca pelo nome da função

## 12. HTTP Methods

### 12.1 Request

```python
from flask import Flask
from flask import render_template, request, url_for, redirect, flash

def checa_usuario_por_nome(username):
    pass

def insere_usuario(user):
    pass

@app.route('/register', methods=['GET', 'POST'])
def register_page():
    if request.method == "POST":
        username = request.form["username"]
        password = request.form["password"]
        confirma_password = request.form["confirma_password"]
        name = request.form["name"]
        email = request.form["email"]

        # Checa se o usuário já existe no sistema, caso não exista cria um novo usário
        # se o usuário não existe insere na lista e redireciona para a página de login
        if (checa_usuario_por_nome(username) is None):  
            insere_usuario(usuario)      
            return redirect(url_for("login_page"))
        else:
            flash(f"User {username} is already registered.")
        
    return render_template("register.html")

# para rodar este script é preciso criar a pasta templates e arquivo register.html
```

### 12.2 Register e Login 

```python
from flask import Flask
from flask import render_template, request, url_for, redirect, flash

def checa_usuario_por_nome(username):
    pass

def insere_usuario(user):
    pass

def valida_login(username, password):
    pass

@app.route('/register', methods=['GET', 'POST'])
def register_page():
    if request.method == "POST":
        username = request.form["username"]
        password = request.form["password"]
        confirma_password = request.form["confirma_password"]
        name = request.form["name"]
        email = request.form["email"]

        # Checa se o usuário já existe no sistema, caso não exista cria um novo usário
        # se o usuário não existe insere na lista e redireciona para a página de login
        if (checa_usuario_por_nome(username) is None):  
            insere_usuario(usuario)      
            return redirect(url_for("login_page"))
        else:
            flash(f"User {username} is already registered.")
        
    return render_template("register.html")

@app.route('/login', methods=['POST', 'GET'])
def login():
    if request.method == 'POST':
        if valida_login(request.form['username'],
                       request.form['password']):
            return redirect(url_for('home_page'))
        else:
            flash(f'Invalid username/password')
    return render_template('login.html')

# Obs: para rodar este script é preciso criar a pasta templates e arquivo register.html e login.html
```

### 12.3 Register, Login e Home logado 

```python
from flask import Flask
from flask import render_template, request, url_for, redirect, flash

def checa_usuario_por_nome(username):
    pass

def insere_usuario(user):
    pass

def valida_login(username, password):
    pass

@app.route('/register', methods=['GET', 'POST'])
def register_page():
    if request.method == "POST":
        username = request.form["username"]
        password = request.form["password"]
        confirma_password = request.form["confirma_password"]
        name = request.form["name"]
        email = request.form["email"]

        # Checa se o usuário já existe no sistema, caso não exista cria um novo usário
        # se o usuário não existe insere na lista e redireciona para a página de login
        if (checa_usuario_por_nome(username) is None):  
            insere_usuario(usuario)      
            return redirect(url_for("login_page"))
        else:
            flash(f"User {username} is already registered.")
        
    return render_template("register.html")

@app.route('/login', methods=['POST', 'GET'])
def login():
    if request.method == 'POST':
        if valida_login(request.form['username'],
                       request.form['password']):
            return redirect(url_for('home_page'))
        else:
            flash(f'Invalid username/password')
    return render_template('login.html')

@app.route('/home')
def home_page():
    return render_template('home.html')

# para rodar este script é preciso criar a pasta templates e arquivo register.html, login.html e home.html
```

## 13. Arquivos Estáticos
```python
url_for('static', filename='style.css')
```

The file has to be stored on the filesystem as static/style.css

## 14. Rendering Templates

To render a template you can use the render_template() method

```python
# applicação do lado do servidor
from flask import render_template

@app.route('/hello/')
@app.route('/hello/<name>')
def hello(name=None):
    return render_template('hello.html', name=name)
```

Bloco interpretado pelo Jinja (Web Template Engine)
```html
# arquivo html que será interpretado
<!doctype html>
<title>Hello from Flask</title>
{% if name %}
  <h1>Hello {{ name }}!</h1>
{% else %}
  <h1>Hello, World!</h1>
{% endif %}
```

o arquivo html que será gerado também também tem acesso a 
config, request, session and g objects as well as the url_for() and get_flashed_messages() functions.

## 15. Como trabalhar com herança de templates

é preciso usar os blocos do Jinja para definir o template base e fazer as extensões a partir dele

base.html

home.html

...

## 16. Redirects e Errors

### 16.1 Redirect

```python
from flask import abort, redirect, url_for

@app.route('/')
def index():
    return redirect(url_for('login'))

@app.route('/login')
def login():
    abort(401)
    this_is_never_executed()
```

## 16.2 Page Errors

By default a black and white error page is shown for each error code. 
If you want to customize the error page, you can use the errorhandler() decorator:

```python
from flask import render_template

@app.errorhandler(404)
def page_not_found(error):
    return render_template('page_not_found.html'), 404
```

## 17. Sessions

In order to use sessions you have to set a secret key. Here is how sessions work:

```python
from flask import session

# Set the secret key to some random bytes. Keep this really secret!
app.secret_key = b'_5#y2L"F4Q8z\n\xec]/'

@app.route('/')
def index():
    if 'username' in session:
        return f'Logged in as {session["username"]}'
    return 'You are not logged in'

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        session['username'] = request.form['username']
        return redirect(url_for('index'))
    return '''
        <form method="post">
            <p><input type=text name=username>
            <p><input type=submit value=Login>
        </form>
    '''

@app.route('/logout')
def logout():
    # remove the username from the session if it's there
    session.pop('username', None)
    return redirect(url_for('index'))
```

## 18. Exemplo de aplicação

### 18.1 Aplicação completa com Register, Login, Home e controle de sessão do usuário

```python
from flask import Flask
from flask import render_template, request, url_for, redirect, flash, session

import datetime
from . import dao

app = Flask(__name__)
app.secret_key = "chavedaminhaaplicacao"

repositorioUsuarios = dao.RepositorioUsuarios([])

@app.route('/')
def index_page():
    now = datetime.datetime.now()
    now = now.strftime("%d/%m/%y %H:%M:%S")
    my_content = f'Hora do sevidor {now}'

    return render_template('index.html', my_message=my_content)

@app.route('/home')
def home_page():
    if session['user_id'] is None:
        return redirect(url_for("login_page"))

    usuario_logado = repositorioUsuarios.consulta_usuario_por_id(session["user_id"])
    
    return render_template('home.html', usuarios=repositorioUsuarios.lista_todos_os_usuarios(), usuario_logado=usuario_logado)

@app.route('/register', methods=['GET', 'POST'])
def register_page():
    if request.method == "POST":
        username = request.form["username"]
        password = request.form["password"]
        confirma_password = request.form["confirma_password"]
        name = request.form["name"]
        email = request.form["email"]

        id_usuario = len(repositorioUsuarios.lista_todos_os_usuarios()) + 1
        usuario = dao.Usuario(id=id_usuario, username=username, name=name, email=email, password=password)

        # Checa se o usuário já existe no sistema, caso não exista cria um novo usário
        # se o usuário não existe insere na lista e redireciona para a página de login
        if (repositorioUsuarios.consulta_usuario_por_nome(username) is None):  
            repositorioUsuarios.insere_usuario(usuario)      
            return redirect(url_for("login_page"))
        else:
            flash(f"User {username} is already registered.")
        
    return render_template("register.html")

def valida_login(username, password):
    usuario = repositorioUsuarios.consulta_usuario_por_nome(username)
    if usuario is None:
        return False
    else:
        if (usuario.password == password):
            return True

    return False

@app.route('/login', methods=['GET', 'POST'])
def login_page():
    if request.method == 'POST':
        username = request.form['username']
        password = request.form['password']

        if valida_login(username, password):
            usuario = repositorioUsuarios.consulta_usuario_por_nome(username)
            session["user_id"] = usuario.id
            # carrega a página principal da aplicacao
            return redirect(url_for('home_page'))
        else:
            flash('Invalid username/password')

    return render_template('login.html')
```

## 18.2 Aplicação completa com Register, Login, Home, controle de sessão do usuário e Logout 

```python
from flask import Flask
from flask import render_template, request, url_for, redirect, flash, session

import datetime
from . import dao

app = Flask(__name__)
app.secret_key = "chavedaminhaaplicacao"

repositorioUsuarios = dao.RepositorioUsuarios([])

@app.route('/')
def index_page():
    now = datetime.datetime.now()
    now = now.strftime("%d/%m/%y %H:%M:%S")
    my_content = f'Hora do sevidor {now}'

    return render_template('index.html', my_message=my_content)

@app.route('/home')
def home_page():
    if session['user_id'] is None:
        return redirect(url_for("login_page"))

    usuario_logado = repositorioUsuarios.consulta_usuario_por_id(session["user_id"])
    
    return render_template('home.html', usuarios=repositorioUsuarios.lista_todos_os_usuarios(), usuario_logado=usuario_logado)

@app.route('/register', methods=['GET', 'POST'])
def register_page():
    if request.method == "POST":
        username = request.form["username"]
        password = request.form["password"]
        confirma_password = request.form["confirma_password"]
        name = request.form["name"]
        email = request.form["email"]

        id_usuario = len(repositorioUsuarios.lista_todos_os_usuarios()) + 1
        usuario = dao.Usuario(id=id_usuario, username=username, name=name, email=email, password=password)

        # Checa se o usuário já existe no sistema, caso não exista cria um novo usário
        # se o usuário não existe insere na lista e redireciona para a página de login
        if (repositorioUsuarios.consulta_usuario_por_nome(username) is None):  
            repositorioUsuarios.insere_usuario(usuario)      
            return redirect(url_for("login_page"))
        else:
            flash(f"User {username} is already registered.")
        
    return render_template("register.html")

def valida_login(username, password):
    usuario = repositorioUsuarios.consulta_usuario_por_nome(username)
    if usuario is None:
        return False
    else:
        if (usuario.password == password):
            return True

    return False

@app.route('/login', methods=['GET', 'POST'])
def login_page():
    if request.method == 'POST':
        username = request.form['username']
        password = request.form['password']

        if valida_login(username, password):
            usuario = repositorioUsuarios.consulta_usuario_por_nome(username)
            session["user_id"] = usuario.id
            # carrega a página principal da aplicacao
            return redirect(url_for('home_page'))
        else:
            flash('Invalid username/password')

    return render_template('login.html')

@app.route('/logout')
def logout_page():
    if session is not None:
        session.clear()
    return redirect(url_for("login_page"))
```

## 19. Message Flashing

```html
<!-- Messages -->
{% for category, message in get_flashed_messages(with_categories=true) %}
<div class="alert alert-{{category}}">
<button type="button" class="close" data-dismiss="alert">&times;</button>
{{ message }}
</div>
{% endfor %}
```

## 20. Using Flask Extensions

Extensions are packages that help you accomplish common tasks. For example, Flask-SQLAlchemy provides SQLAlchemy 
support that makes it simple and easy to use with Flask.
For more on Flask extensions, see Extensions.

## Trabalhando com Banco de Dados e ORM disponível em [link](https://github.com/myplayareas/myappflask/wiki/Ajustando-a-aplica%C3%A7%C3%A3o-para-usar-ORM-(Object%E2%80%93relational-mapping)-usando-o-SQLite)