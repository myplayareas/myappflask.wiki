## 1. No script __init__.py é preciso usar a extensão flask_login 

```python
from flask_login import LoginManager
```

### 1.1 É preciso criar um objeto login que instancia LoginManager para poder manipular e controlar ações de autenticação do usuário em toda a aplicação

```python
# ...
login_manager = LoginManager(app)
login_manager.login_view = "login_page"
login_manager.login_message_category = "info"

```

## 2. No script dao.py é preciso importar o objeto login_manager

### 2.1 É preciso criar uma função para carregar as informações do usuário

O decorator @login_manager será responsável por carregar os dados do usuário em toda a aplicação
```python
@login_manager.user_loader
def load_user(user_id):
    return Usuario.query.get(int(user_id))
```

## 3. No script main.py é preciso importar algumas classes especiais para manipular as ações de login e autenticação do usuário

```python
from flask_login import login_user, logout_user, login_required, current_user
```

### 3.1 As funções que só podem ser carregadas caso o usuário esteja autenticado devem ser decoradas com @login_required

```python
# Dashboard do usuario logado
@app.route('/home')
@login_required
def home_page():
...

@app.route('/repository', methods=['GET', 'POST'])
@login_required
def repository_page():
...
```
### 3.2 Com a sessão do usuário agora é gerenciada pelo flask_login não é mais necessário manipula o objeto global session. Com isso, é preciso fazer as alterações nas funções login_page e logout: 

```python
# na função login_page
#...
login_user(usuario)

# na função logout
# ...
logout_user()
```

### Nos demais trechos onde se usa session['user_id'] é preciso substituir por current_user.get_id()

### 3.3 Também é necessário fazer com que a classe Usuario herde UserMixin

```python
from flask_login import UserMixin
```

```python
class Usuario(db.Model, UserMixin):
...
```

## 4. Nos templates que manipulam sessão do usuário é preciso substituir o objeto usuario_logado por current_user
...