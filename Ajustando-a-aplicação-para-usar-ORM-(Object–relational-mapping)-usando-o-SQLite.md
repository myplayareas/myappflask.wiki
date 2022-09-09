# Usando ORM com o Flask

## 1. Alterar a estrutura base da aplicação para:

```bash
.
├── README.md
├── run.py
├── setvariables.sh
└── sysrepository
    ├── __init__.py
    ├── dao.py
    ├── main.py
    ├── sysrepository.db
    └── templates
        ├── home.html
        ├── index.html
        ├── login.html
        ├── register.html
        └── repository.html
```

## 2. Configurações que devem ser feitas no arquivo __init__.py 

### 2.1 importar o módulo [flask_sqlalchemy](https://flask-sqlalchemy.palletsprojects.com/en/2.x/)

```python
from flask_sqlalchemy import SQLAlchemy
```

### 2.2 Configura o banco sqlite e criar uma variável db para [manipulação do banco](https://flask-sqlalchemy.palletsprojects.com/en/2.x/config/)

```python
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///sysrepository.db'
app.config['SECRET_KEY'] = 'ec9439cfc6c796ae2029594d'

db = SQLAlchemy(app)
```

### 2.3 No arquivo dao.py criar as classes Usuario, Repositorio baseadas em db.Model

[Declaring Models](https://flask-sqlalchemy.palletsprojects.com/en/2.x/models/)

```python
from sysrepository import db
from datetime import datetime

class Usuario(db.Model):
    id = db.Column(db.Integer(), primary_key=True)
    name = db.Column(db.String(length=50), nullable=False, unique=True)
    username = db.Column(db.String(length=30), nullable=False, unique=True)
    email = db.Column(db.String(length=50), nullable=False, unique=True)
    password = db.Column(db.String(length=60), nullable=False)
    repositories = db.relationship('Repositorio', backref='owned_usuario', lazy=True)

class Repositorio(db.Model):
    id = db.Column(db.Integer(), primary_key=True)
    name = db.Column(db.String(length=30), nullable=False, unique=False)
    link = db.Column(db.String(length=1024), nullable=False, unique=False)
    creation_date = db.Column(db.DateTime, nullable=False, default=datetime.now)
    analysis_date = db.Column(db.DateTime, nullable=True, default=None)
    analysed = db.Column(db.Integer(), nullable=True, default=0)
    owner = db.Column(db.Integer(), db.ForeignKey('usuario.id'))
```
[Criando relacionamentos](https://flask-sqlalchemy.palletsprojects.com/en/2.x/quickstart/#simple-relationships)

### 2.4 Criar as classes RepositorioUsuarios e RepositorioRepositorios para manipular usuarios e repositorios

```python
class RepositorioUsuarios:
    def insere_usuario(self, usuario):
        db.session.add(usuario)
        db.session.commit()

    def consulta_usuario_por_nome(self, p_username):
        usuario = Usuario.query.filter_by(username=p_username).first()
        return usuario

    def consulta_usuario_por_id(self, p_id):
        usuario = Usuario.query.filter_by(id=p_id).first()
        return usuario
    
    def lista_todos_os_usuarios(self):
        return Usuario.query.all()

class RepositorioRepositorios:
    def insere_repositorio(self, repositorio):
        db.session.add(repositorio)
        db.session.commit()

    def consulta_repositorio_por_nome(self, nome):
        repositorio = Repositorio.query.filter_by(name=nome).first()
        return repositorio

    def consulta_repositorio_por_id(self, p_id):
        repositorio = Repositorio.query.filter_by(id=p_id).first()
        return repositorio
    
    def lista_todos_os_repositorios(self):
        return Repositorio.query.all()

    def consulta_repositorios_por_id_usuario(self, id_usuario):
        lista_reposigorios_usuario = Repositorio.query.filter_by(owner=id_usuario).all()
        return lista_reposigorios_usuario
```

## 3. Inicializar o banco de dados usando o SQlite

[Select, Insert and Delete...](https://flask-sqlalchemy.palletsprojects.com/en/2.x/queries/)

### 3.1 Acessar o interpretador python na pasta da aplicação
```bash
$ python3
```

```bash
from sysrepository import db
from sysrepository.dao import Usuario, Repositorio

db.drop_all()
db.create_all()
```
### 3.2 Adicionar pelo menos um usuario e um repositorio

```bash
repo1 = Repositorio(name='ppc', link='https://github.com/myplayareas/ppc.git')
db.session.add(repo1)
db.session.commit()

user1 = Usuario(name='Armando Soares Sousa', username='armando', email='armando@armando.com', password='armando')
db.session.add(user1)
db.session.commit()
```

### 3.3 Salva o repo1 no user1

```bash
repo1.owner = Usuario.query.filter_by(username='armando').first().id
db.session.add(repo1)
db.session.commit()
```

## 4. Faça os devidos ajustes no script main.py para manipular usuarios e repositorios.

## 5. Para não precisar inicializar o banco manualmente (item 3) faça as seguintes atualizações nos arquivos __init__.py e run.py:

__init__.py

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)

banco_de_dados = 'sysrepository.db'
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///' + banco_de_dados
app.config['SECRET_KEY'] = 'ec9439cfc6c796ae2029594d'

db = SQLAlchemy(app)

from sysrepository import main
```

run.py

```python
from sysrepository import app
from sysrepository import db, banco_de_dados
from sysrepository.dao import Usuario, Repositorio

CRIA_BANCO_VAZIO = False

try:
    if CRIA_BANCO_VAZIO:
        # Cria um banco vazio
        db.drop_all()
        db.create_all()
        db.session.commit()
        print(f'Banco {banco_de_dados} criado com sucesso!')
except Exception as e:
    print(f'Erro ao criar o Banco {banco_de_dados} - {e}')

if __name__ == '__main__':
    app.run(debug=True)
```

## Trabalhando com dados e validação de formulário disponível em [link](https://github.com/myplayareas/myappflask/wiki/Trabalhando-com-formul%C3%A1rios-e-valida%C3%A7%C3%B5es)